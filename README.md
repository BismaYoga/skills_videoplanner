# skills_videoplanner

Reusable AgentSkill for planning, previewing, and rendering high-retention 3D voxel chibi Instagram Reels (`halodev-reels-planner`).

## Included Skill
- **`halodev-reels-planner/`**
  - `SKILL.md` — Complete end-to-end workflow: Mini-Story scripting (~40–48s), Gemini TTS (`Fenrir`) + instrumental BGM + synced procedural SFX, interactive Three.js 3D preview gate, zero-glitch chunked 9:16 rendering with Paper Style UI, and final QA + caption delivery.
  - `references/paper-ui-and-3d-spec.md` — Paper Style design tokens, Linux canvas font safety, 3D painter's-sort depth-bias rules, SFX palette, and data-backed retention benchmarks.

## Security Note
No API keys, tokens, or credentials are stored in this repository. Keep TTS/API credentials in an external file outside the repo (e.g., `chmod 600` config or environment variables).
