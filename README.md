# Claude Skills for AI Video Production

Two reusable Claude skills for making AI animated series, films, ads and shorts, from idea to final output, with quality control at every step. They are tool-agnostic and work with any image model, video model and voice source.

| Skill | What it does |
|---|---|
| [`ai-video-production`](skills/ai-video-production/SKILL.md) | The full pipeline: idea and brief, script and shot list, look development, production plan, shot-by-shot generation loop, post, assembly and delivery. |
| [`ai-generation-review`](skills/ai-generation-review/SKILL.md) | The review method: check every image or clip against references, classify the error, trace the root cause and fix it at the lowest cost. |

`ai-video-production` calls `ai-generation-review` for every review step, so install both.

## How it works

1. **Plan:** write a one-page brief, turn it into a shot list with exact dialogue, build character sheets and location plates, and set a credit budget.
2. **Make each shot:** generate the start frame, review it, get approval, render the video, watch the render, review the clip, and fix it at the cheapest level.
3. **Finish:** add sound effects, text and keyed screens in post, assemble the parts, and prepare the delivery package (master, vertical cut, thumbnail, title, description).

The core ideas:

- Approval before every paid generation.
- Characters strictly match their sheets; logic and continuity are checked on every shot.
- Measurable checks (contact sheets, side-by-side, speech-to-text) plus human judgment (logic, eyeline, scale, performance).
- Fix with the cheapest option first: accept, trim, fix in post, edit the frame, re-render, change the approach, and only then regenerate from scratch.
- Never overwrite an approved file; keep rejected versions.

## Install

### Claude (claude.ai or desktop app)

1. Download this repository as a ZIP (green **Code** button, then **Download ZIP**).
2. Zip each skill folder on its own (`skills/ai-video-production`, `skills/ai-generation-review`).
3. In Claude, open **Settings**, then **Capabilities** (or **Skills**), and upload each zip.

### Claude Code

Copy the skill folders into your skills directory:

```bash
git clone https://github.com/jazzb6995-hue/ai-video-production-skills.git
cp -r ai-video-production-skills/skills/* ~/.claude/skills/
```

### Any other AI assistant

Each `SKILL.md` is plain Markdown. Paste it into the assistant's instructions or project knowledge.

## Requirements for the local checks

```bash
# ffmpeg from your package manager (apt, brew, choco), then:
pip install faster-whisper opencv-python numpy
```

## License

MIT. Use, change and share freely.
