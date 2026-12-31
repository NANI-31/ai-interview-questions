# GitHub — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How does GitHub collaboration build on Git?

**Answer**  
Git provides the distributed version-control engine (commits, branches, merges), while GitHub adds a hosted remote plus collaboration workflows: pull requests, inline code review, issues, branch protection, Actions CI/CD, security scanning, and releases. Teams use Git locally to iterate quickly, then coordinate integration, review quality, and automated verification centrally on GitHub before shipping.

## 2. How does a fork differ from a clone?

**Answer**  
A **fork** creates a server-side copy of a repository under your GitHub account, letting you push branches and open pull requests back to the original repo without needing write access. A **clone** downloads a repository to your local machine for editing and running code. In open-source workflows, you typically fork on GitHub first, then clone your fork locally.

## 3. What should a pull request description explain?

**Answer**  
State **what** changed, **why** it is needed (linking the issue or ticket), **how** it was tested with concrete commands or screenshots, and any risks, migrations, or rollout notes reviewers should watch for. Keep the summary concise and highlight tricky tradeoffs so reviewers spend time evaluating correctness rather than reverse-engineering your intent from the raw diff.

## 4. When would you open a draft pull request?

**Answer**  
Open a draft PR early when you want CI feedback, design alignment on an approach, or visibility on in-progress work without accidentally merging or spamming reviewers for final sign-off. Drafts block the merge button by default while still letting teammates comment on architecture before you invest hours polishing implementation details.

## 5. How would you respond to requested changes during review?

**Answer**  
Address each comment constructively: push focused follow-up commits (avoiding force-pushes mid-review so reviewers can inspect incremental diffs), reply explaining the fix or presenting evidence if you disagree, and resolve threads only after confirmation or fix. Re-request review once all blockers are cleared and CI is green.

## 6. How do required checks and branch protection affect merging?

**Answer**  
Branch protection rules enforce repository policies before commits land on protected branches like `main`: blocking direct pushes and force-pushes, requiring approving reviews (and dismissing stale approvals after new pushes), and gating merges on named CI status checks passing. Together they prevent accidental broken builds and guarantee every production commit passed automated tests and peer review.

## 7. When would you choose a squash merge?

**Answer**  
Choose squash merge when a feature branch accumulated noisy work-in-progress commits ("fix typo", "retry CI") and you want `main` to reflect each pull request as a single atomic commit—making `git log` readable and rollbacks trivial via one `git revert`. Avoid it when individual commits carry distinct logical history that you need to bisect or cherry-pick independently.

## 8. How do issues, commits and releases relate?

**Answer**  
Issues track work items (bugs, features, specs); commits and pull requests implement them and close issues automatically via keywords like `Fixes #42`; and releases package a tagged commit (`v1.5.0`) with generated changelogs and downloadable artifacts. Linking all three creates full traceability from a user-reported bug down to the exact code change and shipped version.

## 9. What triggers a GitHub Actions workflow?

**Answer**  
Workflows run on events declared in the YAML `on:` block—most commonly `push`, `pull_request`, scheduled cron (`schedule`), manual runs (`workflow_dispatch`), or published `release` tags. You can narrow triggers further with branch, tag, and `paths` filters so docs-only edits do not waste CI minutes running full backend test suites.

## 10. What is the difference between a job and a step?

**Answer**  
A **job** is an isolated set of work running on its own fresh runner VM/container (jobs execute in parallel by default unless chained with `needs:`). A **step** is an individual shell command (`run:`) or reusable action (`uses:`) executed sequentially inside one job, sharing that runner's filesystem and environment.

## 11. How would you run frontend and backend tests independently in CI?

**Answer**  
Define separate parallel jobs filtered by `paths` (or `dorny/paths-filter` for required checks) so frontend and backend run on dedicated runners with their own caches, failing fast without blocking each other.

```yaml
name: CI
on:
  pull_request:
    branches: [main]

jobs:
  backend:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements.txt && pytest -q

  frontend:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: npm
      - run: npm ci && npm test -- --watch=false
```

## 12. How would you ensure credentials stay out of build logs?

**Answer**  
Store credentials in GitHub Actions Secrets (scoped to environments when possible), pass them via `env:` instead of interpolating them directly inside shell commands, and never run `env`, `printenv`, or `set -x` where secrets exist. GitHub masks exact secret values in logs, but encoded or derived variants (like base64) can still leak if printed.

```yaml
- name: Run deploy
  env:
    API_TOKEN: ${{ secrets.DEPLOY_API_TOKEN }}
  run: ./scripts/deploy.sh   # Reads $API_TOKEN internally; avoid `set -x`
```

## 13. What belongs in a public project README for a recruiter?

**Answer**  
Lead with a one-line value proposition, live demo or screenshot/GIF, and core tech stack. Follow with the key engineering problem solved, a concise architecture diagram or bullet summary, copy-pasteable local setup and test commands, and concrete highlights (benchmarks, tradeoffs, or tests) showing how you think rather than just listing dependencies.

## 14. How would you investigate a workflow that passes locally but fails in CI?

**Answer**  
Check environment differences in the failing step log first: OS (Linux case-sensitive paths vs. macOS/Windows), runtime versions, locked vs. floating dependencies, missing env vars/secrets, timezone, and runner CPU/memory limits. Enable debug logging (`ACTIONS_STEP_DEBUG=true`) or upload failing test artifacts/screenshots, then reproduce inside a matching Docker container locally.

## 15. How would you publish a reproducible release of a project?

**Answer**  
Push an immutable annotated semver tag (like `v1.4.0`) from a green commit on `main`, let CI verify tests and build artifacts from locked dependencies, attach binaries or container image digests plus SHA-256 checksums to a GitHub Release, and document breaking changes in the release notes.

```yaml
name: Release
on:
  push:
    tags: ["v*"]

permissions:
  contents: write

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: python -m build && sha256sum dist/* > dist/SHA256SUMS.txt
      - uses: softprops/action-gh-release@v2
        with:
          files: dist/*
          generate_release_notes: true
```
