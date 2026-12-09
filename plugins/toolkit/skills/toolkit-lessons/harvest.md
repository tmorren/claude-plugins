# Harvest toolkit lessons

Turns every open `lesson-inbox` issue on `tmorren/claude-plugins` into one pull
request on the toolkit. Runs only when the user asks.

## 1. Get claude-plugins

- Look for a clone first, as `new-skill` step 0 says.
- In a cloud session without one, attach `tmorren/claude-plugins` with push
  access using the session's repo-attach tool, then clone it as that tool says.
- Branch from the latest `main`: `lessons/<yyyy-mm-dd>-harvest`. Commit only to
  that branch: installs track `main`, so a push there reaches every machine
  before the user has seen it.

## 2. Read the inbox

```bash
gh api 'repos/tmorren/claude-plugins/issues?labels=lesson-inbox&state=open&per_page=100' \
  --jq '.[] | select(.pull_request == null) | .number'
```

For each issue read its body and comments (`gh api .../issues/<n>/comments`).
Also list open pull requests whose title starts with `Lessons:`
(`gh api 'repos/tmorren/claude-plugins/pulls?state=open&per_page=100'`): what
one of them already adds is a duplicate. An empty inbox: tell the user and stop.

## 3. Sort the lessons

Pick each lesson's home from this table. An issue's *Likely home* is a hint, not
a rule.

| Kind of lesson | Home |
|---|---|
| Applies to every session, and fits in a line or two | `plugins/toolkit/conventions/global.md` |
| Improves an existing toolkit skill | that skill, at the step where it's needed |
| A persona, debug lens, user state, audit lens, design stance or input setup worth having by default | its roster folder, in the format its `README.md` gives |
| A third-party skill (`mattpocock-skills`, any other plugin) was wrong or missed a step | a global convention, or a thin toolkit skill that says "follow `<skill>`, plus…"; third-party skills stay untouched |
| A repeatable job nothing installed does | a new toolkit skill |
| Game-making | a `lesson-inbox` issue on pushplay-kit, as `game-lessons` files it; close this one with that link |

Then, for each lesson:

- Search for it: `grep -ri` across `plugins/toolkit/` and the installed plugins
  under `~/.claude/plugins/`. Already said where it belongs: drop it.
  Contradicted: the fix is the lesson.
- Merge lessons from different issues that say the same thing.
- Run `new-skill` steps 1–3 (inventory, overlap, conflicts) once for the whole
  batch. A duplicate is dropped. A trigger overlap or conflict is kept, with its
  finding written into the pull request (step 5) instead of `new-skill`'s step 4.
- Drop anything below the bar in `SKILL.md` step 2, and strip anything that
  names a project.

Keep a list: issue, lesson, and either the file it goes in or why it was dropped.

## 4. Write them in

Follow the repo's `CLAUDE.md` and `new-skill` step 5. Read the whole target file
before editing it, and put each lesson at the step where an agent needs it,
editing an existing line rather than adding a section wherever you can. Keep
`global.md` short: it is loaded into every session.

Then, from the repo root, run `claude plugin validate .` and the inventory
script from `new-skill` step 1, and check each new item shows up once.

## 5. Open the pull request

Commit, push the branch and open a pull request on claude-plugins, in the global
conventions' pull request format:

- **Title:** `Lessons: <what it adds>`, e.g. `Lessons: wait for the dev server before screenshots, retry flaky gh calls`.
- **Body:** if `global.md` changed, start with **Global conventions changed** and
  quote the new lines, since merging is the user's OK for them. Then a Before and
  After line per lesson, its evidence (in general terms), where it went and why,
  the overlap and conflict findings from step 3, the dropped lessons with a
  reason each, and `Closes #<n>` for every inbox issue harvested, so merging
  empties the inbox.

Give the user one line per lesson added, a count of the dropped ones, and the
pull request's link, and remind them that merged changes reach their machines at
the next start with auto-update on, or after
`claude plugin marketplace update tmorren` and a restart.
