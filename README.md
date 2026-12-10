# claude_skills

These are the [Claude Code](https://claude.com/claude-code) skills I use in my own day-to-day
development: committing, opening pull requests, cleaning up comments, tracking work as issues,
and writing up what got done. I built them for myself, but they aren't tied to my setup or
projects, so anyone is
welcome to install and use them. This is a personal project, so it doesn't take
contributions.

- [Installation](#installation)
- [The skills](#the-skills)
  - [`/personal:commit`](#personalcommit)
  - [`/personal:pull-request`](#personalpull-request)
  - [`/personal:comment-cleanup`](#personalcomment-cleanup)
  - [`/personal:issue`](#personalissue)
  - [`/personal:dev-report`](#personaldev-report)
- [How they fit together](#how-they-fit-together)
- [Contributions](#contributions)

---

## Installation

### Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview), installed and logged in
- `git`, which every skill relies on
- Optional: the [GitHub CLI](https://cli.github.com/) (`gh`), logged in with `gh auth login`.
  `/personal:issue` and `/personal:pull-request` need it only to file issues, open PRs,
  look up linked issues and move them on your project board for you. Without it, they give you text to paste in yourself.
  `/personal:commit` uses it only to find the issue a commit delivers, and skips that step
  without it.

### 1. Add the marketplace

Inside a Claude Code session, run:

```
/plugin marketplace add ariavhayempour/claude_skills
```

This registers the repo as a plugin marketplace called **`ariav-skills`**.

### 2. Install the plugin

```
/plugin install personal@ariav-skills
```

You can also run `/plugin` on its own, open **Browse marketplaces → ariav-skills**, and pick
`personal` from the menu.

### 3. Load it

```
/reload-plugins
```

Or restart Claude Code. Then type `/personal:` and the five skills should autocomplete.

### Installing from the terminal

Without opening a session first:

```bash
claude plugin marketplace add ariavhayempour/claude_skills
claude plugin install personal@ariav-skills
```

### Installing for a whole team or repo

To have the plugin offered automatically to everyone who opens a project, add this to that
project's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "ariav-skills": {
      "source": { "source": "github", "repo": "ariavhayempour/claude_skills" }
    }
  },
  "enabledPlugins": {
    "personal@ariav-skills": true
  }
}
```

### Updating

```
/plugin marketplace update ariav-skills
```

Then run `/reload-plugins`.

### Uninstalling

```
/plugin uninstall personal@ariav-skills
/plugin marketplace remove ariav-skills
```

---

## The skills

Everything ships in one plugin called `personal`, so each skill is invoked as
`/personal:<skill>`. Apart from `commit`, they also load on their own when you ask for the
same thing in plain English, such as "write this up as an issue" or "give me today's dev
report".

| Skill | In one line |
|---|---|
| [`/personal:commit`](#personalcommit) | Commit with a message that matches the repo's convention, after you approve it |
| [`/personal:pull-request`](#personalpull-request) | Draft a PR from the branch's commits, then create or update it once you approve |
| [`/personal:comment-cleanup`](#personalcomment-cleanup) | Collapse long comments to one-liners and move the detail into docs |
| [`/personal:issue`](#personalissue) | Turn a rough idea into a GitHub issue that's ready for a board |
| [`/personal:dev-report`](#personaldev-report) | Write an evidence-based report of one day's commits |

---

### `/personal:commit`

Writes a commit message that fits the project's existing style, shows it to you, and commits
only once you approve.

**Usage**

```
/personal:commit                  # use what's staged, or choose from your changes
/personal:commit src/auth.ts      # stage and commit only these paths
```

**How it works**

1. **Picking the change set.** If you name files, it uses exactly those. If something is
   already staged, it uses that as is. Otherwise it takes your changed files. It always
   stages explicit paths and never runs `git add .` or `git add -A`. It leaves out secrets,
   local config such as `.env*`, and build caches, and tells you what it skipped.
2. **Learning the convention.** It checks, in priority order: a commitlint config, commit
   rules in `CLAUDE.md`, and the style of the last 20 commits. If none of those apply, it
   uses [Conventional Commits](https://www.conventionalcommits.org/)
   (`feat`, `fix`, `docs`, `refactor`, ...).
3. **Splitting by topic.** If the changes cover unrelated topics, such as a feature plus an
   unrelated fix or edits to independent areas, it proposes one commit per topic, ordered so
   each builds on the last. A change stays together with its own tests and docs, and it never
   splits on file count alone. It splits by whole file, and it won't split a staged set where
   you staged only some hunks of a file.
4. **Linking the issue.** With `gh`, it lists the repo's open issues and their board columns.
   It compares each commit's diff with the issue named in the branch, the issues in an
   in-progress column, and any issue whose title describes the change. It adds `Fixes #n`
   when the commit delivers the issue and `Refs #n` when it's only part of it. When it can't
   tell, it asks you. That way a PR from a shared branch such as `dev` still closes the right
   issues.
5. **Writing the message.** It picks a scope only when one already exists in the history,
   adds a body only when the *why* isn't obvious from the diff, and keeps the header to
   about 50 characters (72 at most). It adds no `Co-Authored-By` or other attribution
   trailers.
6. **Confirming.** It shows the branch, the number of files, the full message (or every
   message, for a split) and any linked issue, and waits for you to approve, edit, or, for a
   split, choose a single commit instead.
7. **Handling failures.** If a commit hook rejects the message, it fixes the message and
   retries once. If a formatter hook changes files, it re-stages them and makes a new commit.
   If a split stops partway, it tells you which commits landed and what's left.

**Guarantees:** it never pushes, never amends, and never uses `--no-verify`. It runs only
when you invoke it, so Claude never commits on its own.

---

### `/personal:pull-request`

Drafts a pull request from every commit on the current branch and checks the branch for
problems first. It creates the PR, or updates the branch's existing one, only once you approve.

**Usage**

```
/personal:pull-request                                  # compare against the default branch
/personal:pull-request develop                          # compare against another base
/personal:pull-request main unblocks the billing work   # add context for reviewers
```

**How it works**

1. **Finding the commits.** The base is the branch you name, the base of the branch's open
   PR, or the repo's default branch, in that order. It fetches the base and then reads every
   commit message, bodies included, and the full diff. It stops if you're on the base branch
   or there's nothing to compare.
2. **Pre-flight checks.** It warns you about uncommitted work, unpushed commits, a branch
   that's behind its base, and commits by other authors. It also scans the added lines for
   debug output, new `TODO`s, conflict markers, `.env` files and secrets, and reports each with
   `file:line`. A conflict marker or a likely secret stops the draft until you decide what to
   do.
3. **Linking issues.** It finds issue numbers in the branch name and the commit messages and
   checks each one with `gh`. It also compares the board's in-progress issues with the diff,
   to catch an issue that a commit delivered without naming it. It adds `Closes #n` when it's
   sure and asks you when it isn't, using `Refs #n` for partial work. If a merged PR missed an
   issue, it offers to close that issue by hand, since `Closes` lines added after the merge do
   nothing.
   For each issue the PR closes, it finds the project boards the issue is on and the column
   that means done (`Done`, `Completed` and the like), asking you when that isn't clear.
4. **Choosing the title.** If the PR closes an issue, the title takes that issue's prefix,
   such as `00042: Magic Link Login`. Otherwise it follows the style of the repo's recent PR
   titles, falling back to Conventional Commits.
5. **Writing the body** in four sections:
   - **Summary:** what the PR does and why, with the `Closes` lines
   - **Changes:** grouped by area rather than one bullet per commit, describing the final
     diff, not the back-and-forth that got there
   - **Testing:** how the change was verified and steps a reviewer can follow. If the diff
     doesn't show it, it asks you.
   - **Notes for reviewers:** breaking changes, migrations, new config, risky spots and
     follow-ups. It drops this section when there's nothing to say.
6. **Delivering.** You choose one of:
   - **Create draft PR** (the default)
   - **Create ready for review**
   - **Copy manually**
   - **Edit**

   If the branch already has an open PR, it offers **Update PR #n** instead. It pushes the
   branch first if it needs to.
7. **Moving issues on the board.** Once the PR is created or updated, it moves each issue
   the PR closes to the done column of its board. Issues it only references (`Refs #n`) stay
   put. With **Copy manually**, it lists the moves for you to make instead. Moving cards needs
   the `project` scope on your `gh` token (`gh auth refresh -s project`).

**Guarantees:** it never pushes, creates or edits a PR, or moves an issue on the board,
without asking first, and never merges, force-pushes, rebases or commits. It never claims tests passed without evidence. It
adds no `Co-Authored-By` or "Generated with Claude Code" line, and removes one from a PR it
updates.

---

### `/personal:comment-cleanup`

Keeps code comments short. Each comment states one non-obvious *why* on a single line, and
anything longer moves into a docs file.

**Usage**

```
/personal:comment-cleanup                 # only the lines you've changed but not staged
/personal:comment-cleanup src/lib/api/    # these files in full
/personal:comment-cleanup all             # the whole repo
```

**How it works**

1. **Scope.** By default it touches only comments on lines your **unstaged** diff adds or
   changes. It leaves staged work, older comments elsewhere in the file, and files you
   haven't changed alone. It says which files it will process before editing anything.
2. **Classifying each comment** as keep, shorten, move to docs, delete, or strip an ID:
   - Two or more consecutive comment lines always count as a "long comment". It moves them
     to docs and leaves one concise line in their place.
   - Comments that only restate *what* the code does are deleted.
   - It removes planning IDs such as `T5`, `Story 12` or `US-4`, replacing each with the
     technical reason it stood for.
   - It leaves alone: genuine one-line *why* comments, license headers, `TODO`/`FIXME`
     markers, lint and type pragmas, `@param`-style doc tags, and shebangs.
3. **Writing the docs.** Moved content goes into `docs/claude/<area>.md`, or `docs/` if that
   folder doesn't exist. It appends to an existing file for the same area when there is one.
   These docs are written for an AI to read: the fact comes first, with short headings,
   one fact per bullet, and exact symbol names.
4. **Verifying.** It confirms that only comments changed, that no file outside the
   announced set was touched, and that the staged snapshot is unchanged. Then it reports
   what it shortened, moved, deleted or stripped, plus anything it deliberately left alone.

**Guarantees:** it never changes executable code. It moves rationale to docs rather than
deleting it. Comments never point to the docs folder, because those pointers go stale.

---

### `/personal:issue`

Turns a rough description into a GitHub issue in a fixed format: **Story**, **Acceptance
Criteria** and **Technical Notes**. The acceptance criteria are checkboxes, so they show as
progress on a kanban or project board.

**Usage**

```
/personal:issue login page flashes unstyled content on slow connections
/personal:issue                           # it asks what the issue is about
```

**How it works**

1. **Gathering input.** It reads your description and `CLAUDE.md` for the project's
   vocabulary, then classifies the issue as a **feature**, **bug**, **task/chore**, or
   **spike**, which also sets its GitHub issue type: **Bug**, **Feature** or **Task**
   (chores and spikes are Tasks). If the issue could fit two types, it asks you which. It
   quizzes you until the essentials are concrete rather than guessing: who,
   what and why for a feature; expected vs. actual behavior and steps to reproduce for a
   bug; what "done" means for a chore. It also asks about defaults, edge cases and scope.
2. **Investigating the code.** It finds the files the work will touch and the patterns to
   follow, and checks what exists and what doesn't, so the Technical Notes cite real paths.
3. **Choosing the title format.** If the repo's existing issue titles follow a convention
   (`feat: …`, `[Bug] …`, `US-12: …`), it uses that. If not, it starts one: the next issue
   number in the repo, zero-padded to 5 digits, such as `00036: Switchable Chart Types`.
4. **Drafting.** It writes the issue in three sections:
   - **Story:** "As a …, I want …, so that …" for features. Bugs describe expected vs.
     actual behavior with steps to reproduce; chores get a plain "what and why".
   - **Acceptance Criteria:** one concrete, testable `- [ ]` checkbox per behavior, ending
     with the project's check and test commands passing.
   - **Technical Notes:** blockers and dependencies, what it verified in the repo, files to
     add or edit, and what's out of scope.

   It suggests only labels that already exist (`gh label list`).
5. **Delivering.** You choose one of:
   - **Copy manually** (the default): the title, plus the body in one fenced block to paste
     into GitHub, with the issue type and labels listed after it.
   - **File via gh**: it runs `gh issue create` with the issue type, plus labels, assignee
     or project board if you name them, and prints the issue URL. Only organization repos
     have issue types, so on a personal repo it files without one and tells you.
   - **Edit**: you give feedback and it redrafts.

**Guarantees:** it never makes up acceptance criteria or repro steps, bases the Technical
Notes on code it actually read, and never files an issue without asking you first. If `gh` fails, it diagnoses the error and retries once.
If `gh` isn't installed, it falls back to copy-paste.

---

### `/personal:dev-report`

Builds a Markdown report of one day's development from that day's git commits and the diffs
behind them.

**Usage**

```
/personal:dev-report               # today
/personal:dev-report 2026-11-08    # a specific day
```

**How it works**

1. **Finding the output folder.** It uses the first of these that exists:
   `docs/dev_reports/`, `docs/dev-reports/`, `dev_reports/` or `reports/`. If none exist,
   it creates `docs/dev_reports/`. When earlier reports are there, it copies their structure
   and tone.
2. **Gathering commits.** It lists every commit from that day in time order. If there are
   none, it says so and stops.
3. **Measuring the change.** It works out the net lines added and removed and the number of
   files touched. It also points out when generated or data files account for most of the
   churn.
4. **Reading the actual diffs.** It doesn't trust terse commit subjects. It groups commits
   into phases by time and theme, such as morning bug fixes and an afternoon feature.
5. **Checking the current state.** It checks whether the working tree is clean and runs the
   project's tests if it can find a test command.
6. **Writing** `<folder>/YYYY-MM-DD.md` with these sections:
   - **Scope:** commit count, time span, net change, and a sentence on the day's overall arc
   - **Timeline of Changes:** one table per phase, each row tied to a commit hash
   - **Improvements:** concrete wins, with numbers only where they were actually measured
   - **Issues Yet to Be Resolved:** sorted into high, medium and low impact
   - **Current State:** test results and the state of the working tree

**Guarantees:** everything in the report traces back to a commit, a test run, or code it
read. It invents no metrics. It rebuilds the report from git every time and never reuses an
earlier one, overwriting any existing report for that date.

---

## How they fit together

A typical day looks like this:

1. **Plan:** capture work as it comes up with `/personal:issue`.
2. **Build:** write code as usual.
3. **Tidy:** run `/personal:comment-cleanup` on your unstaged changes before you stage them.
4. **Commit:** use `/personal:commit` for a message that matches the repo's style.
5. **Open a PR:** run `/personal:pull-request` to turn the branch's commits into a PR.
6. **Wrap up:** run `/personal:dev-report` at the end of the day for a summary of what shipped.

---

## Contributions

This is a personal project, and I'm not accepting contributions, issues, or pull requests.
You're welcome to install and use the skills as they are.
