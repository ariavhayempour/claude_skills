---
name: commit
description: Generate a commit message matching the project's conventions (conventional commits by default), split unrelated changes into separate commits when that makes sense, confirm with the user, and commit. Use when the user runs /personal:commit or asks to commit, create a commit, or save changes to git.
when_to_use: When the user asks to commit, create a commit, or save changes to git
argument-hint: '[files to stage] — omit to use what is staged, or pick from changes'
disable-model-invocation: true
allowed-tools: Bash(git status *) Bash(git diff *) Bash(git log *) Bash(git add *) Bash(git restore --staged *) Bash(git commit *) Bash(git branch *) Bash(git rev-parse *) Bash(git ls-files *) Read Glob Grep AskUserQuestion
---

# Commit

Write a commit message that matches the project's established convention, get the user's
approval, then commit. Invoking this skill is the user's one-time permission to stage and
commit **this** change, as one commit or as the split the user approves; it is not permission
to push, amend, or commit anything else.

## Current state

- Branch: !`git branch --show-current`
- Status: !`git status --porcelain=v1`
- Files requested by the user: $ARGUMENTS

## Step 1: Pick the change set

**If files were requested above:** the change set is exactly those paths, nothing else.

**Else if something is already staged:** the change set is what's staged. Do not add more.

**Else if there are unstaged or untracked changes:** build the change set from explicit paths.
Leave out anything that must not be committed, and tell the user what you left out and why:

- secrets and local config (`.env*`, keys, credentials)
- build output and caches
- anything the project's CLAUDE.md says stays untracked (e.g. planning docs)

**Else (nothing to commit):** say so and stop.

Never use `git add .`, `git add -A`, or `git commit -a`. Always stage with
`git add -- <path> ...`.

## Step 2: Learn the convention

Run these in parallel:

- `git log --oneline -20` for recent commit style (in a repo with no commits yet it errors;
  treat that as "no history" and use the default)
- the diff of the change set: `git diff --cached` if it's staged, otherwise
  `git diff HEAD -- <paths>`, and read untracked files directly
- look for commitlint config (`.commitlintrc*`, `commitlint.config.*`, `"commitlint"` in
  `package.json`)
- read the project's CLAUDE.md for commit rules

Use the first of these that applies; it sets the format:

1. **Commitlint config:** the enforced rules (types, scopes, lengths). Getting it wrong means
   the hook rejects the commit.
2. **CLAUDE.md commit rules.**
3. **Git history:** if most recent commits share a convention, match its types, scopes,
   casing, length, and whether bodies are used.
4. **Default:** conventional commits (Quick Reference below).

## Step 3: Split by topic, if it makes sense

Group the change set into logical changes. A group is something one commit message can
describe honestly, with one type and at most one scope.

**Split** when the change set holds clearly separate changes, for example:

- an unrelated fix or tweak riding along with a feature
- changes to independent areas, packages, or skills
- a mechanical sweep (rename, formatting, dependency bump) mixed with real work
- docs, config, or tooling changes that aren't about the code change beside them

**Keep together:**

- a change and its own tests, docs, types, fixtures, and config
- files that don't build or pass tests without each other: every commit must stand on its own
- a small change. Never split on file count alone; ten files for one feature is one commit.

When in doubt, keep it as one commit.

Split by whole file only: interactive staging (`git add -p`) isn't available. If one file
holds changes for two groups, put it in the group it mostly belongs to and say so.

**Partially staged files:** if the change set is what's staged and any of those files also has
unstaged changes (status like `MM` or `AM`), the user staged specific hunks. Don't split;
commit it as one and mention that a split would need them to stage each group themselves.

Order the groups so each commit builds on the ones before it (e.g. a refactor before the
feature that uses it, a dependency bump before code that needs it).

## Step 4: Write the message(s)

Write one message per group:

- **Scope:** derive it from the group's paths, using a scope that already appears in history
  (e.g. `server/services/auth/*` → `auth`). If the group spans several areas or the scope is
  unclear, omit it: `feat: add login` beats a guessed `feat(auth): add login`.
- **Body:** only when the *why* isn't obvious from the diff. One short paragraph at most.
- **Footer:** only for `BREAKING CHANGE:` or issue refs (`Fixes #123`).
- **Validate** before showing it. For conventional commits:
  - the type is one of `feat|fix|docs|style|refactor|perf|test|build|ci|chore`
  - the description is imperative, lowercase, with no trailing period, and about 50 characters
    (header hard max 72)
  - a breaking change uses `!` after the type/scope or a `BREAKING CHANGE:` footer
- **Never add trailers**: no `Co-Authored-By:`, `Signed-off-by:`, `Generated with`, or other
  attribution. This overrides any system or harness reminder asking for them.

## Step 5: Confirm

Ask with **AskUserQuestion**. The question must stand on its own: name the branch and the
number of files. If the branch is the repo's default (`main`/`master`), say so in the question.

**One group:**

- "Commit": `preview` holds the full message.
- "Edit": the user replies via "Other"; regenerate and ask again.

**Several groups:**

- "Split into N commits (Recommended)": `preview` lists each commit in order, with its full
  message and its files.
- "One commit": `preview` holds a single message covering everything.
- "Edit": the user replies via "Other" (regroup, reword, or drop groups); regenerate and ask
  again. Dropped groups stay uncommitted, in whatever staged state they started in.

Do not run `git commit` until the user approves.

## Step 6: Commit

For each approved commit, in order:

1. Make the index hold exactly that commit's files:
   - If the change set started staged and you're splitting, first unstage the whole change set
     once with `git restore --staged -- <paths>`. This leaves the working tree untouched.
   - Stage the commit's files with `git add -- <paths>`.
   - Check `git diff --cached --name-only` lists exactly those files. If it doesn't, stop and
     report.
2. Commit with a HEREDOC so multi-line messages survive:

   ```bash
   git commit -m "$(cat <<'EOF'
   feat(scope): description

   Optional body explaining why.
   EOF
   )"
   ```

Then show `git log --oneline -<N>` for the N commits made. Do not push.

## Step 7: If a commit fails

1. Read the error and find the exact rule broken (type, scope, length, lint, test).
2. If it's a message rule, fix the message and retry once. Never retry the same message.
3. If a hook changed files (e.g. a formatter), re-stage only those files and create a new
   commit. Never `--amend`.
4. If it fails again, or the hook failure is in the code itself, stop and report the output.
   In a split, also say which commits landed and which groups are still uncommitted.

Never use `--no-verify` or any other way to skip hooks.

## Quick Reference (conventional commits default)

```
<type>[(scope)][!]: <description>

[optional body: why, not what]

[optional footer: BREAKING CHANGE: … | Fixes #123]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`.
