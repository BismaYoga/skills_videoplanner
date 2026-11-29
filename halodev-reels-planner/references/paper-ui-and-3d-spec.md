# Paper Style UI, 3D Hygiene & Retention Spec

## Paper Style Design Tokens
- **Paper Background:** `#FAF7F0` (secondary tile `#F0EBE0`)
- **Ink Border & Text:** `#1F1D1A` (secondary ink `#635D55`), `2.2px` stroke + subtle offset shadow (`+5px, +6px`, `rgba(31, 29, 26, 0.22)`)
- **Primary Accent (Success):** Muted Emerald `#2D6A4F` on `#E6F2EC`
- **Alert Accent (Warnings only):** Amber `#B45309` on `#FDF1DF`
- **Subtitles:** Warm cream Paper card (`#FAF7F0`) with `#1F1D1A` bold text — never dark heavy black boxes.
- **Font Safety on Linux Canvas:** Never render Unicode color emojis (they produce `□` tofu boxes). Use crisp supported glyphs (`✓`, `★`, `->`, `•`) and vector shapes only.

## 3D Canvas Depth-Bias Hygiene
When rendering 3D voxel geometry with painter's sorting (`@napi-rs/canvas`):
- **Facial features** (eyes, specular glint, blush, mouth, glasses): apply negative bias (`-0.35` to `-0.48`) so face details always render cleanly in front of the head cube.
- **Frame `0.0s` Eye Rule:** disable blink animation for `t < 0.8s` so the cover frame always shows wide-open expressive eyes.
- **Layered Floors:** separate depth bias strictly (`grass: 14.0`, `sidewalk: 10.0`, `interior floor: 6.0`, `rugs/mats: 4.0`) to prevent z-fighting/floor bleed.
- **Celebration Ending:** wide white-toothed beaming smile + both arms raised high waving while hopping.

## Synced Procedural SFX Palette (`44.1kHz`)
- **Opening Hook (`0.1s`):** Bright chime or thematic pop (e.g., soap bubble pop, cash chime)
- **Scene Transitions:** Soft filtered noise whoosh (`0.24s–0.30s`)
- **Action Beats:** Barcode/scanner dual-beep, WhatsApp vibrate (`145Hz` square burst) + dual-tone ping, QRIS cha-ching triad, doorbell ding-dong, wrench metallic clink
- **Outro (`DURATION - 1.8s`):** Warm major-chord resolution chime

## Data-Backed Retention Benchmarks
- **Cover & 3-Second Hold:** Bright close-up character (~45% frame height) + Paper Hook Card at `t = 0.0s` lifted 3–5s hold from ~28% to ~45%.
- **Mid-Video Retention:** Switching from 60s 3-feature lists to ~45s Mini-Stories with 1–2 customer-psychology twists doubled mid-video retention (~15% -> ~33%) and increased like rate ~7x.
- **Cadence:** Posting 2 Reels within ~1 hour splits initial non-follower test batches; keep ~24h between uploads.
