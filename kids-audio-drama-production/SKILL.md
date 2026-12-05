---
name: kids-audio-drama-production
description: >-
  Use when turning a finished kids' story (ages 3–6) into a produced
  multi-voice audio drama (廣播劇) with AI voices. The end-to-end workflow, in
  six ordered steps: each names the skill to load, its inputs and outputs, its
  gate, and where the owner signs off. Principles only.
---

# Kids' audio drama production (workflow)

Principles only, no examples. Examples narrow invention.

This skill is the order of work. Each rule lives in the step skill named below. Load that skill, run it, and don't start the next step until its gate passes. Story logic (the thinking point, fair clues, who solves it) lives in kids-story-thinking-themes.

## The spine: what the child hears
1. A warm, close, dry narrator.
2. Always knowing who is talking.
3. Always knowing where we are.
4. A world that is alive but never cluttered.
5. Room to answer, and an ending that makes them sleepy.

When in doubt, take a layer away. The owner sets length, language, locale and loudness target, and they are recorded in the project's voice bible.

## Workflow
1. **Script**: audio-drama-script-writing.
   - Sub-steps:
     1. premise and thinking point;
     2. clue map;
     (steps 1-3 and character setup are planned like a novel in audio-drama-script-writing/setup_template.md)
     3. scene outline, then **character setup** (audio-drama-voice-casting, sub-steps 1–8), approved by the owner before any dialogue;
     4. dialogue draft;
     5. sound and cue pass;
     6. read-aloud, eyes-closed test and timing;
     7. clean voicing text;
     8. owner approval.
   - In: the story and the owner's settings.
   - Out: the character sheet, the approved script and the voicing text.
   - Gate: **owner sign-off on the character setup, then on the script**. Nothing is cast, voiced or designed before it.
2. **Casting**: audio-drama-voice-casting.
   - In: the approved character sheet.
   - Out: auditions and the voice bible.
   - Gate: **owner picks every voice by ear**.
3. **Recording**: audio-drama-tools, plus Performance below.
   - In: the voicing text and the voice bible.
   - Out: untouched raw takes and a source record.
   - Gate: the recording checks in audio-drama-tools. **Owner sign-off, with the credit cost stated, before any re-record.**
4. **Sound design**: audio-drama-sound-design.
   - In: the script's cues.
   - Out: a sound plan, the assets and a licence log.
   - Gate: that skill's checks.
5. **Mix and master**: audio-drama-mixing-mastering.
   - In: the raw takes, the assets and the timing, never an earlier mixdown.
   - Out: the session, stems, the lossless master and the delivery file.
   - Gate: that skill's checks (single pass, both doubling checks, linear normalisation, true peak on the export, speech-to-bed).
6. **QA and release**: audio-drama-qa.
   - In: the delivery file and the script.
   - Out: a transcript diff and a defect list.
   - Gate: the release gate there, then **owner sign-off** through the final listen and the real-child test. A defect loops back to the step that caused it.

## Performance
- Every line has an intent, carried by one tag plus punctuation. Vary energy across a scene so it never sounds read.
- The narrator tells plainly and never performs sound effects.
- Pace suits the listener's age, with the measured syllable rate kept in the voice bible. Slowness comes from delivery and gaps, never from stretching.
- Songs are sung or chanted, never spoken flat.

## Working with the owner
- Audition before spending on a full episode.
- On feedback, fix only what is broken, and run QA before the owner hears it again.

## Check before moving on
- Every step's gate has passed, and every owner sign-off is recorded, before delivery.

---
### Sources (as of 2026-10-29; recheck if stale)
- BBC Writersroom radio-drama script library, https://www.bbc.co.uk/writers/scripts/radio-drama (read 2026-10-29)
- Tony Sarrecchia, "How to Write a Killer Audio Drama Script", https://www.tonysarrecchia.com/p/how-to-write-a-killer-audio-drama (read 2026-10-29)
- EpicScribe audio drama templates, https://epicscribe.io/tools/audio-drama (read 2026-10-29)
- Lessons from an in-house production, versions 1–7 (2026-10-29)
