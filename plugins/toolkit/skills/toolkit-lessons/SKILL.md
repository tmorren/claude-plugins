---
name: toolkit-lessons
description: Capture lessons about how Claude should work that would help in any project (workflow, testing, debugging, git and pull requests, tools, a toolkit skill or convention that was wrong or silent), as a short `lesson-inbox` issue on tmorren/claude-plugins; and, when the user asks to harvest lessons in claude-plugins, turn every open inbox issue into one pull request on the toolkit - a skill, a roster, the global conventions or a new skill. Runs after a task only when the global conventions' lessons check finds something; also use when the user says "what did we learn", "update my skills from this session", or "harvest lessons" in claude-plugins (in pushplay-kit that means game-lessons; anywhere else, ask which). Not for game-making lessons (use game-lessons), one repo's own agent setup (use mattpocock-skills:retro), or adding a skill the user describes (use new-skill).
---

# Lessons for the toolkit

Sessions find things out about how to work: a step a skill left out, a check
that would have caught a mistake, a tool call that wasted a minute, a correction
the user had to make. This skill sends what would help in other projects back to
the toolkit, so the user never has to make the same correction twice, in two
cheap steps:

- **Capture** (this page) runs at the end of a task. It files one short issue
  and touches no repo: no clone, no search, no inventory.
- **Harvest** runs only when the user asks. It reads every open inbox issue,
  drops duplicates and turns the rest into one pull request. When the user asks
  to harvest, or you are in claude-plugins, read [harvest.md](harvest.md) and
  follow it instead of this page.

In game work, `game-lessons` takes the game-making lessons and this skill takes
the rest.

## 1. Should it run?

Skip it, with no line in the report, when:

- the work is in `tmorren/claude-plugins` itself (harvest is the only mode there);
- the task changed nothing (questions, research, reviews);
- the work failed or was abandoned (a failed attempt *can* teach something, but
  only once the right answer is known);
- the user said not to, in this session.

## 2. Pick the lessons

Look back over this session only: what took more than one attempt and what
finally worked, what the user corrected, rejected or had to ask for twice, which
tool calls were slow, expensive or wasted, which check or test settled a
question, and which skill or convention said something wrong, left out the step
that mattered, or contradicted another.

Keep a lesson only if it passes all three:

- **It changes what an agent does**, at a step it can find.
- **It holds beyond this project**, in any repo of its kind.
- **It was proven in this session**, by a test, a check, a result or the user's
  own words. A guess is not a lesson.

Send the rest elsewhere: game-making lessons to `game-lessons`; one that holds
only in this repo becomes a line in the final report suggesting
`/mattpocock-skills:retro`; one that holds only for this task goes nowhere.

Don't search the toolkit for it or clone anything: duplicates are dropped at
harvest, where the repo is at hand. Nothing left: stop, with no line in the
report.

## 3. Generalise

claude-plugins and its issues are public, and the toolkit serves every project,
so a lesson never names the project, its people, files or features, and never
copies its code. Say what kind of project it is ("a Next.js app with Postgres",
"a CLI in Go") and state the lesson in general terms, with the condition it was
seen under.

## 4. File it

Write the body to a file in the scratchpad, one block per lesson:

```markdown
### <the lesson in one line>
- **Kind of project:** <e.g. a Next.js app with Postgres>
- **Lesson:** <what to do, and when>
- **Evidence:** <what showed it, in general terms>
- **Likely home:** <global convention / a toolkit skill / a roster / a new skill>, e.g. `repro-matrix`
```

File one issue per session. If this session already filed one, add the new
lessons to it as a comment instead.

```bash
gh api repos/tmorren/claude-plugins/issues \
  -f title='Lesson inbox: <short topics>' -F body=@<body-file> \
  -f 'labels[]=lesson-inbox' --jq .html_url
gh api repos/tmorren/claude-plugins/issues/<n>/comments -F body=@<body-file>
```

In a cloud session, attach `tmorren/claude-plugins` with push access using the
session's repo-attach tool first (don't clone it). No access at all: list the
lessons in the final report and say why they weren't filed.

## 5. Report

One line in the final report: "Toolkit lessons: <n> filed in <issue link>." The
user merges them into the toolkit in batches by asking to harvest lessons in
claude-plugins.
