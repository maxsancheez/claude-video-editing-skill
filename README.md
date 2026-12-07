![cover](cover.svg)

# What a Claude video-editing "skill" actually is

A reel by [@minolee.mp4](https://www.instagram.com/reel/Demd07IhRpm/) that went around in October claims you can download a Claude "skill" and have it edit your talking-head videos for you. You can. The skill, though, is a markdown file plus scripts that run ffmpeg and Whisper on your own machine, because Claude can't watch video. I built a small working version that cuts dead air, captions in two- or three-word chunks, keeps text out of TikTok's button zones and mixes in music.

## What the reel says

According to the reel, the whole video was edited by Claude Opus 5.5 and anyone can do it at a "five-year-old" level. The steps are to comment SKILL to get the skill he spent hours perfecting, download the Claude desktop app, open the Code tab, paste a long prompt and drop in your raw video. On screen there's a progress card ("Cutting dead space", "Mixing music") and a five-line house style: white captions of 2–3 words, nothing in TikTok's button zones, graphics on the exact word, voice at 200%, and music at 25% dropping to 10%.

Two parts of that hold up. Skills are real, and they're simple. Each one is a folder holding a `SKILL.md` (name and description up top, instructions below) and sometimes a few scripts. Claude Code keeps the description in context and loads the rest only when a task matches it [1][2], so "get the skill" really does mean downloading a folder of instructions. And Claude Code can run a video edit, because it runs shell commands and can call ffmpeg to cut, caption and mix [5]. Open-source skills that do exactly this already exist [11].

But the rest is oversold. Claude doesn't watch your video at all; the API accepts images (JPEG, PNG, GIF, WebP) and not video [3], and native video input is still an open feature request for Claude Code [4]. Every setup like this pulls still frames and a Whisper transcript and has Claude reason over those. "Non-technical" also still means installing ffmpeg and a speech-to-text model. Claude can do the installing, but you'll be approving terminal commands along the way.

The "comment SKILL" part is a funnel. It's a comment-to-DM automation where you comment a keyword and a bot sends you the link [10], which is fine, except that what's being gated is a prompt. All 15 of the top comments I pulled just say "Skill". And the impressive parts of the reel are the hard parts. Cutting silence and burning captions take a few ffmpeg filters, while fake app UI that pops up on the exact word is custom graphics work, and the reel never shows how that's made.

## How a skill gets loaded

Skills load lazily. Claude only reads the full instructions when your request matches the description.

```mermaid
flowchart LR
  A["You: edit this clip"] --> B["Claude matches skill description"]
  B --> C["Reads SKILL.md"]
  C --> D["Runs bundled scripts"]
  D --> E["ffmpeg renders out.mp4"]
```

The edit itself is a short pipeline, and Claude's part is running it in order and checking frames from the result.

```mermaid
flowchart LR
  R["raw.mov"] --> S["silencedetect"]
  R --> W["Whisper word times"]
  S --> P["plan_edit.py"]
  W --> P
  P --> F["ffmpeg cut + captions + music"]
  F --> O["out.mp4"]
```

Personal skills live in `~/.claude/skills/<name>/SKILL.md` and project skills in `.claude/skills/<name>/SKILL.md` [1]. The `description` field in the frontmatter works as the trigger, and if it's vague the skill never fires. Supporting files like scripts and references cost no context until Claude opens them [1][2]. The open Agent Skills spec uses the same layout (`SKILL.md`, `scripts/`, `references/`, `assets/`), so a skill isn't tied to one tool [2]. The "long prompt" in the reel is more or less the body of a `SKILL.md`.

## The pieces of the edit

Cutting dead air starts with ffmpeg's `silencedetect`, which prints a `silence_start` / `silence_end` pair for every stretch quieter than a threshold (for example `-30dB` for at least 0.4 s) [5]. I flip those into "keep" ranges, pad each cut by 80 ms so words don't get clipped, and keep only those ranges with `select` / `aselect` and `between(t,a,b)`. Then `setpts` and `asetpts` close the gaps.

For captions, Whisper can return word-level timestamps with `word_timestamps=True` [7]. They come from an alignment trick applied at inference time and not from training, so they drift a little [8]. That drift matters right at a cut, where a word's end time can spill past the cut point. My first version dropped those words entirely; clamping the end time to the segment fixed it.

The safe zones were messier than I expected. Every guide uses a 1080×1920 canvas, but the margins don't agree. One TikTok guide says 130 px at the top and 250 px at the bottom [9], and another says 160 px top, 480 px bottom and 120 px on each side [6]. So I went with the bigger numbers. Text that sits a little too high costs nothing, while text under the caption bar gets covered.

Music follows the reel's rule of 25% then 10%, which is a fixed volume curve, and that's what my script does. Sidechain ducking would be better: `sidechaincompress` turns the music down whenever the voice gets loud. The voice has to be the second input, and both tracks need the same format [12].

## Running it

`code/reel-editor/` is a drop-in Claude Code skill. Its `SKILL.md` tells Claude the steps, and `scripts/plan_edit.py` does the planning using only the standard library. Copy the folder to `~/.claude/skills/` and ask Claude to edit a clip; the full commands are in `code/README.md`.

A dry run on the built-in sample data:

```bash
python3 code/reel-editor/scripts/plan_edit.py --demo --out-dir edit
```

```
raw length      12.00s
after cuts       8.18s  (32% dead air removed)
keep segments  3: 0.82-3.18, 4.52-7.28, 7.82-10.88
words kept     24/24
caption cards  9 at y=1113px (tiktok safe zone 160..1440)
   0.13- 0.84  So I edited
   0.88- 1.76  this whole video
   1.78- 2.36  with Claude.
   2.54- 3.14  Step one,
   3.24- 3.95  get the skill.
   4.14- 4.74  Step two,
   5.30- 6.05  open the code
   6.05- 6.90  tab and drop
   6.90- 7.77  your video in.
```

And end to end with real ffmpeg, on a generated 1080×1920 test clip where a tone stands in for speech and the rest is silence:

```bash
python3 code/demo_render.py demo_work
```

```
raw length      12.00s
after cuts       8.18s  (32% dead air removed)
keep segments  3: 0.82-3.18, 4.52-7.28, 7.82-10.88
words kept     9/9
rendered       12.00s -> 8.21s
```

I pulled a frame from the output to check it. The caption shows up in bold white at y=1113, well above TikTok's bottom 480 px.

## Assumptions

| Parameter | Value | Anchored to |
|---|---|---|
| Silence threshold | -30 dB for 0.4 s | Common `silencedetect` example [5]; tune per mic |
| Cut padding | 80 ms each side | Illustrative guess |
| Words per caption | up to 3, break on punctuation or a 0.35 s pause | The reel's "2-3 words" rule; pause length is a guess |
| TikTok safe zone | 160 top, 480 bottom, 120 sides (px) | orsonlord.com guide [6]; smaller numbers elsewhere [9] |
| Reels safe zone | 250 top, 320 bottom, 120 sides (px) | orsonlord.com guide [6] |
| Caption height | 58% down the frame (y=1113) | Roughly where the reel puts its captions |
| Voice gain | 200% | The reel's on-screen prompt |
| Music level | 25% for 3 s, then 10% | The reel's on-screen prompt; 3 s is a guess |

## What I'd tell someone who saw the reel

You don't need to comment anything. A skill is a folder with a markdown file in it, and writing your own house style takes about ten minutes. Write the description the way you'd write a trigger ("use when the user drops a raw .mov"), or it won't load. Use the conservative safe-zone numbers, since the guides disagree by as much as 230 px at the bottom. The step I'd never skip is having the skill pull frames from the finished video and look at them, because that's where bad captions get caught.

## Still open

I don't know what's in his `storytelling-reel-editor.zip`. I didn't comment to get it, so I can't say how the word-synced graphics are made. I'd also like to see how Whisper's word timing holds up on fast talkers or with music under the voice, and whether a fixed music curve is good enough for a 60-second reel or sidechain ducking sounds clearly better.

## Sources

1. [Extend Claude with skills (Claude Code docs)](https://code.claude.com/docs/en/skills): where skills live, how they load, bundled scripts
2. [Agent Skills specification](https://agentskills.io/specification): the open `SKILL.md` folder layout and frontmatter
3. [Vision (Claude Platform docs)](https://platform.claude.com/docs/en/build-with-claude/vision): supported inputs are JPEG, PNG, GIF and WebP images
4. [Feature request: video input in Claude Code (GitHub #12676)](https://github.com/anthropics/claude-code/issues/12676): native video input is still asked for
5. [FFmpeg filters documentation](https://ffmpeg.org/ffmpeg-filters.html): `silencedetect`, `select`, `subtitles`, `sidechaincompress`
6. [Safe zones guide and overlays (orsonlord.com)](https://orsonlord.com/articles/free-safe-zone-overlays-for-reels-tiktok-and-shorts): pixel margins for TikTok, Reels and Shorts
7. [Word-level timestamps in Whisper (Stack Overflow)](https://stackoverflow.com/questions/73822353/how-can-i-get-word-level-timestamps-in-openais-whisper-asr): `word_timestamps=True` since version 20231117
8. [How to obtain word-level timestamps (openai/whisper #1855)](https://github.com/openai/whisper/discussions/1855): word times come from an inference-time trick
9. [Understanding the safe zone (Ramdam)](https://creators.ramd.am/creator-school/understanding-the-safe-zone): smaller margin numbers for the same platforms
10. [Instagram comment automation guide (Manychat)](https://manychat.com/blog/the-ultimate-guide-for-instagram-comment-automation/): how comment-a-keyword-get-a-DM funnels work
11. [6missedcalls/video-editing-skill (GitHub)](https://github.com/6missedcalls/video-editing-skill): open-source ffmpeg editing skill for Claude Code
12. [FFmpeg audio ducking (ffmpeg-micro)](https://www.ffmpeg-micro.com/blog/fixed-music-volume-is-a-compromise-ffmpeg-audio-ducking-isn-t): sidechain input order and format pitfalls

Started from [@minolee.mp4's reel](https://www.instagram.com/reel/Demd07IhRpm/), October 22, 2026.
