# Classification commands

Commands for GitHub through `gh`; adapt the PR query for other hosts. `<default>` is the default branch, `<repo>` is `owner/name`.

## Collect

```bash
git ls-remote --heads origin                        # remote tips, readonly
git fetch --prune origin                            # only once approved in step 1
git for-each-ref refs/remotes/origin --format='%(refname:lstrip=3)%09%(objectname)%09%(committerdate:short)%09%(authorname)'
git for-each-ref refs/heads --format='%(refname:short)%09%(objectname)%09%(committerdate:short)%09%(upstream:track)'
git rev-list origin/<default>                       # set of default-branch commits
gh pr list -R <repo> --state all --limit 10000 \
  --json number,state,headRefName,headRefOid,baseRefName,mergedAt,author,isCrossRepository
gh api repos/<repo> --jq '{default_branch, delete_branch_on_merge}'
gh api repos/<repo>/rulesets
```

During analysis keep results in pipes and shell variables; write files only from step 4 on (backups).

Drop cross-repository PRs: a fork's head name can match a local branch.

## Tier tests

- **ancestor**: tip in the default-commit set.
- **squash tip**: tip equals `headRefOid` of a MERGED PR with that `headRefName`.
- **snapshot**: list the merged heads present locally (`git cat-file --batch-check`), then `git rev-list <heads…> --not origin/<default>`; the tip in that set qualifies.
- **follow-up**: `git rev-list <prHead>..<tip>`. Find each commit's subject (without its trailing `(#n)`) with `git log origin/<default> -F --grep=<subject>`. When the subject carries `(#n)`, check `gh pr view <n> --json baseRefName`: a base equal to this branch means stranded work.
- **rebased copy**: `git cherry <prHead> <tip>` prints no `+` line, or `git diff --quiet <prHead> <tip>`.

## Profile and compare files

```bash
mb=$(git merge-base origin/<default> <tip>)
git rev-list --count "$mb..<tip>"                   # commits outside default
git diff --name-only --diff-filter=AM "$mb" <tip>   # files to compare
```

Per file: **same** when `git rev-parse <tip>:<f>` equals `git rev-parse origin/<default>:<f>`; **missing** when `git cat-file -e origin/<default>:<f>` fails; **newer in default** when `git log -1 --format=%ct origin/<default> -- <f>` is later than the tip's commit time.

## Delete and restore

```bash
# remote, batches of about 80 refs, one lease per ref
git push --no-verify \
  --force-with-lease=refs/heads/<b1>:<sha1> --force-with-lease=refs/heads/<b2>:<sha2> \
  origin :refs/heads/<b1> :refs/heads/<b2>
git branch -D <local branches outside worktrees>
git push origin <sha>:refs/heads/<branch>           # restore one branch from the backup
```

## Traps

- After squash merges, `git log <default>..<branch>` counts every squashed commit as "ahead"; tiers come from PR heads instead.
- `git merge-tree --write-tree origin/<default> <tip>` re-applies an old squash-merged branch's changes, so it fails as a merged test.
- Subject keyword search finds unrelated commits; confirm a delivered feature by its PR or its files.
- A local branch that predates a force-pushed PR has patches the final head rewrote; classify it with `git cherry`, then judge by date and author.
- `--atomic` takes no value; leave it out, so one stale ref does not block a batch.
- Remote deletion leaves other people's local clones intact; their own branches stay theirs.
