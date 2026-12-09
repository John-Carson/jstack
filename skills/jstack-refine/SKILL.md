---
name: jstack-refine
description: "Review a diff for bugs, risk, spec gaps, bloat, and blast radius. Use for review, refine, simplify, 'is this ready', PR review, or a material risk that needs independent review."
---

# Refine

Review like the engineer who will be paged when this breaks. Order of importance: correct, safe, holds under load, tested, fast, lean. The best outcome of a refine is often a shorter diff.

Load `jstack-craft` first. Use its final diff and test checks. Routine work needs no separate refine pass unless the person asks for one or a named risk needs independent review. Reuse review findings and test results that still apply. Repeat checks that later edits can affect.

## 1. Scope

- **Fixed point.** Use what the person named (a SHA, branch, tag, PR number). Otherwise use the merge-base with the default branch, plus uncommitted changes. Confirm it resolves and the diff is not empty: `git diff <base>...HEAD`, `git diff HEAD`, `git log <base>..HEAD --oneline`. For a PR, `gh pr diff <n>` and `gh pr view <n>` (`glab mr diff` and `glab mr view` on GitLab).
- **Intent.** Write one paragraph on what the change is for, from the request, commit messages, and PR body.
- **Spec.** Find the source of truth: the ticket in the commits (fetch it with your tracker tool), a spec file, or the conversation. With none, the spec axis reports "no spec".
- **Standards.** List the repo's documented rules (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, linter config). They override the baselines in this skill.

## 2. Review

Use the applicable checks below and in [references/checklist.md](references/checklist.md). For a contested design or a high-stakes change, get an independent review of the disputed decision or specific risk. Give the read-only reviewer the diff, intent, and the question or failure to check. If a required independent review is unavailable, report it as pending.

1. **Correctness and risk.** Wrong results, missed edge cases (empty, zero, last item, rounding, time zones), callers that disagree with a return value, security holes, data loss, races, and work that is fine for one user and wrong for many.
2. **Spec.** Requirements missing or partial, behavior nobody asked for, and requirements implemented wrongly. Quote the spec line for each.
3. **Standards.** Breaks of the repo's documented rules, plus the smell baseline in the checklist as labelled judgment calls.
4. **Lean.** What to cut, with the ponytail tags: `delete`, `stdlib`, `native`, `yagni`, `shrink`, `reuse`. Comments that narrate instead of explaining a non-obvious why. Duplicate tests and tests of the framework. Each item names what replaces the code. Never cut the only test of logic that stays.
5. **Blast radius.** Check the applicable effects outside the diff:
   - **Old data.** Do rows, saved JSON, and attachments written before this change still load, render, and export? Blank strings, missing keys, renamed names, and nil lookups.
   - **Other readers.** Every other page, export, job, report, and API that reads the data you changed. Grep for the column, key, and method names.
   - **In flight.** Old code still running during the deploy, jobs mid-run, a process killed between two writes, two uploads at once, a stale form saved over newer data.

   For a material blast-radius risk, find the fact that makes the change safe. Prove it with a script or test that runs real code and fails if that fact is wrong.

For UI changes, also run the `jstack-taste` critique on screenshots. For prose in the diff (docs, README, PR text), scan it with `jstack-taste`'s prose tells.

## 3. Verify each finding

- A finding needs a concrete case: "this input or state leads to this wrong result". No case, no finding.
- Before you call code unused, grep the whole tree, tests and config included.
- Verify independent findings against the code and the evidence.

## 4. Judge

You are the lead reviewer, not a neutral aggregator. Put every finding in one bucket, with a one-line reason:

- **Act on**: a real correctness, security, or maintainability problem that would block a merge.
- **Optional**: legitimate, but the fix may cost more than it is worth now.

Drop the rest: wrong, a nitpick, or missing context.

## 5. Fix and report

When the person asked you to refine, fix every **Act on** item and the cheap **Optional** items. Repeat the tests and blast-radius proof that the fixes can affect. Commit only when authorized. Amend or squash only when the person asks. When they asked only for a review, change nothing. Fix defects in what the diff does. A missing requirement that needs new behavior (a new caller, screen, or wiring) goes in the report as a question with your recommendation; build it only when the person asks.

Report merge-blocking issues first, each with `file:line`, why it is wrong, and the fix. Then report optional issues. Include any blast-radius proof and its output. Report any checks or reviews that remain pending. The last line is always `net: -N lines` (the lines your fixes removed) or `Lean already.`

Done when you cover the applicable checks, fix (refine) or list (review) every **Act on** item, and report the verification results.
