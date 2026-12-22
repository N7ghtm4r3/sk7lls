---
name: branch-cleanup
description: Clean up a Git repository's local and remote branches - prove which are 100% merged, delete them on approval, then explain the inactive rest and clear it in approved blocks. Use when asked to delete merged branches, prune stale or inactive branches, or tidy a repository's branch list.
---

# Branch Cleanup

Clear a repository's branches in gated phases. Every phase opens with a **readonly** analysis and ends on a proposal; only explicit words approving that exact proposal unlock its deletions. A checking question ("so these can go?") gets an answer and a wait.

The **proof pass** deletes the branches whose work is provably in the default branch. The **review pass** explains what each remaining branch holds that the default branch lacks, one block at a time. Every deletion stays recoverable until the close: a backup records name and tip before each push, and each remote delete carries a lease on that tip.

Reply in the user's language. Read [readonly](../readonly/SKILL.md) and apply it to every analysis step. Read [Classification commands](references/classification.md) before step 2; it holds the commands and the traps.

## 1. Set the scope (readonly)

Resolve the repositories, and whether the cleanup covers local branches, remote branches or both; for remote, every author or only the requester's. Remote branches belong to the team, so the remote scope is the user's decision.

Inventory: default branch, local and remote branch counts, worktrees and their branches, protected branches and rulesets, the host's auto-delete-on-merge setting, open PRs with head and base, and workflow files that resolve branches by name (release, hotfix, deploy patterns). Read remote tips with `git ls-remote`; when they differ from the local remote-tracking refs, the analysis needs a fetch: include it in the scope question as the first write to approve.

Ask in one question whatever the request leaves open. Done when the scope is stated in one line and the **keep set** is listed: default, protected, workflow-referenced patterns, open-PR heads and bases, branches checked out in a worktree.

## 2. Prove merged (readonly)

Read every PR in every state once. Give each branch outside the keep set one tier:

- **ancestor** — the tip is reachable from the default branch.
- **squash tip** — the tip equals the head of a merged PR.
- **snapshot** — the tip is reachable from the head of a merged PR.
- **follow-up** — a merged PR plus later commits, each found in the default branch through another PR. A later commit from a PR whose base was this branch after it merged is **stranded work**: keep the branch and report it first.
- **rebased copy** (local only) — no patch outside the merged PR's head, or a tree identical to it.

Every other branch is **unproven**: closed PR or no PR. Profile it now: last commit date and days inactive, author, PR and state, commits outside the default branch, files touched; bucket by age (over 60 days, 15–60, 14 or fewer).

Done when every branch has exactly one tier, the tier counts add up to the inventory total, and every unproven branch has a profile row.

## 3. Propose the proof pass

Present: counts per tier, the full list of proven branches to delete (local and remote apart), the keep set, stranded work first, and the unproven counts per age bucket and per author. State where the backup will go and that remote deletes carry a lease.

Done when the user approves this list in explicit words, or narrows it.

## 4. Delete the proven

Write the backup (name, tip, tier) to `${XDG_STATE_HOME:-$HOME/.local/state}/branch-cleanup/<repo>-<local|remote>-<date>.tsv` before any push. Recheck the remote tips against the approved list; a changed tip leaves the list. Delete remote branches in batches with one lease per ref; delete approved local branches outside worktrees.

Done when a pruned fetch shows the deleted count equal to the backup rows and no lease was rejected. A rejected lease means someone pushed: report the branch and leave it.

## 5. Review in blocks

Group the unproven branches into blocks by age, owner or theme, and run one block at a time: readonly analysis, proposal, explicit approval, deletion as in step 4 with the backup appended.

- **Closed PR** — the host keeps the commits (`refs/pull/<n>/head`) and a restore button, so deletion loses nothing. State why each PR closed from its closing comment or replacing PR.
- **No PR** — deletion leaves the commits only in the backup. Compare every differing file with the default branch:
  - **superseded draft** — every file exists in the default branch with a later commit there;
  - **delivered elsewhere** — the feature reached the default branch through another PR, and its missing files were removed there on purpose (name the removing commit);
  - **unique content** — files absent from the default branch; the owner decides, so offer a short message to the owners.
- **Recent** (14 days or fewer) — stays unless the user names it.

Per block: a table of branch, owner, days inactive and what only it holds; options a/b/c with one recommendation. Done when every block is deleted, kept, or handed to its owners.

## 6. Close

Report counts before and after (local and remote), what stays and why per group, the backup paths, the restore command, and any stranded work. Suggest turning on the host's auto-delete of merged branches; change it only on explicit approval. Hand worktrees with merged branches to [`$switch-git-workenv clean-worktrees`](../switch-git-workenv/SKILL.md).

Then ask to delete the backups. Name what becomes unrecoverable: no-PR branches lose their last restore point, closed-PR branches stay restorable from their PR. Delete them only on explicit confirmation; otherwise report each kept backup with its path and the moment it can go. Done when no task-created scratch file remains and every backup is deleted or reported.
