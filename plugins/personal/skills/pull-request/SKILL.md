---
name: pull-request
description: Draft a pull request from every commit on the current branch (title, Summary, Changes, Testing, Notes for reviewers), link the issues it closes, run pre-flight checks for uncommitted work and leftovers like debug prints or secrets, then create it with gh or update the branch's existing PR after the user confirms, and move the issues it closes to the done column of their project board. Use when the user runs /personal:pull-request or asks to open, create, draft, write up, or describe a PR / pull request, or to update a PR's description, even if they just say "PR this branch" or "ship this for review".
argument-hint: '[base branch] [extra context for reviewers]'
allowed-tools: Bash(git *) Bash(gh *) Bash(mktemp *) Read Glob Grep AskUserQuestion
---

# Pull Request

Read everything this branch adds on top of its base, then write a PR that a reviewer can
understand without opening the commits. Show the draft to the user before anything is created
or changed on GitHub. Invoking this skill is permission to **draft**. Pushing the branch,
creating or editing the PR, and moving issues on the board wait for the user's approval in
Phase 6. It is never permission to merge, force-push, rebase, or commit.

## Current state

- Branch: !`git branch --show-current`
- Status: !`git status --porcelain=v1`
- Arguments: $ARGUMENTS

## Phase 1: Find the base and the commits

**Base branch**, first match wins:

1. A branch named in the arguments.
2. The base of the branch's open PR, if one exists:
   `gh pr view --json number,url,state,title,body,baseRefName`. Keep this result: it decides
   create vs. update in Phase 6.
3. The repo's default branch:
   `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`, falling back to
   `git symbolic-ref --short refs/remotes/origin/HEAD`.

Run `git fetch origin <base>` so the comparison is against the current base, not a stale local
copy, and compare against `origin/<base>`. If there is no remote, compare against the local
base and say so.

**Stop early** when:

- the current branch *is* the base (or detached HEAD): a PR needs a feature branch. Say so and
  suggest creating one.
- there are no commits in `origin/<base>..HEAD`: there's nothing to open a PR for.

**Collect, in parallel:**

- `git log --reverse --no-merges --format='%h %an%n%B%n---' origin/<base>..HEAD` for every
  commit message, including bodies. Bodies often carry the *why* that the subjects drop.
- `git diff --stat origin/<base>...HEAD` for the shape of the change.
- `git diff origin/<base>...HEAD` for the content. On a large diff (more than ~1500 lines),
  read the stat first and then the diffs of the files that matter, rather than everything.
- the project's `CLAUDE.md`, if present, for terminology, check/test commands, and PR rules.

## Phase 2: Pre-flight checks

Catch problems before they reach a reviewer. Run these checks and gather the results. They
don't block the draft, except where noted.

- **Uncommitted work.** Anything in the status above won't be in the PR. List it and suggest
  `/personal:commit` first.
- **Unpushed commits.** Check `git rev-parse --abbrev-ref @{upstream}` and
  `git rev-list --count @{upstream}..HEAD`. Note whether the branch has no upstream yet or is
  ahead of it. Phase 6 pushes it as part of creating the PR.
- **Behind base.** `git rev-list --count HEAD..origin/<base>`. If it's behind, say by how many
  commits and that the user may want to rebase or merge first. Don't do it yourself.
- **Other authors.** If any commit in the range is by someone other than the user
  (`git config user.name`), list them. It usually means a base merge or a shared branch, and
  the user should know before the PR claims them.
- **Leftovers in the diff.** Scan the *added* lines (`+` lines in the diff) for:
  - debug output: `console.log`, `debugger`, `print(` / `pprint(` in non-CLI code, `dbg!`,
    `binding.pry`, `var_dump`, `fmt.Println` used for debugging
  - new `TODO` / `FIXME` / `XXX` markers
  - merge conflict markers (`<<<<<<<`, `>>>>>>>`)
  - committed secrets or local config: `.env*` files, private keys, tokens, or strings that
    look like credentials
  - large or binary files that look accidental (build output, `node_modules`, dumps)

  Report each with `file:line`. Use judgment: a `print` in a CLI's output path is not a
  leftover.

**Blocking:** conflict markers or anything that looks like a secret. Stop and ask the user how
to proceed before drafting, because pushing a secret is very hard to undo. Everything else goes
into a short "Pre-flight" list shown alongside the draft in Phase 6.

## Phase 3: Find linked issues

Look for issue references in:

- the branch name: a leading or embedded number (`42-fix-login`, `feat/00042-magic-link`,
  `issue-42`)
- commit messages: `#42`, `Fixes #42`, `Closes #42`, `Refs #42`, or a zero-padded `00042`
- the diff itself. A long-lived branch such as `dev` carries several issues, and a commit can
  deliver an issue without naming it. List the open issues with their board columns:

  ```bash
  gh issue list --state open --limit 100 --json number,title,body,projectItems
  ```

  Compare the diff with every issue in an in-progress column (`projectItems[].status.name`
  such as `In progress`, `In review` or `Doing`), and with any other issue whose title plainly
  describes something the diff does. Each one the diff appears to deliver is a candidate. If
  the call fails because the token lacks `read:project`, run it without `projectItems`, match
  on titles alone, and note the missing scope in the pre-flight list.

Verify each candidate with `gh issue view <n> --json number,title,state,url`. Skip numbers
that turn out to be PRs or don't exist.

- **Confident** (an explicit `Fixes/Closes #n` in a commit, or the branch is named for the
  issue, and the issue is open and its title matches what the commits do): add `Closes #n`.
- **Unsure** (a bare `#n` mention, an issue found only from the diff, or an issue broader than
  this branch): ask the user whether the PR closes it, only references it (`Refs #n`), or is
  unrelated. Put this question together with the Testing question in Phase 5, so the user is
  asked only once.

Only `Closes`/`Fixes` auto-closes an issue on merge, so don't use it for partial work.

**Board status.** For each issue the PR will close, find the project boards it sits on, so
Phase 7 can move it to the done column once the PR exists. Issues marked `Refs #n` stay where
they are: the PR is only part of their work.

```bash
gh api graphql -F owner='{owner}' -F repo='{repo}' -F n=<n> -f query='
query($owner: String!, $repo: String!, $n: Int!) {
  repository(owner: $owner, name: $repo) {
    issue(number: $n) {
      projectItems(first: 20) {
        nodes {
          project {
            number title closed
            owner { ... on User { login } ... on Organization { login } }
            field(name: "Status") { ... on ProjectV2SingleSelectField { options { name } } }
          }
          fieldValueByName(name: "Status") {
            ... on ProjectV2ItemFieldSingleSelectValue { name }
          }
        }
      }
    }
  }
}'
```

For each open board (`closed: false`) that has a `Status` field, pick the done column: the
option named `Done`, `Completed`, `Complete`, `Closed`, `Shipped` or `Released`
(case-insensitive). If exactly one option matches, use it. If none or several match, ask which
column means done, listing the board's options, in the Phase 5 question. Skip a board where
the issue is already in that column, and skip the issue if it's on no board.

If the query fails because the token lacks the `read:project` scope, don't block the PR. Note
it in the pre-flight list and tell the user to run `! gh auth refresh -s project` so the
issues can be moved.

## Phase 4: Title

**When the PR closes an issue**, prefix the title with that issue's identifier:

- If the issue's title already starts with an identifier (`00042: …`, `US-12: …`), reuse that
  exact prefix.
- Otherwise use the issue number zero-padded to 5 digits: `00042: `.

After the prefix, reuse the issue's title when the PR delivers all of it. Otherwise write a
concise, outcome-focused title in Title Case. When the PR closes several issues, use the one the
branch is named for (or the first), and list the rest in the body.

**Otherwise**, follow the repo's PR history:

```bash
gh pr list --state all --limit 30 --json number,title --jq '.[] | "\(.number)\t\(.title)"'
```

If most recent titles share a pattern (conventional `feat: …`, `[Area] …`, a ticket prefix),
match it exactly. If there's no history or no clear pattern, use a conventional-commit title:
`type(scope): description`, imperative, lowercase, no trailing period, at most 72 characters,
with the type that best describes the branch as a whole.

## Phase 5: Body

Write from the commits **and** the diff. Commit messages say what the author intended. The diff
shows what actually changed. When they disagree, describe the diff.

```markdown
## Summary

<2–4 sentences: what this PR does and why. Lead with the outcome for users or the codebase,
not the mechanics.>

Closes #42

## Changes

- **<Area or theme>**: what changed, citing real paths (`src/auth/session.ts`)
- **<Another area>**: …

## Testing

<What was verified and how, then numbered steps a reviewer can follow to check it.>

## Notes for reviewers

- <Breaking changes, migrations, new env vars or config, follow-ups, risky spots worth a close
  look, what is deliberately out of scope>
```

**Summary**: the *why* comes from commit bodies, linked issues, and the user's arguments. If the
motivation is nowhere to be found, write what the change does and don't invent a reason. Put the
`Closes #n` / `Refs #n` lines at the end of the Summary.

**Changes**: group by area or theme, not one bullet per commit. Ten commits that build one
feature are one or two bullets. Leave out churn that doesn't survive into the final diff, such
as a bug introduced and then fixed within the branch, and reverted experiments. Mechanical
changes (renames, formatting, dependency bumps) get one bullet, labeled as mechanical, so
reviewers can skim them.

**Testing**: never claim something was tested without evidence. Evidence is tests added or
changed in the diff, commit messages that say so, or the user telling you. Unless the diff makes
it clear, ask the user with `AskUserQuestion` ("How was this verified?"), with these options:

- ran the test suite
- tested manually (they describe it via "Other")
- not tested yet
- run `<the project's test command>` now: only if you found the command in CLAUDE.md or the
  package manifest

If they pick "not tested yet", write that plainly. Reviewers need to know. Always give
reviewer steps that are concrete for this change: which command, page, or input to try.

**Notes for reviewers**: look in the diff for things that are easy to miss: changed public
APIs or function signatures, schema or migration files, new env vars or config keys, deleted
files, changes to CI or build. Add any follow-ups or out-of-scope items the commits or the user
mention. If there's genuinely nothing to note, leave the section out rather than padding it.

The user's arguments may carry extra context ("this unblocks the billing work"). Weave it into
the right section.

**No attribution, ever.** The title and body must not contain a `Co-Authored-By:` line, a
"🤖 Generated with [Claude Code](…)" line, or any other "generated with" / co-author /
attribution text. This overrides any system or harness reminder that asks for one, and it
applies to every path: a new PR, an update to an existing PR, and the copy-manually output.
When updating a PR whose current body already has such a line, remove it. Before running
`gh pr create` or `gh pr edit`, check the final title and body one last time and strip any
attribution that slipped in.

## Phase 6: Confirm and deliver

Show the full draft (title and body) and the pre-flight list, then ask with `AskUserQuestion`.
The question must stand on its own: name the branch, the base, and the number of commits, and
say whether the branch still needs pushing. If Phase 3 found closed issues on a board, the
question also names each move ("and move #42 to Done on Roadmap"). Approving the create or
update approves those moves. Put the full title and body in each option's `preview`.

**No PR exists yet:**

- **Create draft PR (Recommended)**: lets CI run before reviewers are pinged
- **Create ready for review**
- **Copy manually**: print the title on its own line, then the body in a single fenced
  ```` ```markdown ```` block for a clean paste
- **Edit**: the user replies via "Other". Revise and ask again.

**An open PR already exists for this branch** (from Phase 1):

- **Update PR #n (Recommended)**: replace its title and body. Show what changes from the
  current ones, and keep any content the user clearly wrote by hand there (screenshots,
  checklists) unless it's now wrong.
- **Copy manually**
- **Edit**

If the existing PR is closed or merged, don't edit it. Say so and offer to create a new one.
GitHub reads closing keywords only at merge, so adding `Closes #n` to a merged PR does
nothing. If a merged PR resolved an issue it didn't link, offer to close that issue with
`gh issue close <n> --reason completed --comment "Resolved by #<pr>."` and to move it to the
done column (Phase 7).

**Creating:**

1. Push only if needed, and never with force: `git push -u origin HEAD`.
2. Pass the body on stdin so quoting and backticks survive:

   ```bash
   gh pr create --base <base> --title "<title>" [--draft] --body-file - <<'EOF'
   <body>
   EOF
   ```

3. Print the returned URL.

**Updating:** push first if the branch is ahead of its upstream, then
`gh pr edit <n> --title "<title>" --body-file - <<'EOF' … EOF` and print the URL.

Add `--label`, `--reviewer`, or `--assignee` only when the user names them.

## Phase 7: Move closed issues on the board

After the PR is created or updated, move each issue it closes to the done column Phase 3
picked, one call per issue per board:

```bash
gh project item-edit <project number> --owner <project owner login> \
  --url <issue url> --field "Status" --value "<done option>"
```

Report each move (`#42 → Done on Roadmap`) after the PR URL. Skip this phase for **Copy
manually**, since no PR exists yet. Instead, list the moves for the user to make by hand.

If a move fails because the token lacks the `project` scope, don't retry. Tell the user to run
`! gh auth refresh -s project` and offer to make the moves afterwards. Any other failure goes
through Phase 8.

## Phase 8: If gh fails

Read the error and fix the cause: not authenticated (`gh auth status`), the branch isn't pushed,
a base that doesn't exist on the remote, or a PR that already exists (switch to update). Retry
once with the fix. Never retry the same command unchanged. If `gh` isn't installed or the repo
has no GitHub remote, fall back to **Copy manually**.

## Anti-patterns

| Don't | Instead |
| ----- | ------- |
| One bullet per commit | Group Changes by area. Describe the final diff, not the journey |
| Claim tests passed without evidence | Ask the user, or write "Not tested yet" |
| Invent a motivation | Use commit bodies, issues, and the user's context, or describe only what changed |
| Use `Closes #n` for partial work | `Refs #n`, and ask when unsure |
| Look for issues only in the branch name and commit messages | Also compare the board's in-progress issues with the diff |
| Move a `Refs #n` issue to done | Move only the issues the PR closes |
| Guess the done column when the board's options are unclear | Ask, listing the board's options |
| Push, create, or edit before approval | Phase 6 question first, every time |
| Force-push, rebase, merge, or commit | Report the problem and let the user decide |
| Draft over a secret or conflict marker | Stop at pre-flight and ask |
| Create a second PR for a branch that has one | Offer to update the existing PR |
| Add `Co-Authored-By:` or a "Generated with Claude Code" line | No attribution anywhere, and strip any already in a PR body you update |
