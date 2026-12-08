---
name: game-lessons
description: After finishing work on a game (a feature, a fix, its look, sound or feel), review the session for lessons that would help any game of its kind, and add them to the game-craft or pushplay skills in Visual-Zone-Development/pushplay-kit as a pull request - in the topic skill, the 2D or 3D part of it, the engine's skill, the genre's sheet or the art style's sheet. Runs on its own at the end of every game task, as the global conventions say; also use when the user says "harvest lessons", "what did we learn", or "add this to the game kit". Not for general lessons about how Claude works (use toolkit-lessons), improving one repo's own agent setup (use mattpocock-skills:retro) or for work in pushplay-kit itself.
---

# Lessons from game work

Every game session finds things out: a number that took several tries, a
pitfall, a skill that was wrong or silent. This skill sends what would help the
next game back into the game kit, so it isn't learned twice. Most sessions teach
nothing new, and then the whole skill is one line in the final report.

## 0. Should it run?

Skip it, with no line in the report, when:

- the work is in pushplay-kit itself;
- the task didn't change the game (questions, research, reviews, a version bump
  or copy edit only);
- the work failed or was abandoned (a failed attempt *can* teach something, but
  only once the right answer is known);
- the user said not to, in this session.

## 1. Gather what happened

From this session only:

- The diff of the task (`git diff` against where the task started) and any
  decisions written into the game's `DESIGN.md`, `STYLE.md` or tuning.
- The conversation: what took more than one attempt and what finally worked,
  what the user corrected or rejected, which numbers were tuned and to what,
  which renders, tests or playtests settled a question.
- The skills that were loaded: did one say something wrong, leave out the step
  that mattered, or was there no skill for the job?

## 2. Pick the lessons

Clone or find pushplay-kit (step 4) first if it isn't at hand, and read its
`docs/writing-skills.md`, section *Lessons from making games*. It sets the bar
(changes what an agent does, holds beyond this game, proven in this game) and
the table of where each kind of lesson goes: a topic skill (under its 2D or 3D
part when it only holds there), an engine's skill, a genre sheet in the `genres`
skill, an art style's sheet, the `pushplay` plugin, or nowhere.

Write each candidate as one line: the lesson, its evidence in this session, and
its home. Then:

- Search the skills for it (`grep -ri` across `plugins/`). Already said where
  it belongs: drop it. Contradicted: the fix is the lesson. Said only in an
  engine's skill (or one genre's sheet) but true for any game: the lesson is
  its general form in the topic skill, leaving the engine's skill its specifics.
- Drop anything that holds only for this game, or rests on a guess.
- Check open pull requests on pushplay-kit whose title starts with `Lessons:`
  (`gh api 'repos/Visual-Zone-Development/pushplay-kit/pulls?state=open&per_page=100'`)
  and drop what one of them already adds.

Nothing left: add "Game lessons: nothing new for the game kit." to the final
report and stop.

## 3. Strip out the game

pushplay-kit is public and games can be private. A lesson never names the game,
its characters, maps or files, and never copies its code. Say what kind of game
it is ("a 3D arena shooter", "a 2D platformer with a tile map") and state the
lesson in general terms, with numbers and the condition they were measured
under.

## 4. Get pushplay-kit

- Look for a clone first: a sibling folder such as `../pushplay-kit`, or any
  folder whose `git remote get-url origin` is
  `Visual-Zone-Development/pushplay-kit`.
- In a cloud session without one, attach the repo with the session's
  repo-attach tool, then clone it as that tool says.
- Branch from the latest `main`. Use the branch the session was given for
  pushplay-kit if it has one, otherwise `lessons/<yyyy-mm-dd>-<topic>`. Never
  commit to `main`: a push there reaches every game.
- No access at all: list the lessons in the final report, say why they weren't
  added, and stop.

## 5. Write them in

Follow pushplay-kit's `AGENTS.md` and `docs/writing-skills.md`. Read the whole
target skill (or sheet) before editing it, and put each lesson at the step where
an agent needs it, editing an existing line rather than adding a section
wherever you can. A lesson for a genre with no sheet gets a new sheet from the
`genres` skill's template, and its row in that skill's table.

Then run `npm run lint` and `npm test` in pushplay-kit (setup for the tests is in
its `AGENTS.md`). Both must pass; if the tests can't run here, say so in the pull
request.

## 6. Open the pull request

Commit, push the branch and open a pull request on pushplay-kit, following its
pull request template if it has one, otherwise the global conventions:

- **Title:** `Lessons: <what it adds>`, e.g. `Lessons: coyote time on moving platforms, toon outline cost`.
- **Body:** a Before and After line per lesson, its evidence from the session
  (described in general terms, as in step 3), and where it went and why.

One pull request per session. Then give the user one line per lesson and the
pull request's link in the final report.
