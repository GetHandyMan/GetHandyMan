# Team Agreement — How We Work in This Repository

**Agreed by:** Idan Lachovitz, Idan Pekler, Shai Aharon

## 1. Branches
- **`main` is always runnable and readable.** Nobody commits directly to `main`.
- Every change goes on a **short feature branch** named after what it does, for example `feature/scope-change-api`, `docs/requirements-update` or `fix/ranking-tie-break`.
- A branch lives for days, not weeks. Large work is split into several pull requests.

## 2. Pull requests and review
- Every change reaches `main` only through a **pull request**. The PR template asks for the purpose, the change and the evidence.
- **Another team member reviews and approves before merging.** The author does not merge their own PR without an approval.
- The reviewer checks three things:
  - **Correctness:** the change does what the PR claims.
  - **Clarity:** names, docs and structure are easy to follow.
  - **Unintended changes:** the diff touches only what it should.
- At least one specific comment or question is expected, even on a good PR.
- Merge with **"Create a merge commit"** (not squash), so each author's commits stay in the history.
- After merging, delete the branch (the **Delete branch** button) and update your local copy:
  ```
  git switch main
  git pull
  ```

## 3. Commits
- Each commit is a small, focused change with a clear message in the imperative mood, for example "Add idempotency key to decision endpoint".
- Each member commits **from their own GitHub account**, with an email verified on that account.
- When two people write something together, add a trailer line to the commit message:
  `Co-authored-by: Name <email>`

## 4. What we track and what we do not

| Track | Never commit |
|-------|--------------|
| Source code, tests, setup instructions | Passwords, API keys, tokens, `.env` files |
| Dependency declarations and lockfiles | Local environments (`.venv/`, `node_modules/`, build output) |
| Example config with harmless values (`.env.example`) | Large media or datasets without an agreed storage plan |

`.gitignore` only affects untracked files. It does not erase anything that was already committed. If a secret is committed by mistake, **rotate it immediately** and tell the team.

## 5. Conflicts and mistakes
- **Conflict:** read both versions and the intended behaviour, choose or combine the content, remove the conflict markers, run the relevant check, then complete the merge. If the conflict touches someone else's work, ask them first.
- **Mistake already on `main`:** undo it with a new commit, `git revert <commit>`. **Never** use `git push --force` on `main`.
- Shared mistakes are discussed openly at the next team meeting, without blame.

## 6. Tasks
- Tasks live on the repository's **GitHub Project board**. Each task has an owner, a reviewer and a completion check.
- A PR links its task or issue, for example `Closes #12`.
