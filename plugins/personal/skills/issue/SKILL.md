---
name: issue
description: Use when the user describes a feature, bug, task, or chore they want to track and wants it written up as a GitHub issue to drop onto a kanban / project board. Triggers on "make an issue", "write this up as a GitHub issue", "add this to my board", "create a ticket / card".
argument-hint: [what the issue is about]
allowed-tools: Bash, Read, Glob, Grep, AskUserQuestion
---

# Issue

Turn a rough description into a clean, copy-paste-ready GitHub issue for a kanban board, in a fixed format: numbered title, **Story**, **Acceptance Criteria**, **Technical Notes**.

## Execution Flow

### Phase 1: Gather Input

If `$ARGUMENTS` is provided, use it as the description. Otherwise use `AskUserQuestion`: "What do you want to file an issue for?"

Read `CLAUDE.md` (if present) for project terminology, tech stack, and conventions so the issue reads like it belongs in this repo.

Classify the issue as **feature**, **bug**, **task/chore**, or **spike**. Then quiz the user with `AskUserQuestion` until the core is concrete — for a feature: who/what/why and the observable behavior; for a bug: expected vs. actual + repro; for a chore/spike: what and why, and what "done" looks like. Ask about defaults, edge cases, and what's out of scope. Do NOT invent acceptance criteria or repro steps.

### Phase 2: Investigate the Codebase

Technical Notes must be grounded in the repo, not guessed. Before drafting:

- Find the files, components, routes, and modules the work will touch, and the existing patterns it should follow (cite real paths as precedent).
- Verify what exists and what doesn't: dependencies in the package manifest, files the work assumes, related issues. State verified absences explicitly ("Verified absent on disk today: …").
- Identify blockers and dependency chains on other issues.

### Phase 3: Get the Issue Number

The title is prefixed with the next issue number **in the current repo**, zero-padded to 6 digits. Issues and PRs share GitHub's number sequence, so take the newest of either:

```bash
last=$(gh api "repos/{owner}/{repo}/issues?state=all&sort=created&direction=desc&per_page=1" --jq '.[0].number // 0')
printf '%06d\n' $((last + 1))
```

If `gh` isn't available or the repo has no GitHub remote, ask the user for the number.

### Phase 4: Draft the Issue

Use exactly this structure for every issue type. No milestone line, no story points.

```markdown
# 000036: Concise Outcome-Focused Title

## Story

As a <user/role>, I want <capability>, so that <benefit>.

## Acceptance Criteria

- [ ] Specific, testable condition, naming the real files, routes, params, or events involved

- [ ] Another condition: defaults, edge cases, and failure behavior each get their own item

- [ ] `<project check/test commands>` pass

## Technical Notes

- **Bold lead for the most important note** (blockers, dependency chain, headline cost), then the detail
- Conventions and precedents to follow, citing real paths
- Affected files (anticipated): NEW …; EDIT …
- Out of scope: …
```

**Title** — `NNNNNN: ` then a concise, outcome-focused name in Title Case, no trailing period. Implementation detail goes in the body, not the title.

**Story** — one sentence. Adapt it to the type:

- **Feature / spike:** "As a <role>, I want <capability>, so that <benefit>."
- **Bug:** what's broken, from the user's side — expected vs. actual — followed by a short **Steps to reproduce** list.
- **Chore:** a plain "what and why" sentence instead of "As a user…" (e.g. "Upgrade X to vN so that …").

**Acceptance Criteria** — `- [ ]` checkboxes so the board card shows progress, with a blank line between items. Each item is one testable behavior, written concretely (real paths, params, event names, defaults, fallback behavior). End with the project's check/test commands passing (take them from `CLAUDE.md` or the package manifest).

**Technical Notes** — plain `- ` bullets. Bold the lead phrase of the critical notes. Cover what applies: blockers and dependency chains, verified state of the repo, headline cost/risk, precedents to follow, anticipated affected files (NEW / EDIT), what this supersedes, and **Out of scope**. Reference related issues by their 6-digit number.

Suggest labels only when they map to real repo labels (`gh label list`).

### Phase 5: Deliver

Present the drafted issue, then use `AskUserQuestion`:

- **Copy manually** — print the title line (without the `# `) on its own, then the body (from `## Story` onward) inside a single fenced ```markdown block so it's one clean copy into GitHub's New Issue form or a project card.
- **File via gh** — run `gh issue create --title "<title>" --body "<body>"` (add `--label`, `--assignee`, or `--project "<board>"` when the user names them). Print the returned URL. If GitHub assigned a different number than the title's prefix (someone filed in between), fix it with `gh issue edit <n> --title "<corrected title>"`.
- **Edit** — take feedback, regenerate.

Default to **Copy manually** — the user's usual intent is to paste it onto the board themselves.

### Phase 6: Handle gh Failures

If `gh issue create` fails, read the error, diagnose (not authenticated → `gh auth status`; label/project doesn't exist → drop or correct it), fix, and retry once. Do NOT retry the same command unchanged. If gh isn't available, fall back to Copy manually.

## Anti-Patterns

| Don't | Instead |
| ----- | ------- |
| Invent acceptance criteria or repro steps | Quiz with `AskUserQuestion` until they're concrete |
| Write Technical Notes from assumptions | Investigate the repo and cite real paths; state verified absences |
| Add a milestone line or story points | Title, Story, Acceptance Criteria, Technical Notes only |
| Use vague criteria ("chart works", "handles errors") | One concrete, testable behavior per checkbox |
| Suggest labels that don't exist in the repo | Run `gh label list` first, or suggest none |
| Put implementation detail in the title | Keep the title about the outcome; detail goes in the body |
| File via gh without confirming | Always confirm through the Phase 5 question |
