---
name: doodle-render
description: Final render of a doodle-art-animation film - build, full MP4 at 3800k (and captions for a narrated film), then ffprobe, motion and audio checks and a short delivery summary with file sizes.
disable-model-invocation: true
argument-hint: "[story file] [output.mp4]"
---

# Doodle Render

Make the shareable MP4 of a film in the current working folder and check it before handing it over.

## 1. Set up

- Run from the film's working folder (`pwd` to confirm). Never render inside the plugin folder.
- Arguments given: `$ARGUMENTS` (both optional: first the story file, as in `/doodle-art-animation:doodle-qa`, then the output MP4 name).
- The story is the first argument, otherwise `story.js`. The output is the second argument, otherwise `film.mp4`; the HTML takes the same name with `.html`.
- **Style.** The film's style is the `style:` line at the top of `brief.md` (no `brief.md`, or no such line, means `doodle-draw`). The style folder is `<skill>/styles/<style>`, where `<skill>` is `${CLAUDE_PLUGIN_ROOT}/skills/doodle-art-animation` (if that path was not filled in, `${CLAUDE_SKILL_DIR}/../doodle-art-animation`). In this command, `toolkit/` and `references/` mean that style folder's. The steps below are written for Doodle Draw; for any other style, read its `STYLE.md` first and follow its section for this phase wherever it differs (tools, file names, checks).
- The toolkit lives at `${CLAUDE_PLUGIN_ROOT}/skills/doodle-art-animation/styles/<style>/toolkit`. If that path was not filled in, use `${CLAUDE_SKILL_DIR}/../doodle-art-animation/styles/<style>/toolkit`. Copy in anything the folder is missing, never overwriting existing files: `cp -Rn "<toolkit>/." . || true` (macOS `cp -n` can exit non-zero when files already exist; that is fine).
- Workers: `render.mjs` uses one page per CPU core, at most 8, when `--workers` is not given. That is the fastest setting: headless Chromium draws on the CPU, so on a 4-core machine One Drop drew in 105 s with 4 workers and 187 s with 2, and more workers than cores gain nothing. Pass `--workers N` (fewer than the core count) only if the user says the machine is busy.

## 2. Render

```
sh assemble.sh                                  # if the folder has one: story.js is generated from the plate files
python3 build.py <story> <film>.html
node render.mjs <film>.html <film>.mp4 --bitrate 3800k --strict-fonts
# only when the brief asks for captions in the picture (burned-in, for social or muted playback): a second MP4
node render.mjs <film>.html <film>_cc.mp4 --bitrate 3800k --strict-fonts --captions <style from the brief, else notebook>
```

Run the render in the background and check on it. It prints the frame total first and then progress every 120 frames. Expect about 40–70 ms per frame on a machine with 6 or more cores (a one-minute film takes 1–2 minutes), and about 80 ms per frame plus about a minute of encoding on a 4-core cloud machine (One Drop, 55 s: about 3 minutes in all). Stop and report if a `PAGE ERROR` appears.

## 3. Check the file

```
ffprobe -v error -count_frames -select_streams v -show_entries stream=nb_read_frames,width,height,r_frame_rate -of compact <film>.mp4
python3 motion_check.py <film>.mp4
python3 audio_check.py <film>.mp4          # add --silent for a story made with silent: true
# narrated films: the render also wrote <film>.srt; then
node render.mjs <film>.html --stems --dir qa && python3 audio_check.py <film>.mp4 --narrated --stems qa
ls -lh <film>.mp4 <film>.html; du -sh <film>_frames
```

- The frame count must equal the total `render.mjs` printed, at 1920×1080 and 24 fps.
- `motion_check`: median at least 1.5, still drawings under 5%.
- `audio_check` must not FAIL (it exits 1 on no audio, mono, clipping, or a length mismatch). Report its WARN lines.
- A burned-in render's title line names its caption style (`captions burned in (notebook: sans, halo, fade)`). Run `node text_check.mjs <film>.html --captions <style>` first: every `CAPTION` line is a plate whose captions cover text. Then look at a few of its frames (`node render.mjs <film>.html --stills <frames> --captions <style> --dir qa_cc`): a caption must not cover a bottom card, a label or the hero; move it with the plate's `captions: { pos: 'top' }` and render again.
- Narrated films: the title line of the render says `narrated`, `<film>.srt` exists next to the MP4, the render printed `closed captions: a subtitle track in the MP4` (unless `--no-cc-track` was asked for), and `audio_check --narrated --stems qa` passes (−16 LUFS ±1, true peak at or under −1 dBTP, `under` 15–20 dB). A `WARNING: narration` from the render is a fault, not a note.
- At 3800k the MP4 lands at about 20–30 MB per minute (the 55 s One Drop example is 18 MB).

If anything fails, say what and suggest `/doodle-art-animation:doodle-qa`; don't deliver a failing file as final.

**Then review the sound, unless the film is silent.** This is the first moment an MP4 exists, so it is the first moment `doodle-art-animation:audio-reviewer` can do its job — `audio_check` only measures levels, not whether a cue lands on its moment or a bed hands off cleanly across a seam. Run the agent with the working folder, the HTML, the story file, the MP4, the transition times and `cues.md` if there is one (and, for a narrated film, `vo/voice.json` and `qa/speech.json`), and fix what it fails before delivering. A cue fix means a rebuild and a re-render, so keep it to what matters.

## 4. Deliver

Reply with a short summary:

- the MP4 path, size, length and frame count;
- the HTML path and size (it is also a player: space plays, the arrow keys skip 2 s, `[` and `]` jump between plates, and on a narrated film `c` shows captions and `v` tries the next caption style);
- for a narrated film, the `<film>.srt` captions path (and that the MP4 carries them as a subtitle track), the burned-in `<film>_cc.mp4` and its style when one was made, the voice and provider, and any clip `voice.mjs check` still flags;
- the `motion_check` and `audio_check` result lines;
- the render time and worker count (the `frames:` line names both).

The `<film>_frames` folder holds every frame and the WAV. Give its size and offer to delete it; delete it only if the user agrees.
