# Git — Interview answers

[Practice the questions](./interview_questions.md)

## 1. What does Git store in a commit?

**Answer**  
A commit stores a snapshot pointer to a root tree object (not a diff), pointers to zero or more parent commits, author and committer metadata with timestamps, and the commit message. Because every object is hashed by SHA-1/SHA-256 content, changing any byte creates a new commit ID—which makes history tamper-evident and lets Git share unchanged files effortlessly.

## 2. How do the working tree, staging area and repository differ?

**Answer**  
The working tree holds the files you actively edit on disk. The staging area (index) holds the exact snapshot queued for the next commit, letting you craft focused commits out of mixed edits. The repository (`.git/`) permanently stores commits, branches, tags, and history objects. A common pitfall is assuming edits in the working tree are included in `git commit` without staging.

## 3. What does HEAD refer to?

**Answer**  
`HEAD` is a pointer to your currently checked-out commit—normally a symbolic reference to a branch name (like `refs/heads/main`) so committing advances that branch automatically. When you check out a raw commit hash or tag, `HEAD` becomes detached, meaning new commits are not attached to any branch and can become unreachable once you switch away.

## 4. What distinguishes git fetch from git pull?

**Answer**  
`git fetch` downloads new commits and updates remote-tracking branches (like `origin/main`) without touching your working tree or local branches, making it safe to inspect changes first. `git pull` runs `git fetch` followed by `git merge` (or `git rebase` with `--rebase`), immediately integrating upstream commits and potentially triggering merge conflicts.

```bash
git fetch origin
git log HEAD..origin/main --oneline   # Inspect before integrating
git merge --ff-only origin/main       # Safe fast-forward only
```

## 5. When would you choose git merge over git rebase?

**Answer**  
Choose `git merge` for shared branches, preserving true branching topology and avoiding rewritten history for collaborators. Choose `git rebase` to tidy your own local feature branch onto the latest `main` for a clean, linear history before opening or merging a PR. Never rebase commits that others have already based work on, because rewriting commit hashes forces painful reconciliation.

## 6. How does restoring a working-tree file differ from reverting a published commit?

**Answer**  
`git restore <file>` discards uncommitted local edits in your working tree—nothing in history changes, and unrecoverable edits are gone permanently. `git revert <commit>` creates a brand-new commit that applies the inverse of an existing commit, preserving shared history safely so teammates pull a clean undo instead of rewriting history.

```bash
git restore app/config.py         # Discard uncommitted local edits
git revert a1b2c3d                # Add a new commit undoing a1b2c3d
```

## 7. How would you explain the difference between git reset --soft and git reset --mixed?

**Answer**  
Both move the current branch pointer (`HEAD`) to the target commit, leaving working-tree files intact. `git reset --soft` keeps the undone commits' changes staged in the index, ready to recommit immediately (great for squashing). `git reset --mixed` (the default) unstages them into the working tree so you can re-stage selectively. Neither destroys working-tree code like `--hard` does.

## 8. How do local branches and remote-tracking branches differ?

**Answer**  
Local branches (`refs/heads/*`, such as `main`) are mutable pointers you advance when you commit or merge locally. Remote-tracking branches (`refs/remotes/origin/*`, such as `origin/main`) are read-only cached bookmarks showing where the remote's branches stood at the last `git fetch` or `git push`. You cannot commit directly onto a remote-tracking branch; Git updates them automatically on network sync.

## 9. What distinguishes tags from branches?

**Answer**  
A branch is a moving pointer that advances whenever you commit on it, representing an active line of development. A tag is a fixed pointer meant to mark a specific milestone such as `v1.4.0`. Lightweight tags are simple commit aliases, whereas annotated tags (`git tag -a`) store tagger metadata, dates, messages, and optional GPG signatures for reproducible releases.

## 10. When would you choose git diff over git diff --staged?

**Answer**  
Use `git diff` to compare your working tree against the staging area—showing edits you have **not** staged yet. Use `git diff --staged` (alias `--cached`) to compare the staging area against `HEAD`—showing exactly what your next `git commit` will record. Note that after staging a file, plain `git diff` prints nothing unless you edit it again.

## 11. When would you bring one fix into a release branch with `git cherry-pick` instead of merging the entire feature branch?

**Answer**  
Use `git cherry-pick` when a production release branch needs one isolated bug fix or security patch without pulling in unrelated, unfinished features sitting on `main` or a feature branch. Pass `-x` to record the source commit hash in the message; the tradeoff is duplicate commit hashes that can cause minor conflicts later when merging branches back together.

```bash
git switch release/2.1
git cherry-pick -x 9f3c2a1b
```

## 12. Why does adding a tracked file to .gitignore leave it tracked?

**Answer**  
`.gitignore` only tells Git to skip **untracked** files when scanning the working tree; files already recorded in the index remain tracked and keep producing diffs. To stop tracking a file without deleting your local copy, untrack it from the index and commit the removal.

```bash
git rm --cached .env
git commit -m "Stop tracking local .env file"
```

## 13. How would you stage only part of a file?

**Answer**  
Use interactive patch staging (`git add -p`), which walks through each diff hunk so you can stage (`y`), skip (`n`), or split (`s`) hunks into smaller chunks to keep unrelated changes in separate commits. Verify the exact result with `git diff --staged` before committing.

```bash
git add -p src/api.py
git diff --staged src/api.py
```

## 14. How would you switch tasks while preserving uncommitted changes?

**Answer**  
Stash your working tree and untracked files with a clear label (or create a temporary `wip:` commit on your branch), switch branches to handle the urgent task, then restore your stash when you return. Prefer `stash apply` over `pop` if you want to keep the backup until conflicts are resolved cleanly.

```bash
git stash push -u -m "wip: retry backoff"
git switch hotfix/login
# ... fix, commit, return ...
git switch feature/retries
git stash pop
```

## 15. How do you identify the common ancestor of two branches?

**Answer**  
Use `git merge-base` to print the best common ancestor commit SHA shared by two refs—the exact base Git uses for three-way merges and triple-dot diffs (`A...B`). This is handy when checking how far behind a feature branch is or inspecting changes introduced on one side only.

```bash
BASE=$(git merge-base main feature/auth)
git log --oneline "$BASE"..feature/auth
```

## 16. When does Git perform a fast-forward merge?

**Answer**  
Git performs a fast-forward merge when the current branch has zero new commits since the target branch diverged—meaning the current commit is a direct ancestor of the target. Instead of creating a merge commit, Git simply slides the branch pointer forward. Pass `--no-ff` if your team wants an explicit merge commit to group feature PRs in history.

## 17. How would you resolve a conflict involving edits to the same function?

**Answer**  
Inspect both sides and, ideally, the common ancestor with `diff3` markers (`git config --global merge.conflictStyle diff3`) so you understand each change's intent rather than blindly picking ours or theirs. Synthesize the combined logic carefully, remove all conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`), run tests for both behaviors, then stage and complete the merge or rebase.

```bash
git status
git diff --merge
# Edit file, remove conflict markers, run tests
git add path/to/file.py
git merge --continue   # or: git rebase --continue
```

## 18. Why is rewriting shared history disruptive?

**Answer**  
Commands like `rebase`, `commit --amend`, and `filter-repo` generate new commit hashes; force-pushing them leaves collaborators' local branches pointing at orphaned ancestors. When teammates pull, Git re-merges duplicated old and new commits, causing confusing conflicts and resurrected code. Only rewrite shared branches with explicit team coordination—and use `--force-with-lease` so you do not overwrite unseen pushes.

## 19. How would you undo a published change while retaining history?

**Answer**  
Use `git revert` to append a new commit that cleanly cancels the published commit's diff without rewriting commit hashes. For a range, pass `--no-commit` to combine multiple reversions into one commit; for a merge commit, specify `-m 1` to choose the mainline parent.

```bash
git revert a1b2c3d
# For a merge commit:
git revert -m 1 <merge-sha>
```

## 20. How could the reflog help recover a lost local commit?

**Answer**  
Git's reflog records every local `HEAD` and branch movement for roughly 30–90 days, so commits "lost" after a bad `reset --hard`, deleted branch, or botched rebase still exist locally until garbage-collected. Inspect the log, locate the old SHA, and point a recovery branch at it immediately.

```bash
git reflog -n 15
git branch rescue/lost-work HEAD@{3}
```

## 21. How would you use bisect to locate the first commit with a regression?

**Answer**  
`git bisect` binary-searches between a known good commit and a bad commit, finding the exact offending commit in O(log n) steps. Supply a repeatable test command with `git bisect run` to automate the search, and always finish with `git bisect reset` to leave detached `HEAD`.

```bash
git bisect start HEAD v1.2.0
git bisect run pytest tests/test_regression.py -q
git bisect reset
```

## 22. What should you verify before pushing a rebased feature branch?

**Answer**  
Confirm your branch targets the intended upstream base, review `git log --oneline origin/main..HEAD` for clean commit ordering and no stray merges, re-run the test suite (rebase conflicts can break code silently even without textual conflicts), and push with `--force-with-lease`—never bare `--force`—so you do not clobber a teammate's commit.

```bash
git log --oneline origin/main..HEAD
pytest -q
git push --force-with-lease origin feature/auth
```
