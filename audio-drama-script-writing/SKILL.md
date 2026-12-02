---
name: audio-drama-script-writing
description: Use when writing or rewriting the script of an AI-voiced kids' audio drama. Covers eight ordered sub-steps (with character setup between outline and dialogue) from premise to owner approval, each with its own output and check, plus the craft principles for writing for the ear. The script is the foundation, so nothing is voiced until it passes. Principles only.
---

# Audio drama script writing

Principles only, no examples. Examples narrow invention.

The script is the foundation of the production. Nothing is cast for, voiced or designed until all eight sub-steps have passed and the owner has approved the script.

Plan the story like a novel before any dialogue, by filling audio-drama-script-writing/setup_template.md (covers steps 1-3 and character setup), in this order: story bible (premise, thinking point, theme, setting, world rules by pointer), character profiles, relationship grid, scene plot (goal, conflict, turn, outcome per scene, plus clue map and listener prompts), continuity log, checks and owner approval. Prompt and speech-accuracy rules live in kids-story-thinking-themes.

## Sub-steps (in order; each output is a file, and each check must pass before the next step)
1. **Premise and thinking point.**
   - Out: a short premise and the single thinking point the child should reach.
   - Check: one sentence each; age-appropriate; the thinking point can be reached by listening alone.
2. **Clue map.**
   - Out: every clue the listener needs, when it is heard, the quiet around it, and the fair answer.
   - Check: each clue is audible rather than narrated or visual; it comes before the question; it has quiet around it; the answer follows from the clues alone.
3. **Scene outline.**
   - Out: the scenes in order, with who is in each, its opening sound, its place and time, its beat, and its goal, conflict, turn and outcome.
   - Check: every scene opens on sound; for young listeners at most about three speaking voices per scene besides the narrator (two is better), so split a crowded scene or stage entries and exits; every entry and exit is announced by ear (a sound, a name or a narrator line); the emotional curve settles toward the end.
   - Then run character setup (audio-drama-voice-casting, sub-steps 1–8). The owner approves it before any dialogue is drafted.
4. **Dialogue draft.**
   - Out: dialogue written for the ear, in radio layout.
   - Check: sound and dialogue carry the action and the narrator stays minimal; every line is speakable and natural for its character and matches their speech pattern from the character sheet; characters name each other; there is no exposition dialogue.
5. **Sound and cue pass.**
   - Out: effects, music, ambience and pause cues, each on its own line apart from dialogue, plus the per-scene sound map.
   - Check: every action the listener must know is either heard or spoken; no cue sits inside a dialogue line; silences are marked where the child answers.
6. **Read-aloud, eyes-closed test and timing.**
   - Out: notes from a read-aloud and a timing estimate (spoken syllables at the target pace, plus gaps and pauses).
   - Check: who, where and what can be followed with eyes closed; the estimate is within the owner's length.
7. **Clean voicing text.**
   - Out: the extracted TTS text, one entry per cue, with speaker and at most one tag.
   - Check: a parser and a grep find no labels, directions, cue words, headings or markup; the count of extracted lines matches the script's dialogue cues.
8. **Owner approval.**
   - Out: the owner's sign-off, recorded with the script version.
   - Check: the approved version is the one the voicing text came from. Any later change returns to the step it affects and is re-approved.

## Craft principles
### Layout
- Radio-drama layout: scene headings, a cast list, speaker labels, and effects, music and pause cues each on their own line.
- Only dialogue text is ever voiced. Labels, headings, cues and directions are never spoken.
- The script is the single source of the voicing text.
- At most one short delivery tag per line; the rest of the performance notes live in the voice bible.
- Pronunciation notes for names and hard words sit at the top.

### Writing for the ear
- Paint with sound. If the listener can't hear it, it isn't there.
- Dialogue and sound carry the story. The narrator only bridges what neither can carry; cut narration that a sound or reaction already says.
- No exposition dialogue: characters say only what they would really say.
- Open every scene on sound and establish the place in its first seconds. Mark every change of place or time with an audible transition.
- Characters name each other often.
- Give each character distinct words (rhythm, particles, sentence length) so the writing supports the voice.

### Young listeners
- Short sentences, one idea per line, with catchphrases and sound motifs as anchors.
- Break long speeches with breathing points or a reaction.
- Write numbers as words, and check characters with more than one reading and any invented names.

### Thinking clues and pauses (audio rendering only; the story logic lives in kids-story-thinking-themes)
- A clue is heard rather than narrated, with quiet around it.
- Before the question, a character recaps the clues and asks one clear question. A near-silent pause follows, then a warm re-entry.
- Excitement peaks briefly, and the ending slows.

## Check before moving on
- Every sub-step check has passed, including the owner-approved character setup.
- The owner has approved the script (sub-step 8), and the voicing text came from that version.

---
### Sources (as of 2026-10-29; recheck if stale)
- BBC Writersroom radio-drama script library, https://www.bbc.co.uk/writers/scripts/radio-drama (read 2026-10-29)
- Tony Sarrecchia, "How to Write a Killer Audio Drama Script", https://www.tonysarrecchia.com/p/how-to-write-a-killer-audio-drama (read 2026-10-29)
- EpicScribe audio drama templates, https://epicscribe.io/tools/audio-drama (read 2026-10-29)
- Lessons from an in-house production, versions 1–7 (2026-10-29)
