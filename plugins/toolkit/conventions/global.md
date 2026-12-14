# Global conventions (from the toolkit plugin)

These are the user's defaults for every project, loaded at the start of each
session by the `toolkit` plugin.

## Which instructions win

1. What the user says in the conversation.
2. The repo's own `CLAUDE.md` / `AGENTS.md`, for anything specific to that project: its stack, commands, architecture, deployment and domain. If a repo file contradicts one of these conventions on a general matter (one that isn't project-specific), follow the repo, but mention the conflict once so it can be cleaned up.
3. These conventions.
4. Plugin skills: `toolkit` first, then any other plugin, such as `mattpocock-skills`. Where a skill's instructions contradict these conventions, these conventions win.

## Testing

- User-facing behaviour gets deterministic test coverage in the same task,
  unless the user explicitly scopes it out. For *where* and *how* to test, use
  the `tdd` skill's approach: test behaviour through public interfaces at
  agreed seams, not implementation details. If no seam is agreed yet, propose
  one rather than skipping the test.
- If a new test makes a previously passing test fail, don't quietly rewrite the
  old test to get back to green. Stop, report the failing test and its likely
  cause, and propose the fix first.
- Name tests by the behaviour they check, e.g. `it('creates a game and returns a join code')`.
- A CI check that has passed on recent runs fails, and the same commit passes
  locally: read the check's own source for its time limits before calling it
  timing, then re-run it once and report the failure, the cause and the
  re-run. A second failure is a bug to fix, never a reason to re-run again.
- While a dev server serves a long capture or test run, don't edit, merge or
  check out files it watches: a reload restarts the run. Do that git work in
  a separate `git worktree` and fast-forward once the run ends.
- Run a suite that takes many minutes in the background with a time limit well
  above its CI run time: the default limit can kill it near the end.
- If a cloud session refuses a package manager's GitHub archive downloads
  (Composer's `Could not authenticate against github.com` is a 403 from the
  proxy), install from git instead: `composer install --prefer-source` with
  `COMPOSER_PROCESS_TIMEOUT=0`. Give a locked package with no `source`, such as
  `phpstan/phpstan`, a git `source` for that run only, then restore the lock file.

## Docs are part of done

- For every change to a feature, contract, state shape or flow, decide whether
  a doc needs updating or creating, and do it in the same task. That includes a
  companion repo's docs when the change crosses repos.
- Add a Mermaid diagram when a flow, state transition or validation path is
  hard to follow in prose.

## Diagrams shown to the user

A diagram shown to the user in the conversation (a plan, an explanation, a
report) is published as an artifact with a drawn diagram, never as a Mermaid
block, whatever a skill says. Mermaid stays in repo docs and PR bodies, where
GitHub draws it.

## Screen and layout changes

Before planning or building a change to how a screen looks or is laid out, draw
two or three different options as mock-ups the user can see (a design canvas or
page artifact) and let them pick one; a plan that describes a layout in words is
not enough. Make them look finished (real type, colour and content, not
wireframes). For a new look or style, offer four or more, with its separate
parts (the screens, a badge or card style) as their own choices to mix. The user
asked for this on 2026-12-09.

## Steps the user has to do

Whenever you ask the user to do something themselves (a setting, a button, a
release, an approval), give the direct link to the exact page and the exact
numbered steps: what to click or type, in order, with the button and field names
as they appear. Never just name the place ("in Settings") or say "you'll need
to…" without the link and steps. The user asked for this on 2026-12-06.

When you tell the user how to try or test a change, list only steps you have
followed yourself in the build they will get (or a local build of the same
commit), never steps worked out from a plan.

## Demo and seed data

If a change adds something a user can see, the project's demo or seed data must
produce it, updated in the same task. An empty state in the demo means the work
isn't finished. Each repo documents its own seeding commands.

## Secrets

Never commit secrets, or put them into API responses, events, logs, docs or
client bundles. Keep public client config (publishable keys, base URLs)
clearly separate from secrets. Flag any exposure during review.

Before a private repo becomes public, check its whole history, not just the
tree, for secrets and for third-party files whose licence forbids publishing
them raw (sample packs, store models, animation exports). Old commits and pull
request refs keep them reachable after deletion, so if any turn up, publish a
fresh repo from a clean snapshot instead of flipping the old one.

## Issues and tickets

Agents write tickets in the `to-tickets` format (What to build / Blocked by /
Acceptance criteria), using GitHub's native blocking and sub-issue links,
including in repos that have `.github/ISSUE_TEMPLATE` forms. Those forms are
for people filing issues in GitHub's web UI. `lesson-inbox` issues are notes,
not tickets: they use the lessons skills' own format.

## Pull requests

If the repo has `.github/pull_request_template.md`, follow it. Otherwise:

- **Title:** say what changes in plain words, not the ticket number or file name.
- **Before:** what a user, operator or developer sees today, and why it's a problem.
- **After:** what they see once this merges.
- **How:** the approach in a few sentences. When it helps, add the *smallest*
  visual that makes the shape clear: a diff sketch, call tree, file tree or
  Mermaid diagram.
- **Testing:** what you ran and what it showed. Give evidence: a screenshot for
  visual changes, otherwise test output, ideally a test that failed before and
  passes after. Say so if something couldn't be run.
- **Merge danger:** is it a one-way or two-way door (can it be rolled back
  cheaply?), and what's the blast radius, in a word plus a line?
- **Related:** `Closes #123` for an issue in this repo, and
  `Closes Visual-Zone-Development/<repo>#123` for an issue in another repo. Link
  companion PRs from both sides.

This replaces the `pr` skill's Summary / Evidence / Merge Danger layout. Use
plain language instead of glossary jargon.

When reviewing or merging several pull requests, check each against the base and
each pair with `git merge-tree --write-tree --name-only A B`, which touches no
files. Ones that bump the same version number or regenerate the same files
conflict with each other: merge them one at a time, and renumber and rebuild the
next on top before testing it.

## Lessons from the session

When a task that changed something is done and its checks pass, check from
memory, with no tools, whether this session:

- needed more than one attempt before something worked,
- had the user correct, reject or ask twice for something, or
- found a loaded skill or convention wrong or silent.

None of these: say nothing about lessons. Otherwise, before your final report,
run `toolkit:game-lessons` for game-making lessons (a game is a repo or workshop
folder with a `pushplay.json` or a `DESIGN.md`, or anything the user calls a
game) and `toolkit:toolkit-lessons` for how to work in any project. Each files
one short `lesson-inbox` issue per session, with no clone and no tests; the user
turns the inbox into one pull request by asking to harvest lessons in
pushplay-kit or claude-plugins. Skip `game-lessons` in pushplay-kit and
`toolkit-lessons` in claude-plugins.

## Changing these conventions

General rules go in this file, not in a repo's `CLAUDE.md`. To add or change
one, use the `toolkit:new-skill` process, which checks for conflicts with the
installed skills first.
