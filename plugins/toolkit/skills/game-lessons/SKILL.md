---
name: game-lessons
description: Capture lessons from game work (a feature, a fix, its look, sound or feel) that would help more than one game, as a short `lesson-inbox` issue on Visual-Zone-Development/pushplay-kit; and, when the user asks to harvest lessons in pushplay-kit, turn every open inbox issue into one pull request on the game-craft or pushplay skills. Runs after a game task only when the global conventions' lessons check finds something; also use when the user says "what did we learn", "add this to the game kit", or "harvest lessons" in pushplay-kit (in claude-plugins that means toolkit-lessons; anywhere else, ask which). Not for general lessons about how Claude works (use toolkit-lessons) or improving one repo's own agent setup (use mattpocock-skills:retro).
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

Keep a lesson only if it passes all three:

- **It would change what an agent does**: a number, a technique, a pitfall, an
  order of steps or a check, not something any careful agent already does.
- **It holds for more than this game**: best for every game; at the least,
  other games of the same kind (2D or 3D, an engine, a genre, an art style)
  would clearly hit it too. A lesson only this game would hit (its own feature,
  mechanic or content) is dropped: the user asked on 2026-12-09 for lessons
  that apply to all games, "or more than one at least".
- **It held in this game**: a test, a render, a playtest or the user's verdict
  showed it, not a guess.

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
- **Kind of game:** <e.g. a 3D arena shooter in Babylon.js>
- **Lesson:** <what to do, with numbers and the condition they were measured under>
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
