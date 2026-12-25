# Working in this backlog

This folder is an m2d board: one Markdown note per story, in the m2d
format. Edit the notes directly; no tool is needed. The board note
`backlog.md` holds the columns and the `id_prefix`. It is a board, not a
project: the project is described elsewhere (README.md, the owner's
note).

This file is shared. Copy it unchanged from the m2d format repository
(`backlog/AGENTS.md`, with `CLAUDE.md` beside it). Rules for one
repository go in that repository's own AGENTS.md.

## A story

- A note in this folder: frontmatter `id`, `aliases` (the same id) and
  `priority`, then `# Title` and a status line `#story/<state> Summary`.
- States: a bare `#story` is the funnel (an idea, not yet accepted), then
  `backlog`, `do`, `review`, `done`, as the columns in `backlog.md`.
- New id: the board's `id_prefix`, `-` and four random characters from
  `0123456789ABCDEFGHJKMNPQRSTVWXYZ`, not used in this folder. Put it in
  `aliases` too. An id never changes and is never reused.
- `priority` is the order on the board, lower first. A new story gets the
  highest value plus one unless you are told otherwise; a fraction puts
  it between two others.
- Who works on it: `@name` before the first `##` heading.
- Sections: `## Description`, `## Acceptance Criteria`,
  `## Implementation Notes`, `## Final Summary`.
- Criteria are plain bullets, and a met one gets a `✓` (`- ✓ Login
  works`). Write `- [ ]` only for real actions, since they show up as
  tasks in m2d's views. Never put criteria in a code block.
- Dependencies: `Requires < [[Other story]]` under the status line.
- An epic is a note with `#epic/<state>` and a folder of the same name
  beside it, which holds its stories.

## Where the board lives

The board's state is on the default branch (`main`), not on the branch
you have checked out. Read it from there after `git fetch`.

In a repository that works without branches and merge requests, everything
below that mentions a work branch or a merge happens directly on the default
branch.

- **On `main`, pushed directly, no merge request:** taking a story,
  creating one, `priority`, moving to `review`, `wait` or back, deleting.
  Commits that touch only this folder: `backlog: take PREFIX-7KQ3`.
- **On your work branch, with the code:** the story's content
  (Description, criteria and `✓`, Implementation Notes, Final Summary)
  and, as the last change after rebasing on `main`, `#story/done`.
- Never change a status line or frontmatter on a work branch, except
  that final `#story/done`.

## Working on a story

- Starting, **before you branch:** `git fetch`, then on `main` set
  `#story/do`, `@name` and in Implementation Notes `Taken by <session or
  agent>, <date>`, commit and push. If the push is rejected, `git pull
  --rebase` (no merge commits on `main`) and check that nobody else took
  it. Do not edit a story another session has in `#story/do`, and create
  stories one at a time.
- A claim with no commit on `main` or its branch for 14 days is stale:
  ask the person if you can, then take it over on `main` (change `@name`,
  write `Taken over from <name> by <name>, <date>`) and push. Never take
  over a claim that is not stale.
- Done in code but not tried by a person: `#story/review` on `main`, and
  write what to try and where (the branch or merge request).
- Finished: `#story/done` and a short Final Summary on the work branch,
  so done arrives with the merge. A story that will not be done is
  deleted on `main`, not marked.
- Update the story's content in the same commit as the work, or right
  after. Commit messages reference its id: `(PREFIX-7KQ3)`.
- Anything still open, also what only a person can do (try it, decide),
  is written in the story, not only in a chat or another note.

## Presenting stories to a person

A random id is for tools and commits, not for people to remember. When you
mention a story to a person (in a chat, a report or a commit summary):

- Lead with the title and put the id in parentheses after it: `Calendar
  for dates (M2D-PN58)`. Never give a bare id. In notes, link by note
  name, `[[Calendar for dates]]`.
- When you list several, group them by column (funnel, backlog, do,
  review, done) and number the lines in your answer, so the person can
  reply "take 2". Numbers belong to that answer only; they are never
  written into a note.
- Keep the list short: what is in `do` and `review` first, then the next
  few in `backlog`. Say how many more there are instead of listing all.

The full rules are part 05 of the m2d format specification, and the m2d
agent skill.
