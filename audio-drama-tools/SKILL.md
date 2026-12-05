---
name: audio-drama-tools
description: >-
  Use when operating the tools for an AI-voiced audio drama: the
  voice-generation connector (speech, voice design, effects, music), a local
  speech-to-text check, the audio processing toolkit, and the working-file
  layout and backups. Tool, model and format names live only in the dated
  notes at the end. Principles only.
---

# Audio drama tools

Mechanics only. Craft rules live in the other audio-drama-* skills.

## Voice generation
- Make one call per line, one take, by default. Never batch lines and split them afterwards. Pass long text through a prompt file, poll the run, and download the result to a file.
- Use the expressive model with inline tags by default, and the plain model only for a voice that needs no acting tags.
- Tags are English, in square brackets, one short tag per line. Multi-word or unknown tags can be read aloud. Never put directions, names or sound descriptions in the text. Break markup may be ignored, so use punctuation and edit gaps instead.
- Effects and music use their own generators. Keep effects short and specific, and music under dialogue free of lyrics.
- Settings and output format are whatever the connector exposes. Keep raw output exactly as delivered. Don't trust the connector's own transcription without checking it.
- Credits: about 1 credit per character, as observed; recheck each project. Estimate before a large run, regenerate only failing lines, get the owner's sign-off on the cost, and record what each round spent.

## Local speech-to-text
- Run the model on the box. Decode audio to 16 kHz mono float first, because bundled decoders can fail.
- Convert the output to the script's writing system before comparing. The check rules live in audio-drama-qa.

## Processing toolkit
- Measure loudness and true peak with the toolkit's meters, and read the normalisation report as JSON. The thresholds live in audio-drama-mixing-mastering.

## Files and backups
- One episode folder holds:
  - the script, which is the single source of the voicing text;
  - the character sheet and voice bible;
  - raw takes kept untouched, with a source record of each take's ID, session and processing;
  - lossless line cuts;
  - effects at the session rate;
  - the mix script and stems;
  - a timeline per version.
- Before changing a line set, a mix script or a skill, make a dated backup outside the skill folders. Version every output, and never overwrite a delivered file.

## Check before moving on (recording)
- Each line's transcript has been diffed against its script text.
- Each line's duration is plausible, with no cut-offs, bleed or repeats.
- Timbre is consistent per character across lines and sessions, and outliers are flagged.

---
### Tool notes (as of 2026-10-29; will go stale, so recheck)
- ElevenLabs connector `user-Elevenlabs`:
  - speech: `creative_generate_speech` with models `eleven_v4` (expressive, tags) and `eleven_multilingual_v2` (plain);
  - status: `creative_get_flow_run_status`;
  - voices: `creative_list_voices`;
  - voice design: `creative_design_voice` → `creative_get_voice_design_previews` → `creative_save_designed_voice`;
  - sound effects: `eleven_text_to_sound_v2`;
  - music: `eleven_music_v2_5`.
- Connector limits observed:
  - no stability, speed or output-format settings;
  - output is about 128 kbps / 44.1 kHz mono MP3;
  - `creative_transcribe_audio` (`eleven_scribe_v1`) can't read box files and returns the prompt on speech nodes;
  - no balance readout.
- Speech-to-text: faster-whisper `small`, CPU int8. Install with `pip install --break-system-packages faster-whisper opencc-python-reimplemented`, and convert with opencc s2t.
- Processing: ffmpeg with `loudnorm` (two-pass, `linear=true`, `print_format=json`), `deesser`, `acompressor`, `afftdn`, and `ebur128=peak=true` for re-measuring. `rubberband` is available but avoided. Working format is WAV (pcm_f32le/s24le); export is libmp3lame.
- Credits: about 1 credit per character (observed 2026-10).
