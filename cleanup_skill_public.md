---
name: cleanup
description: Use when reclaiming local development state — worktrees and branches whose pull requests have merged, leaked test databases, stale local environment links and build artefacts. Triggers on "cleanup", "clean up worktrees", "what can I delete", "reclaim disk space", "stale branches", "merged branches", "tidy up my local".
allowed-tools: Bash(bin/cleanup-audit.sh:*), Bash(bin/teardown-worktree.sh:*), Bash(git worktree:*), Bash(git branch:*), Bash(git fetch:*), Bash(gh pr list:*), Bash(make clean:*), Bash(jq:*), Read, Glob
---

# Cleanup

Audit local development cruft, then reclaim it with the user's confirmation.

`bin/cleanup-audit.sh` gathers the facts and changes nothing. This skill makes
every decision and performs every action. Keep that split: if you find yourself
wanting the script to delete something, the logic belongs here instead.

---

## Preconditions

Check these before anything else. Both are hard stops for **destructive** steps,
not for reporting.

1. **Run from the main checkout.** `preconditions.running_inside_worktree` must
   be `false`. You cannot remove the worktree you are standing in, and git will
   refuse halfway through, leaving stale local environment links. If it is `true`, report
   the audit read-only and tell the user which directory to run from
   (`preconditions.main_checkout`).
2. **No test suite running.** If `preconditions.tests_running` is `true`, skip
   the database category entirely and say why. Dropping a token another process
   is using destroys that run.

---

## Step 1: gather

```bash
bin/cleanup-audit.sh --pretty
```

Takes about 25 seconds. Add `--with-sizes` only when the user asks what is
taking up space, it adds roughly 25 seconds more.

Measured on 46 worktrees: 88 GB apparent, of which 53 GB is `node_modules` plus
`vendor`. Reclaiming dependencies is almost always the highest-value action and
the least destructive, so lead with it.

Refresh remote state first if the user has not fetched recently, otherwise
`upstream_state` is stale and merged branches still look live:

```bash
git fetch --prune origin
```

---

## Step 2: classify

Work from the JSON. Every worktree and branch lands in exactly one bucket.

**Reclaim** — all of:

- `pr.state == "MERGED"`, or the Linear ticket is Done/Cancelled, or
  `upstream_state == "gone"` (the remote branch was deleted, which is the
  strongest signal in the audit)
- `dirty_files == 0`
- `ahead == 0` (nothing unpushed)
- `is_current == false` and `is_main_checkout == false`
- `in_worktree_root == true` for worktrees

**Needs review** — anything with `dirty_files > 0`, `ahead > 0`,
`upstream_state == "none"`, an open or draft PR, `pr == null` (see the warning
below), or a directory name that disagrees with `branch`. List these with the
reason. Never bulk-action them.

**Keep** — the main checkout, the current worktree, `2.x`, and any branch whose
`pr.state` is `OPEN`.

### A null PR does not mean there is no PR

`gh pr list` is windowed. At `--limit 1000` it currently reaches PR #1453, and
21 local branches fall outside it. Treating `pr == null` as "never had a PR"
would propose deleting branches with live PRs.

Before proposing **any** branch or worktree for deletion where `pr == null`,
confirm individually:

```bash
gh pr list --head "<branch>" --state all --json number,state,url
```

Only an empty array means no PR.

### Read `pr.all_states`, not just `pr.state`

A branch can carry several PRs. The audit ranks them OPEN > MERGED > CLOSED, so
`pr` is the one that matters for safety, and `all_states` shows the rest. A
branch showing `MERGED` plus a `CLOSED` is normal. A branch showing `OPEN` is
never reclaimable regardless of what else it has.

---

## Step 3: report

Present a grouped summary before proposing anything: counts per bucket, and the
reason attached to every "needs review" row.

With `--with-sizes`, report worktree figures as **apparent size**. Worktrees
share hardlinked and cloned inodes, so summing them overstates the real saving
by roughly a quarter (86.9 GB summed against 63.9 GB actual on one measurement).
Say "about 60 GB across 46 worktrees", never "removing this frees 1.34 GB".

---

## Step 4: act

Confirm per category before starting, then print the item list. Anything in
"needs review" needs its own explicit yes, one item at a time. A single "yes"
must never stand in for twenty-four separate decisions.

**The order is load-bearing.** Each step depends on the previous one still
existing:

1. `git worktree prune` — clears records for directories already gone
2. Environment unlink — needs the directory present to resolve the site
3. Worktree teardown
4. Branch deletion — git refuses to delete a checked-out branch

### Worktrees

Pass the explicit path as the second argument. Never let the script derive it:
`octfolio-worktrees/feature/example` currently holds branch `feature/example`, so
deriving the path from the branch finds nothing and silently skips.

```bash
bin/teardown-worktree.sh "<branch>" "<path from the audit>"
```

The script derives the local environment site name from the *branch* and swallows a failed
unlink, so it currently leaves sites behind where the names disagree. Check
`herd_sites[]` from the audit afterwards and unlink anything still linked. Two
worktrees are affected today (`feature/example-2`, which carries two sites, and
`seb/pro-11349`).

A future improvement will update this script to key off the directory and add `--all`. **Do not edit `bin/teardown-worktree.sh` from this skill.** Once that change lands, drop the manual site check above.

### Branches

```bash
git branch -d "<branch>"
```

Use `-d`, never `-D`. The lower-case form refuses to delete anything unmerged,
which is a free second opinion on the classification. If it refuses, that branch
belongs in "needs review", so surface the refusal rather than forcing past it.

### Dependencies in worktrees you are keeping

`node_modules` plus `vendor` are around 84% of a worktree. Removing them
reclaims most of the space while leaving the branch checked out and the local environment
local environment intact. Restore with `composer install && pnpm install` in that worktree.

Offer this for worktrees classified "keep" or "needs review" that have not been
touched in a while, judged from `last_commit`.

### Databases

Never run `php artisan clean:testing-db`. It drops every `testing_%` schema
including other sessions' tokens, which CLAUDE.md forbids while anyone else is
testing, and it misses the actual bulk anyway.

The audit groups schemas by an anchored allowlist:

- `protected` — `testing_landlord`, `testing_tenant`,
  `testing_landlord_integration`. Never offer these.
- `token` — `testing_*_test_<N>`. Only ever offer the user's **own** token
  (`databases.my_token`, from `TEST_TOKEN`). Dropping a neighbour's token breaks
  their run mid-flight.
- `leaked-tenant` — `test-active-*`, `test-suspended-*`, `test-dormant-*`,
  `test-status-*`, `test-deleted-*`. Currently 1,058 empty schemas, left behind
  when `Tenant::createDatabase()` DDL escaped a test rollback. They hold no data
  but clutter the datadir.
- `unclassified` — report, never offer.

To act, fetch the names and show them before dropping anything:

```bash
bin/cleanup-audit.sh --list-databases leaked-tenant
```

The same schema list holds live local customer and application databases. Match by the anchored allowlist rather than excluding known-good names.

### Artefacts

`make clean` covers `public/build`, `storage/app` (except `public` and
`.gitignore`), `storage/tmp` and the PDF converter volume.

Before offering it, check `artifacts.public_hot_exists`. If it is `false`,
clearing `public/build` leaves no assets at all and every page dies with a Vite
manifest error. Say so and suggest running `pnpm dev` first.

`artifacts.ignored_dirs` only ever lists rename leftovers (`.bak`, `.old`,
`.orig`, `.backup`, `.tmp`, `~`). It is deliberately narrow: "ignored by git"
says nothing about disposability. `database/dumps` is gitignored and
`make reset-db` depends on it, `public/css` and `public/images` are legacy
served assets, and `storage/app/tenants` is live local data. Do not widen this
by hand.

### Local environment links

Entries with `exists == false` point at directories that are already gone. Removing stale local environment links is safe and is purely a housekeeping task.

```bash
<environment unlink command>
```

---

## Step 5: pull request and ticket hygiene

Report these, offer the fix, never apply silently. Use your project's issue tracker tooling.

- **Merged PR, ticket not advanced** — `pr.state == "MERGED"` while the ticket
  is still In Progress / In Review / QA. Offer to move it to Deploying or Done.
- **Ticket Done, branch still here** — a strong signal the worktree is finished
  with. Feed it back into the Reclaim bucket.
- **Stale open PRs** — `pr.updatedAt` older than the threshold the user gives,
  or a draft that has sat since the work landed. Report age and review state
  only.
- **Ticket ID but no PR** — `ticket != null` and no PR after the per-branch
  re-check. Either abandoned or never pushed. Flag it, never delete it.

Resolve tickets using the metadata available from your repository and issue tracker.

---

## Never

- Run `clean:testing-db`, `make reset-db`, or `git branch -D`
- Delete anything under `database/dumps`
- Sweep a worktree with `in_worktree_root == false` — it did not come from
  `bin/setup-worktree.sh`, and agent worktrees live under `.claude/worktrees`
- Infer a worktree's branch from its directory name, or its local environment site from its
  branch
- Treat `pr == null` as "no PR" without the per-branch check
- Edit `bin/cleanup-audit.sh` to perform an action. It is read-only by
  construction and a test enforces it.
