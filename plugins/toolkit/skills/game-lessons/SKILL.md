---
name: game-lessons
description: Capture lessons from game work (a feature, a fix, its look, sound or feel) that would help games unlike the one it came from, as a short `lesson-inbox` issue on Visual-Zone-Development/pushplay-kit; and, when the user asks to harvest lessons in pushplay-kit, turn every open inbox issue into one pull request on the game-craft or pushplay skills. Runs after a game task only when the global conventions' lessons check finds something; also use when the user says "what did we learn", "add this to the game kit", or "harvest lessons" in pushplay-kit (in claude-plugins that means toolkit-lessons; anywhere else, ask which). Not for general lessons about how Claude works (use toolkit-lessons) or improving one repo's own agent setup (use mattpocock-skills:retro).
---

# Lessons from game work

Game sessions find things out: a number that took several tries, a pitfall, a
skill that was wrong or silent. This skill sends what would help the next game
back to the game kit, in two cheap steps:

- **Capture** (this page) runs at the end of a game task. It files one short
  issue and touches no repo: no clone, no search, no tests.
- **Harvest** runs only when the user asks. It reads every open inbox issue,
  drops duplicates and turns the rest into one pull request. When the user asks
  to harvest, or you are in pushplay-kit, read [harvest.md](harvest.md) and
  follow it instead of this page.

## 1. Should it run?

Skip it, with no line in the report, when:

- the work is in pushplay-kit itself (harvest is the only mode there);
- the task didn't change the game (questions, research, reviews, a version bump
  or copy edit only);
- the work failed or was abandoned (a failed attempt *can* teach something, but
  only once the right answer is known);
- the user said not to, in this session.

## 2. Pick the lessons

Look back over this session only: what took more than one attempt and what
finally worked, what the user corrected or rejected, which numbers were tuned
and to what, which render, test or playtest settled a question, and which loaded
skill said something wrong or left out the step that mattered.

Every line in a kit skill becomes a rule for every game, so most of what a
session finds out stays in its game (its `DESIGN.md`, its tests). Keep a lesson
only if it passes all of these (pushplay-kit's `docs/writing-skills.md`,
*Lessons from making games*, is the full bar):

- **A mistake, not a preference**: a pitfall, a wrong default, a missing check
  or a step in the wrong order. What the user liked or rejected on this game (a
  layout, a sound palette, where a button sits) is its taste, and belongs in
  the game's own `DESIGN.md`. A number tuned for this game's content is not a
  lesson either.
- **It helps games unlike this one**: you can name two games of other kinds
  (other genres for a topic, other games in the engine for an engine) that
  would hit it. If the only ones you can name are this game in another setting,
  drop it.
- **The principle, not the recipe**: one or two sentences, with at most one
  number and the condition it was measured under. The story of how it was found
  goes under *Evidence*.
- **Not a kit bug**: if PushPlay's kit, runtime files or check caused it or
  could catch it, say so under *Kit fix*: the harvest files a kit issue rather
  than writing a workaround into a skill.
- **It would change what an agent does, and it held**: not something any
  careful agent already does, and a test, a render or a playtest showed it.

Don't search the kit for it or clone anything: duplicates are dropped at
harvest, where the kit is at hand. Nothing left: stop, with no line in the
report.

## 3. Strip out the game

pushplay-kit and its issues are public, and games can be private. A lesson never
names the game, its characters, maps or files, and never copies its code. Say
what kind of game it is ("a 3D arena shooter", "a 2D platformer with a tile
map") and state the lesson in general terms, with numbers and the condition
they were measured under.

## 4. File it

Write the body to a file in the scratchpad, one block per lesson:

```markdown
### <the lesson in one line>
- **Came from:** <e.g. a 3D arena shooter in Babylon.js>
- **Other games it would help:** <two of other kinds, e.g. a 2D platformer, a puzzle game>
- **Lesson:** <the principle in one or two sentences; at most one number, with its condition>
- **Kit fix:** <what the kit could fix or check instead, or "none">
- **Evidence:** <what showed it, in general terms>
- **Likely home:** <topic skill / engine skill / genre sheet / art-style sheet / pushplay plugin>, e.g. `game-feel`
```

File one issue per session. If this session already filed one, add the new
lessons to it as a comment instead.

```bash
gh api repos/Visual-Zone-Development/pushplay-kit/issues \
  -f title='Lesson inbox: <short topics>' -F body=@<body-file> \
  -f 'labels[]=lesson-inbox' --jq .html_url
gh api repos/Visual-Zone-Development/pushplay-kit/issues/<n>/comments -F body=@<body-file>
```

In a cloud session, attach pushplay-kit with push access using the session's
repo-attach tool first (don't clone it). No access at all: list the lessons in
the final report and say why they weren't filed.

## 5. Report

One line in the final report: "Game lessons: <n> filed in <issue link>." The
user merges them into the kit in batches by asking to harvest lessons in
pushplay-kit.
