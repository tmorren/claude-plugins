---
name: toolkit-lessons
description: After finishing any task, review the session for lessons about how Claude should work that would help in any project (workflow, testing, debugging, git and pull requests, tools, a toolkit skill or convention that was wrong or silent), and add them to the personal toolkit in tmorren/claude-plugins as a pull request - in a toolkit skill, a roster, the global conventions or a new skill. Runs on its own at the end of every task, as the global conventions say; also use when the user says "what did we learn" or "update my skills from this session". Not for game-making lessons (use game-lessons), one repo's own agent setup (use mattpocock-skills:retro), adding a skill the user describes (use new-skill), or work in claude-plugins itself.
---

# Lessons for the toolkit

Every session finds things out about how to work: a step a skill left out, a
check that would have caught a mistake, a tool call that wasted a minute, a
correction the user had to make. This skill sends what would help in other
projects back into the toolkit, so the user never has to make the same
correction twice. Most sessions teach nothing new, and then the whole skill is
one line in the final report.

In game work, `game-lessons` runs first and takes the game-making lessons. This
skill takes the rest.

## 0. Should it run?

Skip it, with no line in the report, when:

- the work is in `tmorren/claude-plugins` itself;
- the task changed nothing (questions, research, reviews);
- the work failed or was abandoned (a failed attempt *can* teach something, but
  only once the right answer is known);
- the user said not to, in this session.

## 1. Gather what happened

From this session only:

- The diff of the task (`git diff` against where the task started).
- The conversation: what took more than one attempt and what finally worked,
  what the user corrected, rejected or had to ask for twice, which tool calls
  were slow, expensive or wasted, which check or test settled a question.
- The skills and conventions that were loaded: did one say something wrong,
  leave out the step that mattered, contradict another, or was there no skill
  for the job?

## 2. Pick the lessons

A lesson clears the bar when it:

- **changes what an agent does**, at a step it can find;
- **holds beyond this project**, in any repo of its kind;
- **was proven in this session**, by a test, a check, a result or the user's
  own words. A guess is not a lesson.

Write each candidate as one line: the lesson, its evidence in this session, and
its home from this table.

| Kind of lesson | Home |
|---|---|
| Applies to every session, and fits in a line or two | `plugins/toolkit/conventions/global.md` |
| Improves an existing toolkit skill | that skill, at the step where it's needed |
| A persona, debug lens, user state, audit lens, design stance or input setup worth having by default | its roster folder, in the format its `README.md` gives |
| A third-party skill (`mattpocock-skills`, any other plugin) was wrong or missed a step | a global convention, or a thin toolkit skill that says "follow `<skill>`, plus…"; third-party skills stay untouched |
| A repeatable job nothing installed does | a new toolkit skill |
| Game-making | `game-lessons`, not here |
| Holds only in this repo | a line in the final report suggesting `/mattpocock-skills:retro` |
| Holds only for this task | nowhere |

Then, for each candidate:

- Get the repo (step 4) and search for it: `grep -ri` across `plugins/toolkit/`
  and the installed plugins under `~/.claude/plugins/`. Already said where it
  belongs: drop it. Contradicted: the fix is the lesson.
- Run `new-skill` steps 1–3 (inventory, overlap, conflicts). A duplicate is
  dropped. A trigger overlap or conflict is kept, with its finding written into
  the pull request (step 6) instead of `new-skill`'s step 4.
- Check open pull requests on claude-plugins whose title starts with `Lessons:`
  (`gh api 'repos/tmorren/claude-plugins/pulls?state=open&per_page=100'`)
  and drop what one of them already adds.

Nothing left: add "Toolkit lessons: nothing new." to the final report and stop.

## 3. Generalise

The toolkit serves every project, so a lesson never names the project, its
people, files or features, and never copies its code. Say what kind of project
it is ("a Next.js app with Postgres", "a CLI in Go") and state the lesson in
general terms, with the condition it was seen under.

## 4. Get claude-plugins

- Look for a clone first, as `new-skill` step 0 says.
- In a cloud session without one, attach `tmorren/claude-plugins` with push
  access using the session's repo-attach tool, then clone it as that tool says.
- Branch from the latest `main`: `lessons/<yyyy-mm-dd>-<topic>`. Commit only to
  that branch: installs track `main`, so a push there reaches every machine
  before the user has seen it.
- No access at all: list the lessons in the final report, say why they weren't
  added, and stop.

## 5. Write them in

Follow the repo's `CLAUDE.md` and `new-skill` step 5. Read the whole target file
before editing it, and put each lesson at the step where an agent needs it,
editing an existing line rather than adding a section wherever you can. Keep
`global.md` short: it is loaded into every session.

Then, from the repo root, run `claude plugin validate .` and the inventory
script from `new-skill` step 1, and check each new item shows up once.

## 6. Open the pull request

Commit, push the branch and open a pull request on claude-plugins, in the global
conventions' pull request format:

- **Title:** `Lessons: <what it adds>`, e.g. `Lessons: wait for the dev server before screenshots, retry flaky gh calls`.
- **Body:** if `global.md` changed, start with **Global conventions changed** and
  quote the new lines, since merging is the user's OK for them. Then a Before
  and After line per lesson, its evidence from the session (in general terms, as
  in step 3), where it went and why, and the overlap and conflict findings from
  step 2.

One pull request per session. Then give the user one line per lesson and the
pull request's link in the final report, and remind them that merged changes
reach their machines at the next start with auto-update on, or after
`claude plugin marketplace update tmorren` and a restart.
