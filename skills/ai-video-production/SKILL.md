---
name: "ai-video-production"
description: "End-to-end process for making an AI animated series, film or video, from idea to final delivered output, using image and video generation tools with QC and approval gates."
---

# AI Video Production: Idea to Final Output

A general pipeline for any AI-made animated series, film, ad or short. An image tool makes each shot's start frame; a video tool animates it (with dialogue if the model supports it); local tools check, fix and assemble. Work one shot at a time with approval gates so credits are never wasted.

Stages:

1. Idea and brief
2. Script and shot list
3. Look development (characters, locations, style)
4. Production plan (runtime, budget, folders)
5. Shot loop (frame, approve, render, monitor, review)
6. Post (sound, text, keying, fixes)
7. Assembly
8. Delivery package

If an `ai-generation-review` skill is available, use it for every review step.

---

## 1. Idea and brief

Capture, in one page:

- Logline (one sentence) and tone (comedy, drama, kids, ad)
- Audience and platform (YouTube, vertical social, client delivery)
- Format: episode length, aspect ratio (16:9, 9:16, both), resolution
- Target runtime and what it excludes (intro, outro, credits)
- Hard rules: music allowed or not, text in post only, brand rules, content limits
- Tools and budget: image model, video model, voice source, credit balance

Ask the user only for what changes the result. If something is logical and unstated, decide and say what you decided.

## 2. Script and shot list

Turn the idea into a shot list. Each shot gets:

```
S.SS | duration | characters | location | camera (wide/medium/close) | action | dialogue (speaker, emotion, exact line) | post notes (sfx, text, cards)
```

Rules:

- One clear action per shot; split long action chains.
- Exact dialogue lines, spelled as they should sound; avoid hard-to-say words.
- Mark story plants (details that must stay visible for later payoffs).
- Mark post-only elements (titles, signs, phone screens, captions) so they are never asked of the generator.
- Sum durations against target runtime. If short, plan to extend reaction, silent and walk-in beats by about 2 s each, not to add filler scenes.

## 3. Look development

Build references before any shot:

- **Character sheets:** turnaround, face close-up, expressions, outfit details, accessories, colors. One sheet per character per outfit.
- **Location plates:** each set, empty, in the right time of day.
- **Style frame:** one finished-looking frame that defines lighting, render style and palette.
- **Props that matter:** key objects that recur.

Upload references to the image tool once and record their IDs in a reference log so every later frame uses the same sources.

## 4. Production plan

- **Folders:** `refs/`, `script/`, `epXX/partNN/`, `epXX/sfx/`, `epXX/combines/`.
- **Naming:** `S.SS_frame.png`, `S.SS_raw.mp4`, `S.SS_final.mp4` (trimmed or edited), `S.SS_sfx.mp4`, rejects as `_v1`, `_v2`. Never overwrite an approved file without a copy.
- **Budget:** cost per second of video, total seconds, expected re-render rate (plan about 15 to 20 percent extra). Check the balance before each scene and warn early when a top-up is needed.
- **Parts:** split long work into parts of a few minutes so a fix only rebuilds one part.

## 5. Shot loop (repeat for every shot)

1. **Read the shot** from the script, plus the previous shot's frame and render.
2. **Plan continuity:** who is in frame, where they stand, what they hold, which way they face, time of day, story plants.
3. **Generate the start frame** with the image tool: character sheets plus the previous frame or location plate as references. Prompt states characters by key features, placement, pose, expression, eyeline (screen left or right), lighting, and "no other characters, no text".
4. **Review the frame** (identity, continuity, eyeline, scale, anatomy, logic). Fix cheaply: a targeted edit ("keep everything identical, change only X") before a full regenerate. Check the script before removing anything; an odd detail may be a plant.
5. **Send the frame for approval** with a short note and the video plan (duration, action, line, credits).
6. **On approval, render the video**: upload the frame, prompt with characters, action in order, exact dialogue in quotes with delivery notes, "lips move only for the speaker", "keep exact face and outfit from first frame", "camera locked" (or the move), audio notes, "no background music, no text".
7. **Monitor the render** without being asked: schedule a check after the typical render time, recheck every few minutes until done.
8. **Review the clip**: contact sheet across the whole clip, speech-to-text vs script, speaker order, silence check, continuity, drift at the end.
9. **Fix at the cheapest level**: accept, trim, fix in post, edit frame, re-render with better prompt, change approach (easier word, normal voice not whisper, simpler action), or new frame. Ask before any paid fix.
10. **Report** the result in a few lines (what passed, what was fixed, credits left) and propose the next shot.

Prompt lessons that hold across models:

- Fewer actions per clip; the end of long clips drifts most.
- Say what must not happen ("door stays open", "no one else enters").
- Repeat key identity details in the video prompt (a stain, a logo, a held prop).
- Phonetic respellings get spelled out; rephrase instead.
- Whispers and unusual words fail often; use normal voice and simple words when possible.

## 6. Post

- **Sound effects:** mix over the clip's own audio with `adelay` and `amix` (normalize off) so dialogue keeps its level. Place hits just after the line they punctuate.
- **Text and cards:** titles, location captions, countdown cards, signs, subtitles added in edit, never generated.
- **Screens:** generated as flat green glow facing the character; key the content in post.
- **Trims:** cut before end-of-clip drift; log what was cut and make the time back elsewhere.
- **Paint-outs:** small stray objects only; faces and hands go back to the image tool.

## 7. Assembly

Combine only when asked, always from the latest approved versions (`_final` or `_sfx` if present, else `_raw`).

Normalize every clip before concat:

- video: `scale=W:H,setsar=1,fps=24,format=yuv420p`
- audio: `aresample=48000,aformat=channel_layouts=stereo` (add a silent track to clips with no audio)

Then use the ffmpeg concat filter, H.264, AAC, `-movflags +faststart`. After replacing any shot, rebuild its part and pull a still from that slot to confirm. Track runtime with `ffprobe` against the target after every scene.

## 8. Delivery package

- Final master at full resolution; vertical cut if planned (action was kept in the center third).
- Thumbnail: strongest emotional frame, faces large and clear, high contrast; text only if the platform and user want it; 4K source.
- Title, description, tags written for the platform and audience.
- Channel or show art if needed (banner with logo, clean backdrop).
- A short handoff note: what is done, what is pending in post, credits used and left.

## Standing rules

- Ask before each paid generation; send the frame and get approval before every video render.
- Characters strictly match their sheets; check logic and continuity every shot.
- No text, music or screen content generated unless the brief allows it.
- Reuse good clips, trim before re-rendering, regenerate only what is broken.
- Keep every rejected version.
- Keep the user informed: ping when a render is ready or approval is needed; keep replies short.
