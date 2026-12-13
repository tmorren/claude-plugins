# Harvest game lessons

Turns every open `lesson-inbox` issue on pushplay-kit into one pull request on
the game-craft or pushplay skills. Runs only when the user asks.

## 1. Get pushplay-kit

- Look for a clone first: the current folder, a sibling such as
  `../pushplay-kit`, or any folder whose `git remote get-url origin` is
  `Visual-Zone-Development/pushplay-kit`.
- In a cloud session without one, attach the repo with push access using the
  session's repo-attach tool, then clone it as that tool says.
- Branch from the latest `main`: the branch the session was given if it has one,
  otherwise `lessons/<yyyy-mm-dd>-harvest`. Never commit to `main`: a push there
  reaches every game.

## 2. Read the inbox

```bash
gh api 'repos/Visual-Zone-Development/pushplay-kit/issues?labels=lesson-inbox&state=open&per_page=100' \
  --jq '.[] | select(.pull_request == null) | .number'
```

For each issue read its body and comments (`gh api .../issues/<n>/comments`).
Also list open pull requests whose title starts with `Lessons:`
(`gh api 'repos/Visual-Zone-Development/pushplay-kit/pulls?state=open&per_page=100'`):
what one of them already adds is a duplicate. An empty inbox: tell the user and
stop.

## 3. Sort the lessons

Read pushplay-kit's `docs/writing-skills.md`, section *Lessons from making
games*. It sets the bar (changes what an agent does, holds beyond the game it
came from, proven there) and the table of where each kind of lesson goes.

For each lesson in the inbox:

- Search the skills for it (`grep -ri` across `plugins/`). Already said where it
  belongs: drop it. Contradicted: the fix is the lesson. Said only in an
  engine's skill (or one genre's sheet) but true for any game: the lesson is its
  general form in the topic skill, leaving the engine's skill its specifics.
- Merge lessons from different issues that say the same thing; keep the
  clearest numbers and both conditions.
- Drop anything below the bar, and strip anything that names a game. Read
  each lesson down to its principle: the recipe, the tuned values and the story
  stay in the pull request.
- A lesson the kit caused or could catch becomes a kit issue (What to build /
  Blocked by / Acceptance criteria), linked from the pull request, not a skill
  line.
- Where a lesson lands on a line that is already a recipe or one game's
  numbers, shorten that line in the same change. A harvest that adds nothing is
  fine: close the issues with a line each on why.
- Pick its home from the table. An issue's *Likely home* is a hint, not a rule.

Keep a list: issue, lesson, and either the file it goes in or why it was dropped.

## 4. Write them in

Follow pushplay-kit's `AGENTS.md` and `docs/writing-skills.md`. Read the whole
target skill (or sheet) before editing it, and put each lesson at the step where
an agent needs it, editing an existing line rather than adding a section
wherever you can. A lesson for a genre with no sheet gets a new sheet from the
`genres` skill's template, and its row in that skill's table.

Then run `npm run lint`; it must pass. Lessons change only Markdown, so leave
`npm test` to CI, unless you changed a script, a hook or anything in `kit/`: then
run it too (setup is in `AGENTS.md`).

## 5. Open the pull request

Commit, push the branch and open a pull request on pushplay-kit, following its
pull request template if it has one, otherwise the global conventions:

- **Title:** `Lessons: <what it adds>`, e.g. `Lessons: coyote time on moving platforms, toon outline cost`.
- **Body:** a Before and After line per lesson, its evidence (in general terms),
  where it went and why; then the dropped lessons with a reason each; then
  `Closes #<n>` for every inbox issue harvested, so merging empties the inbox.

Give the user one line per lesson added, a count of the dropped ones, and the
pull request's link.
