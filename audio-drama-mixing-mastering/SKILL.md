---
name: audio-drama-mixing-mastering
description: Use when mixing and mastering an AI-voiced kids' audio drama. Covers the single-pass multitrack build from raw takes, the doubling and echo checks, the voice chain, speech-to-bed levels, stretching limits, linear loudness normalisation, true peak on the export, and handoff. Principles only.
---

# Audio drama mixing and mastering

Principles only, no examples. Examples narrow invention.

## Multitrack, single pass
- Build every version as a fresh session from the original raw takes. Never feed a mixdown, bounce or processed line back into a mix. A fix goes into the session, not onto an output.
- Use one track per character, plus separate effects, ambience and music tracks. Keep the stems.
- Work in lossless float or 24-bit at one session rate (house value: 44.1 or 48 kHz). Decode each raw take once, and encode to a lossy format once, at export.
- Decide mono or stereo once per project, and record it in the voice bible.
- Apply each process once: one voice chain per character track and one master stage.

## Doubling and echo
- Doubling check, in two parts:
  - each raw take ID appears at most once in the mix, checked against the source record;
  - cross-correlate every pair of overlapping speech tracks and flag any peak at a 30–300 ms lag.
- Remove or separate anything flagged.
- No reverb or delay on dialogue, and never sum a dry copy with a processed copy of the same audio.

## Voice chain and level
- Use the same gentle chain on every character track: low cut, a small mud cut and presence lift, light de-essing, and light compression (house value: about 2:1).
- Set a line's level with gain, not heavier processing.

## Levels
- Speech-to-bed is the short-term loudness (3 s windows) of the voice stem minus that of the bed stem (ambience plus music), averaged over speech-active windows. Keep it at 15–20 dB (house value).
- Reactions sit 6–10 dB under the speaker.
- Duck beds from a smoothed speech envelope, with a fast attack and a release of about 0.5 s (house value).

## Time
- Pace comes from gaps and calmer delivery, not stretching. Re-voice any line that would need more than about 8% stretch (house value). Any unavoidable shift is small and preserves formants.
- Use fades, never hard cuts. Keep listener pauses near-silent.

## Master
- Use two-pass loudness normalisation to the project's integrated target. The owner chooses −16 or −18 LUFS, and the choice is recorded in the voice bible.
- Read normalization_type from the second pass. It must be linear. If it fell back to dynamic, fix the peaks in the mix (gain on the offending line or effect) or lower the target, then rerun. Never use a limiter.
- The true-peak target is −1.5 dBTP or lower. Export (house value: 192 kbps or more), then re-measure true peak on the exported file. If it is over −1.5, lower the target and re-export. Never pass on the lossless figure.
- Check the mix on a phone speaker at low volume.
- TODO (L2): run a mono-fold check only on stereo mixes.

## Handoff
- Name outputs by version, and never overwrite a delivered file.
- Report the length, integrated loudness, true peak, speech-to-bed and bitrate, all measured on the export. Then pass the mix to audio-drama-qa.

## Check before moving on
- The session was built from raw takes in a single pass.
- Both doubling checks are clean.
- Integrated loudness and speech-to-bed were measured, not estimated.
- normalization_type reads linear.
- True peak re-measured on the export is −1.5 dBTP or lower.

---
### Sources (as of 2026-10-29; recheck if stale)
- Lessons from an in-house production, versions 1–7 (2026-10-29)
