---
name: ai-generation-review
description: Review any AI-generated image or video against references, find errors, trace the root cause and fix it at the lowest cost. Use for QC of frames, renders and shots on any project.
---

# AI Generation Review

Review every AI image or video the same way: define correct, run system checks, run human checks, classify the error, trace the root cause, fix at the cheapest level, verify in context. Works for any project, tool or model.

## 1. Define correct first

Before judging, collect:

- Identity references: character sheets, product shots, logos, location plates
- Brief or script: what should happen, who says what, intended duration
- Previous shot or asset: positions, props, facing direction, time of day, object state
- Project rules: style, no text in renders, safe framing, audio rules, banned elements

If a reference is missing, get or make it before judging.

## 2. System review (measurable)

1. **Contact sheet (video):** sample frames across the whole clip. Errors often appear late.
   `ffmpeg -y -i clip.mp4 -vf "fps=16/DURATION,scale=480:-1,tile=4x4" -frames:v 1 strip.png`
2. **Side by side with reference:** compare part by part (face, hair, outfit, accessories, colors, lettering, props), not overall impression.
   `ffmpeg -y -i frame.png -i ref.png -filter_complex "[0]scale=-1:720[a];[1]scale=-1:720[b];[a][b]hstack" compare.png`
3. **Zoom on high-risk areas:** hands, eyes, teeth, text, jewelry, small props, contact points (hand on door, cup in hand).
4. **Speech to text:** transcribe dialogue and compare word for word with the script; check speaker order and that only the speaker's lips move. Note where each line ends.
   ```python
   from faster_whisper import WhisperModel
   m = WhisperModel("medium.en", compute_type="int8")
   segs, _ = m.transcribe("clip.wav", beam_size=5, word_timestamps=True, vad_filter=True)
   for s in segs: print(round(s.start,1), round(s.end,1), s.text)
   ```
5. **Silence check:** a silent shot must transcribe empty.
6. **Technical:** duration, resolution, aspect, fps, audio track present, plays fully.
   `ffprobe -v error -show_entries format=duration:stream=width,height,r_frame_rate -of compact clip.mp4`

## 3. Human review (judgment)

- **Logic and physics:** no one appears from nowhere, no self-moving objects, real exits, gravity.
- **Continuity:** props, positions, marks or stains, lighting, time of day match the previous shot.
- **Eyeline:** characters look at who they talk to.
- **Screen direction:** left and right consistent across cuts.
- **Scale:** believable relative size and distance.
- **Anatomy:** five fingers, natural joints, believable grips.
- **Performance:** expression and timing fit the line and emotion.
- **Intent:** the shot does its story job; planted details visible.
- **Rules:** no unwanted text, action in safe area, audio rules kept.
- **Awkward test:** if it makes you look twice for the wrong reason, it is an error.

## 4. Classify the error

| Type | Examples |
|---|---|
| Identity | Face drift, wrong outfit, missing accessory |
| Continuity | Missing prop or person, changed position, removed story detail |
| Logic or physics | Self-moving objects, impossible exits |
| Anatomy | Extra fingers, bent limbs, unnatural grip |
| Staging | Wrong eyeline, flipped direction, wrong scale |
| Audio | Wrong word or speaker, mumbling, stray speech |
| Temporal drift | Fine at start, degrades later |
| Rule violation | Text in frame, outside safe area, banned element |

## 5. Trace the root cause

| Source | Sign | Fix at |
|---|---|---|
| Input frame | Error already visible in start frame | The frame, not the video |
| Prompt | Vague, conflicting, too many actions, missing detail | Rewrite prompt |
| Model limit | Whispering, unusual words, long action chains, fine hand work, late-clip drift | Change approach |

Before fixing, ask: what in my input allowed this? Is it actually intended (a planted stain, a deliberate prop)? Check the brief before removing anything.

## 6. Fix at the cheapest level

1. **Accept and note:** barely visible, harmless. Free.
2. **Trim:** good start, bad end. Free.
3. **Fix in post:** sound, text, captions, color, small paint-out. Free or low.
4. **Edit the frame:** "keep everything identical, change only X" with the original as reference. Low.
5. **Re-render with a better prompt:** frame fine, performance or audio wrong. Medium.
6. **Change the approach:** same failure twice; easier word, normal voice not whisper, simpler action, split the shot. Medium.
7. **New frame from scratch:** layout, staging or scale wrong. Highest.

Prompt fixes that work:

- State the missing thing explicitly.
- Cut actions to fit the duration.
- Lock what must not change: "camera locked", "keep exact face and outfit from first frame".
- Dialogue: "lips move only for the speaker", order speakers, quote the exact line, add delivery notes ("slow, every word distinct").
- Avoid phonetic respellings; rephrase to an easier word.
- Say what must not happen ("door stays open", "no one else enters", "no text").

Version safety: keep rejected versions (`_v1`, `_v2`); never overwrite an approved file without a copy.

## 7. Verify

1. Rerun the same checks on the new version.
2. View it in sequence with the shots before and after.
3. Confirm the error is gone and nothing new appeared.

## 8. Report to the user

Keep it short. Use this template per asset:

```
Asset:       <file>
References:  <used>
Identity:    pass / issue
Detail zoom: pass / issue
Audio:       heard "<text>" (matches / differs)
Logic:       pass / issue
Continuity:  pass / issue
Eyeline:     pass / issue
Scale:       pass / issue
Anatomy:     pass / issue
Performance: pass / issue
Error type:  <type>
Root cause:  <input / prompt / model limit>
Fix:         <level and action> (cost)
Verified:    yes / no
```

Ask for approval before any paid fix (re-render or new generation). Free fixes (trim, post) can be offered with the result.
