---
name: jstack-ship
description: "Ship verified work: branch, commits, PR body, CI, merge, deploy, and the ticket update. Use for commit, push, open a PR, watch CI, merge, deploy, or 'ship it'."
---

# Ship

Carry out the requested delivery steps. Each step that changes something outside this machine (a push, a PR, a deploy, a ticket edit) is outward-facing: do it only when the person asked for that step or for the whole ship.

Load `jstack-craft` first. Before committing, inspect the final diff and confirm the relevant tests and checks pass. Reuse results that still apply to that diff. Follow `jstack-refine` when the person asks for it or a named risk needs independent review. A repo's own convention (its `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, recent `git log`) overrides every format here.

## 1. Branch

- Name: `<user>/<ticket-id>-<slug>`, lowercase. `<user>` is the prefix the person's existing branches use (`git branch -a`), else `git config user.name` with spaces removed. Leave out `<ticket-id>` when there is no ticket; never invent one.
- Never commit to the default branch unless the person asks for it. Branch first.
- Ticket: when work on a ticket begins and it is not already **In Progress**, move it there.
- Up to date: `git fetch`, then rebase on the default branch when it moved. Ask before a rebase that rewrites commits already pushed.
- One change: `git log <base>..HEAD` and `git diff <base>...HEAD --stat` hold only this work. Move unrelated work to its own branch.

## 2. Commits

- Message: `<TICKET-ID>: what changed and why`, or `what changed and why` with no ticket. Short and direct.
- Make a new commit. Amend, squash, or reorder only when the person asks. Ask before any history rewrite.
- Force-push only with `--force-with-lease`, and only after a rewrite the person approved.
- Schema changes go in migrations; one-off data fixes go in one-time scripts.
- Never set work aside with a bare `git stash`; use a WIP commit.
- Hooks and linters that fail block the commit. Fix the code; never skip a hook.

## 3. Pull request

- Write the body from the diff and the ticket. Fetch the ticket and its comments with your tracker tool (an MCP server or a CLI).
- Body: what changed and why, how you verified it (commands and results), and what is not verified. Link the ticket.
- Scan the title and body with the `jstack-taste` prose rules before you open it.
- Push the branch, then open it with the forge CLI: `gh pr create` on GitHub, `glab mr create` on GitLab.
- Screenshots go up with the PR: `gh pr create --attach './wallet.png#wallet: before and after'` (also on `gh pr edit` and `gh pr comment`, gh 2.99 or newer). To place one, write `![alt](./wallet.png)` in the body file, and `gh` puts the uploaded link there. Never make a branch to hold images: its links die when the branch goes.
- Before each later push, read the PR state (`gh pr view <n> --json state,mergedAt`). The person may have merged or closed it; if so, branch fresh from the default branch.

## 4. Review before merge

When the diff touches money, sign-in or permissions, or a migration that changes or deletes data, run the harness's code review on it before the merge (`/code-review high` in Claude Code, else `jstack-refine`). Fix each confirmed bug, and name the review and its result in the PR body. Other changes need no separate review.

## 5. CI

- When the harness watches CI for you, let it. Otherwise watch it once: `gh pr checks <n> --watch`, or `glab ci status --wait`. Never poll with `sleep` loops.
- When the person says to merge or deploy now, do it; do not wait on CI first.
- On a failure, read the failed job's log (`gh run view <id> --log-failed`, or `glab ci trace <job>`) and hand off to `jstack-diagnose`. Never re-run a failed job to make it pass.
- When a check flags a smell, fix the code. Keep every rule as it is.

## 6. Deploy

- Deploy only when the repo has a deploy path: a deploy config (for example Kamal's `config/deploy*.yml`) or a documented command.
- A request to ship (`/jstack-ship`, "ship it") or to deploy is the yes to deploy to production. Deploy without asking again. Commit, push, or merge alone is not a request to deploy.
- Before you deploy, confirm the default branch has the merge commit and production does not already run it. With nothing new, say so and skip the deploy.
- Name every side effect of the deploy path before you run it: migrations, data scripts, app-store builds.
- Use that path. For Kamal: `bin/kamal deploy` (add `-d <destination>` for a destination file).
- Prove it is live: confirm production runs the merge commit, check the app's health URL for a 200 (for Kamal, the proxy host plus its `healthcheck.path`, `/up` by default), then load a page or call an endpoint that shows the change itself, and confirm the new behavior on production. Report the status code and what you saw.
- When the deploy, the health check, or the live check fails, stop and report the output. Do not roll back unless the person asks.

## 7. Close the loop

- Link the PR to the ticket with your tracker tool, and move the ticket only to one of three states:
  - **In Progress**: work begins and the ticket is not already there (step 1).
  - **Pending Release**: the PR is open and ready for review.
  - **Done**: the PR is merged.
- Never use any other state (In Review, Todo, Backlog, Canceled), even when one seems to fit. When the work matches none of the three, leave the state as it is and say so.
- Never send a message for the person. When the loop needs one (a chat note, an email), write it and give it to the person to send.

## Report

Give the branch, each commit SHA and message, the PR link, the CI result, the deploy result, health status, and live check, the ticket state, and any message the person must send.
