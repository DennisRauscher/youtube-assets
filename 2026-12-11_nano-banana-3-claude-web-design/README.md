# Nano Banana 3 + Claude Code — `/3d-website` Skill & Live Demo (`APEX-01`)

Everything shown in the YouTube video **"Nano Banana 3 + Claude Code Just Broke AI Web Design (Here’s How)"** — ready to clone, drop into Claude Code, and test locally.

## What's Inside This Folder

```text
2026-12-11_nano-banana-3-claude-web-design/
├── .claude/skills/3d-website/SKILL.md   # Drop-in Claude Code /3d-website skill
└── demo-site/
    ├── index.html                        # Complete 60 FPS 3D parallax landing page (APEX-01)
    ├── aero-bg-plate.webp                # Real Nano Banana 3 inpainted Dolomites plate (WebP)
    └── aero-fg-sneaker.webp              # Real Nano Banana 3 native transparent hypercar layer (WebP)
```

## Quick Start (2 Minutes)

1. **Preview the live 3D parallax demo:**  
   Open `demo-site/index.html` in your browser and scroll down to see the live `APEX-01` HTML typography tuck behind the hypercar and stone wall.
2. **Install the `/3d-website` skill in your Claude Code project:**  
   Copy `.claude/skills/3d-website/SKILL.md` into your own project's `.claude/skills/3d-website/SKILL.md`.
3. **Add your Google AI Studio API key:**  
   Get a key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and save it in `.env`:
   ```env
   GEMINI_API_KEY=your_key_here
   ```
4. **Run `/3d-website` in Claude Code** and describe the cohesive scene you want to turn into a 3D parallax website!
