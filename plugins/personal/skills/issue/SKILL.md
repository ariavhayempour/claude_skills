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

Classify the issue as **feature**, **bug**, **task/chore**, or **spike**. The classification also sets the issue's GitHub **type**, which is always one of **Bug**, **Feature** or **Task**:

| Classification | Issue type |
| -------------- | ---------- |
| bug | Bug |
| feature | Feature |
| task/chore, spike | Task |

If the description makes the type clear, use it without asking. If it could reasonably be two types (a missing capability the user calls a bug, a refactor that also fixes a defect, a performance or UX complaint), ask with `AskUserQuestion`: "Which issue type is this?", with **Bug**, **Feature** and **Task** as the options, your best guess first and marked (Recommended), each with a one-line reason it would fit this issue. Settle the type before quizzing, because the questions and the Story's shape depend on it.

Then quiz the user with `AskUserQuestion` until the core is concrete — for a feature: who/what/why and the observable behavior; for a bug: expected vs. actual + repro; for a chore/spike: what and why, and what "done" looks like. Ask about defaults, edge cases, and what's out of scope. Do NOT invent acceptance criteria or repro steps.

### Phase 2: Investigate the Codebase

Technical Notes must be grounded in the repo, not guessed. Before drafting:

- Find the files, components, routes, and modules the work will touch, and the existing patterns it should follow (cite real paths as precedent).
- Verify what exists and what doesn't: dependencies in the package manifest, files the work assumes, related issues. State verified absences explicitly ("Verified absent on disk today: …").
- Identify blockers and dependency chains on other issues.

### Phase 3: Choose the Title Format

Check how this repo already names its issues:

```bash
gh issue list --state all --limit 30 --json number,title --jq '.[] | "\(.number)\t\(.title)"'
```

- **The repo has a convention** (most recent titles share a pattern, such as `feat: …` / `fix: …`, `[Bug] …`, `US-12: …`, or a project prefix): follow it exactly, with the same prefix, casing, separator and padding. If the pattern carries its own sequence number (`US-12`), continue it from the highest one in the list.
- **No convention yet** (no issues, or the titles share no pattern): start one. Prefix the title with the next issue number **in the current repo**, zero-padded to 5 digits. Issues and PRs share GitHub's number sequence, so take the newest of either:

  ```bash
  last=$(gh api "repos/{owner}/{repo}/issues?state=all&sort=created&direction=desc&per_page=1" --jq '.[0].number // 0')
  printf '%05d\n' $((last + 1))
  ```

If `gh` isn't available, the repo has no GitHub remote, or issues are disabled on the repo (`gh` says so), tell the user and ask which title format to use.

### Phase 4: Draft the Issue

Use exactly this structure for every issue type. No milestone line, no story points.

```markdown
# <title in the Phase 3 format, e.g. 00036: Concise Outcome-Focused Title>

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

**Title** — the Phase 3 format, then a concise, outcome-focused name with no trailing period. Use the convention's casing; for the 5-digit format, use Title Case. Implementation detail goes in the body, not the title.

**Story** — one sentence. Adapt it to the type:

- **Feature / spike:** "As a <role>, I want <capability>, so that <benefit>."
- **Bug:** what's broken, from the user's side — expected vs. actual — followed by a short **Steps to reproduce** list.
- **Chore:** a plain "what and why" sentence instead of "As a user…" (e.g. "Upgrade X to vN so that …").

**Acceptance Criteria** — `- [ ]` checkboxes so the board card shows progress, with a blank line between items. Each item is one testable behavior, written concretely (real paths, params, event names, defaults, fallback behavior). End with the project's check/test commands passing (take them from `CLAUDE.md` or the package manifest).

**Technical Notes** — plain `- ` bullets. Bold the lead phrase of the critical notes. Cover what applies: blockers and dependency chains, verified state of the repo, headline cost/risk, precedents to follow, anticipated affected files (NEW / EDIT), what this supersedes, and **Out of scope**. Reference related issues the way the repo's titles identify them (the 5-digit number by default).

### Phase 5: Choose Area Labels

The issue's **type** (Phase 1) and its **labels** do different jobs: the type says what kind of issue it is; a label says what **area of the project** it belongs to. Never offer a label that repeats the type.

List the repo's labels:

```bash
gh label list --limit 200 --json name,description --jq '.[] | "\(.name)\t\(.description)"'
```

Drop every label that isn't an area:

- **Type labels**: anything naming a kind of issue, such as `bug`, `fix`, `enhancement`, `feature`, `feat`, `task`, `chore`, `spike`, `refactor`, `question`, or prefixed variants like `type: bug` / `kind/feature`. Drop these whatever the issue's type is.
- **Triage and status labels**: `duplicate`, `invalid`, `wontfix`, `good first issue`, `help wanted`, priority or status labels, and the like.

From what's left, pick the labels whose area the issue actually touches, judged against the files and modules found in Phase 2 (e.g. `auth`, `frontend`, `api`, `docs`, a package or service name). If one or more fit, ask with `AskUserQuestion` (`multiSelect: true`): "Add any of these area labels to the issue?", one option per fitting label, best match first, plus a **No labels** option. If none fit, or the repo has no labels, skip the question; don't create new labels.

### Phase 6: Deliver

Present the drafted issue, then use `AskUserQuestion`:

- **Copy manually** — print the title line (without the `# `) on its own, then the body (from `## Story` onward) inside a single fenced ```markdown block so it's one clean copy into GitHub's New Issue form or a project card. After the block, list the issue type and any labels chosen in Phase 5 so the user can set them.
- **File via gh** — run `gh issue create --title "<title>" --body "<body>" --type "<Bug|Feature|Task>"`, with one `--label "<name>"` per label chosen in Phase 5 (add `--assignee` or `--project "<board>"` when the user names them). Print the returned URL.

  Issue types exist only in repos owned by an organization, so check before filing:

  ```bash
  gh api "orgs/{owner}/issue-types" --jq '.[] | select(.is_enabled) | .name'
  ```

  A 404 means the repo belongs to a personal account, which has no issue types: leave `--type` off and tell the user the type couldn't be set. If the list doesn't include the chosen type (the org renamed or disabled it), ask with `AskUserQuestion` which of the listed types to use, or none. If the title is prefixed with the GitHub issue number and GitHub assigned a different one (someone filed in between), fix it with `gh issue edit <n> --title "<corrected title>"`.
- **Edit** — take feedback, regenerate.

Default to **Copy manually** — the user's usual intent is to paste it onto the board themselves.

### Phase 7: Handle gh Failures

If `gh issue create` fails, read the error, diagnose (not authenticated → `gh auth status`; label/project/type doesn't exist → drop or correct it), fix, and retry once. Do NOT retry the same command unchanged. If gh isn't available, fall back to Copy manually.

## Anti-Patterns

| Don't | Instead |
| ----- | ------- |
| Invent acceptance criteria or repro steps | Quiz with `AskUserQuestion` until they're concrete |
| Write Technical Notes from assumptions | Investigate the repo and cite real paths; state verified absences |
| Add a milestone line or story points | Title, Story, Acceptance Criteria, Technical Notes only |
| Use the 5-digit prefix in a repo that already names issues another way | Phase 3: follow the existing convention; start the 5-digit one only when there is none |
| Use vague criteria ("chart works", "handles errors") | One concrete, testable behavior per checkbox |
| Suggest labels that don't exist in the repo | Run `gh label list` first, or suggest none |
| Offer a label that repeats the issue's type (`bug`, `enhancement`, `feature`, …) | Phase 5: labels name the project area only; the type is already the issue's type |
| Add labels without asking | Phase 5: ask which fitting area labels to add |
| Guess the type when the issue could be two types | Phase 1: ask, with your best guess first |
| Pass `--type` to a personal-account repo | Phase 6: check `orgs/{owner}/issue-types` first; personal repos have no issue types |
| Put implementation detail in the title | Keep the title about the outcome; detail goes in the body |
| File via gh without confirming | Always confirm through the Phase 6 question |
