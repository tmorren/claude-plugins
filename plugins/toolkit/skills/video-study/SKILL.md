---
name: video-study
description: Learn from videos cheaply - given a pasted channel or user (TikTok, Instagram, YouTube, X, Vimeo or any site yt-dlp supports) or a single video link, read captions and descriptions first, look at small contact sheets only for videos that teach something, write the techniques up as notes, and, once the user picks which, add them to the skills they belong in (game-craft and pushplay skills in pushplay-kit by default) as a pull request; AI and agent techniques (prompting, Claude Code workflows, skills, hooks, MCP, agent setups) go in the personal toolkit instead. Use when the user pastes a video or channel link and asks what can be learned from it, to "study this channel", or "watch these and improve the skills". Not for questions answered from docs or web pages (use research or deep-research), or for lessons from the session's own work (use game-lessons or toolkit-lessons).
---

# Study videos

Learn what a video or a channel teaches, spending as few tokens and as little
money as possible, and keep what's worth keeping in the skills. Most of the cost
is images: each one Claude reads is roughly 1,500 tokens. So read text first,
look at pictures only where text can't tell you, and look at small grids, not
single frames.

## Keep it cheap

- Text before images. A video whose text shows it teaches nothing is never downloaded.
- Keep command output short: quiet flags (`-q`, `-loglevel error`), long output
  to a file, then `grep` it. Never print a playlist dump, page or transcript into the conversation.
- No subagents. Don't read whole skill files; `grep` them.
- Paid transcription only when the user agrees (step 3).
- Work in `~/video-study/<source>/` (a scratch folder outside every repo). Never
  commit videos, frames or transcripts, and delete the videos when done.

## 1. Tools

Check for `yt-dlp` and `ffmpeg`. If one is missing, give the install command for
this OS and ask before installing. Don't install Whisper unless step 3 needs it.
In a cloud session the video site's hosts may be blocked by the network
settings; ask for them to be allowed rather than working round it.

## 2. Pick the videos

**A single video:** skip to step 3.

**A channel or user:** list it to a file, then show the user only the top 15 by views:

```bash
yt-dlp -q --flat-playlist --print "%(id)s|%(view_count)s|%(duration)s|%(title)s|%(url)s" "<channel url>" > list.txt
```

Suggest 5: the most-viewed whose titles suggest a technique, preferring short
ones, plus any the user's request points at. Wait for their choice. More than 5
only if they ask, and in batches of 5.

If the site refuses (TikTok and Instagram often do), retry once with
`--cookies-from-browser chrome` (or the user's browser). Still refused: stop and
say so, with the error's last line. Don't retry in a loop. Instagram usually needs the cookies.

## 3. Text first

For each video, text only:

```bash
yt-dlp -q --skip-download --write-info-json --write-subs --write-auto-subs --sub-langs "en.*" -o "%(id)s" "<url>"
```

- From the info JSON keep the title, description, duration and chapters; strip
  the subtitles to plain text (drop timestamps and repeated lines).
- No captions and a thin description: ask the user before transcribing. Then use
  local Whisper if it is installed, otherwise OpenAI's transcription API if a key
  is set (about a cent a minute), otherwise say what's missing.
- From the text alone, note what each video seems to teach. Drop and report any
  that clearly teach no technique (a trailer, a meme, a showcase with no how-to).

## 4. Look, only where needed

For each video still in:

```bash
yt-dlp -q -f "b[height<=480]/b" -o "%(id)s.%(ext)s" "<url>"
ffmpeg -loglevel error -i <id>.mp4 -vf "fps=2,scale=240:-1,tile=4x4" <id>_sheet_%02d.png
```

- At most 4 sheets per video: for a longer one, lower `fps` (sheets × 16 ÷ duration)
  so the whole video fits. Read the sheets.
- Only where a sheet shows a fast moment that matters and can't be read (an
  impact, a flash, a pose, a settings panel), pull that moment out at full size:
  `ffmpeg -loglevel error -ss <t> -i <id>.mp4 -frames:v 1 <id>_<t>.png`. At most 3 per video.
- Per video, note every concrete technique: what it is, how it's built (engine,
  node or shader setup, settings, numbers, timings in frames or ms), before and
  after, and when to use it. Mark what the creator **said or showed** apart from
  what you **inferred** from frames.

## 5. Notes and candidates

Write `~/video-study/<source>/notes.md`: per video its link, title and a few
bullet points (no transcripts). Then a **Candidates** list, one line each:
the technique, the video it came from, and where it would go (step 6): an
existing skill by name, a new skill, or a global convention.

For each candidate, `grep -ri` the target skills. Already said: drop it.
Contradicted: flag it, since the fix may be the lesson, or the video may be wrong.

Show the user the candidate list only, and wait for their pick. Nothing worth
adding: say so in a line and stop; the notes file stays for reference.

## 6. Add the picked ones

**Game-making techniques** go in pushplay-kit. Follow `game-lessons`'
`harvest.md` steps 1, 4 and 5 to get the repo, write the changes in and open the
pull request, with these differences:

- The source is a video, not this session's work, so the "proven in this game"
  bar doesn't apply. Write numbers as starting points to tune, and say in the
  pull request that they are untested here.
- Title the pull request by what it adds (not `Lessons:`), and in its body link
  each change to the video it came from and credit the creator. The skill text itself carries no links or names of creators.

**AI and agent techniques** (prompting, Claude Code workflows, skills, hooks,
subagents, MCP servers, agent setups) go in the personal toolkit,
`tmorren/claude-plugins`. Add them through the `new-skill` skill, which first
checks them against everything installed: often the right home is an existing
skill, installed or in the toolkit, not a new one. A technique that changes how
every session works is a candidate for the global conventions, and only with the
user's explicit OK, as `new-skill` says. Credit the video in the commit message,
not in the skill.

**Anything else** (a skill in another repo): follow that repo's own rules for skills.

Either way: write techniques in your own words, and copy no code or text from
videos.

## 7. Report

A few lines: what was learned, what was dropped and why, roughly how many
images were read, and the pull request link.
