![EasyCut tutorial video editing](assets/easycut-home-banner.jpg)

# EasyCut

[简体中文](./README.md) · **English**

**Turn screen recordings and narration into subtitled tutorials.** EasyCut matches speech and captions to the actions on screen, preserves an editable timeline, and exports MP4, ASS and SRT. You can start with captions alone.

[Quick start](#quick-start) · [Example prompts](#example-prompts) · [Output files](#output-files) · [Skill instructions](SKILL.md)

## Quick start

### Install the skill

Send this request to Codex or another agent that supports skills.

```text
Install the EasyCut skill from https://github.com/Rimagination/easycut
```

Basic editing requires Python and FFmpeg. Aligning recorded speech also requires Whisper. For synthetic narration in your own voice, prepare an authorized audio sample and a local Qwen3-TTS model.

### Check the timing of a short recording

Attach a short clip and ask the agent to review the timing before rendering.

```text
List the actions and timestamps in this recording. Draft one caption per action.
Let me check the timing before you render the video.
```

Compare the draft with the clip. For example, the caption for opening a menu should start when the menu appears. Approve the timing before producing the full voiceover.

## Example prompts

### Use my recording and export subtitles

```text
Turn this recording into a tutorial. Match each caption to the action on screen,
use my narration and export a separate subtitle file for Jianying.
Flag any segments that drift out of sync.
```

EasyCut inspects the video, aligns the captions, cleans up false starts and pauses, and exports a synchronized video with ASS and SRT subtitles.

### Fill gaps in an existing voiceover

Supply the video, an SRT file and an authorized reference recording.

```text
Synthesize only the unvoiced lines near the end. Keep every caption start time.
Generate and clean each line separately. Adjust only the end times if necessary.
```

Existing lines and their timing are preserved. Each new segment is cleaned before it is placed on the timeline, avoiding a global change in audio speed.

### Audition one line

```text
Record just this sentence for an MP3 preview.
“After installing the skill, copy the prompt from GitHub.”
```

Expect separate WAV and MP3 files without regenerating the entire narration.

## Output files

Depending on your workflow, keep these files for further editing.

| Stage | Files |
| --- | --- |
| Editable timing | `timeline.json`, `missing_only.srt` or a Qwen timestamp script |
| Per-line audio | `segments_raw/`, `segments_clean/`, `voiceover.manifest.json` |
| Aligned voice | `aligned_voice.wav` or `voiceover.wav` |
| Captions | `subtitles.ass`, `subtitles_adjusted.srt` |
| Jianying imports | `*_jianying_utf8_bom.srt` and `*_jianying_gb18030.srt` |
| Final check | `final.mp4` and sample frames for review |

## Requirements and limits

EasyCut handles editing, captions, synchronization, audio cleanup, callouts, rendering and quality checks. The companion `qwen-voiceover` skill handles voice synthesis. Qwen3-TTS 0.6B is the recommended local model. You can download it from ModelScope before production and run inference from local files.

## Editing and quality checks

- Inspect duration, resolution, frame rate, source audio and key frames. Build `timeline.json` from scenes and captions.
- Align recorded speech and identify repeated takes, mistakes and pauses. Keep hand-edited text and fixed start times.
- Remove leading noise from generated clips and adjust the pace line by line. Change caption end times only when needed.
- Enhance speech, reduce noise, normalize the mix and add arrows, highlights or labels.
- Verify the export with `ffprobe`, loudness checks and a review of representative frames.

## License

MIT License.
