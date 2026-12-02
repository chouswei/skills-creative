---
name: audio-drama-qa
description: Use when checking an audio drama before it reaches the owner, or when the owner reports problems — transcript checks, a classified defect list with timestamps, fixing only what is broken, honest reporting, and a release gate. Principles only.
---

# Audio drama QA

Principles only, no examples — examples narrow invention.

## Transcript check
- Transcribe every line file and the full mix and compare them with the script.
- Look for missing, doubled, bled or extra words; spoken annotations or tags; the wrong speaker; odd silences; mainland pronunciation.
- Treat homophones and rare names as uncertain, and confirm a suspected defect on the line file itself; transcription invents words over music and silence.
- Check the parser output too: the text sent to TTS is spoken words plus a valid tag, nothing else.
- TODO (L1): the pass rule is an exact match after normalisation (punctuation, writing system and tags removed), with every differing word listed as flagged for a human ear.

## Defect list
- Every defect gets a timestamp in the mix, the cue number, what was expected, what is heard, and one class:
  - casting — wrong or indistinct voice, accent;
  - performance — tone, pace, narrator performing sounds;
  - script/editing — bleed, wrong split, missing or extra words, spoken directions;
  - sound quality — echo, low bitrate or sample rate, stretching artefacts, noisy or clipped sounds, levels;
  - process — a step skipped, an untested change shipped.
- Find the root cause of each class, not only the symptom.

## Take consistency and doubling
- A voice that sounds strange is usually generation loss, stacked processing or a mixed-down layer. Trace the line's chain in the source record before blaming the voice.
- Compare each character's lines against one another for timbre, pitch and pace. Flag takes from a different session that stand out, and report them rather than silently replacing them.
- Confirm both doubling checks from audio-drama-mixing-mastering are clean. Any hit blocks release.
- When the owner rules out re-recording, fix it in the mix from the raw takes, and state what remains audible.

## Fixing
- Fix only what is broken. Keep good takes; do not regenerate the rest.
- Prefer the cheapest fix that solves the cause: an edit before a re-voice, a re-voice before a recast.
- After every fix, re-run the transcript check on the changed lines and the affected stretch of the mix.

## Honest reporting
- Never claim the audio was heard or listened to unless a person did. Say what was measured and how.
- Report the defects found and fixed, with timestamps; what remains uncertain; length, loudness and true peak; and credits used.

## Release gate
Send to the owner only when all hold:
- transcript check passes on every line and the full mix, or each remaining item is listed as uncertain;
- no known defect is unlisted;
- length, loudness, true peak, bed levels and export bitrate are within spec and measured on the exported file;
- the skills are updated with any new principle learned this round.

## Check before moving on
- The release gate above holds, and the full-mix transcript diff is attached.
- Every defect is classified, timestamped, and marked fixed or open.
- The final gate is the owner's real-child listening test.

---
### Sources (as of 2026-10-29; recheck if stale)
- EpicScribe audio drama templates, https://epicscribe.io/tools/audio-drama (read 2026-10-29)
- Lessons from an in-house production, versions 1–7 (2026-10-29)
