---
name: halodev-reels-planner
description: "Plan, preview, and render high-retention 3D voxel chibi Instagram Reels for business automation stories using the proven Mini-Story + Close-Up Cover + Paper Style UI workflow. Use when creating short-form 3D explainer Reels, writing viral business automation scripts, designing interactive Three.js voxel previews, or rendering chunked 9:16 Reels with Gemini TTS, instrumental BGM, and synced procedural SFX."
---

# Halodev Reels Planner (3D Voxel Mini-Story Pipeline)

Follow this ordered workflow to produce high-retention 9:16 vertical Reels (`540x960 @ 24fps`, `~40–48s`) from concept to verified MP4. See `references/paper-ui-and-3d-spec.md` for visual tokens, depth-bias rules, and SFX patterns.

## 1. Script & Story Design (Mini-Story Formula)

- Target **40–48 seconds** (~115–135 Indonesian words at energetic Reels pace) to maximize completion rate.
- **Universal Curiosity/Contradiction Hook (`0.0s–3.0s`):** Open with an intriguing everyday contradiction that makes *everyone* stop (e.g., *"Laundry kecil ini gak pernah kasih diskon, tapi selalu penuh!"*). **Never** use narrow audience-filtering questions (e.g., *"Terakhir kamu daftar gym..."*) that cause non-users to swipe away in 2 seconds.
- **Avoid B2B brochure patterns & technical jargon:** write in natural conversational Indonesian as if telling a friend; never open with *"Bayangin kamu adalah pemilik..."*, never structure as *"Pertama... Kedua... Ketiga..."* feature lists, and never label videos *"Episode 1 / 2 / 3"*.
- Build **1–2 relatable customer-psychology twists** that appeal to cold traffic (everyday consumers) while subtly showcasing smart, systemized business workflows.
- Define a **Frame `0.0s` Paper Hook Card** (2–5 words, e.g., `Tanpa Diskon • Antre Terus | Ramai ✓`) so muted scrollers stop immediately.
- Present the transcript and visual beat plan to the user for approval before generating audio or 3D assets.
- **Done when:** the user approves the Mini-Story script and hook.

## 2. Voiceover, Instrumental BGM & Synced SFX

- Generate Indonesian male voiceover with Gemini TTS (`gemini-2.5-flash-preview-tts`, voice `Fenrir`) over IPv4 (`curl -4`), reading API keys only from an external secret store outside the repository (rotate across backup keys on quota/error; never commit or echo keys).
- Trim leading/trailing silence, tune tempo (`atempo=1.10`–`1.12`) for crisp energy, normalize (`dynaudnorm`), **listen/audit the generated MP3** to confirm natural tone and pronunciation (regenerate if stiff or flat), and run `ffmpeg silencedetect` to capture exact sentence boundaries.
- Layer **full instrumental BGM** (`volume=0.20`, smooth fade-in/out; never use tracks with background vocals).
- Synthesize **synced procedural SFX** (`44.1kHz` WAV, `volume=0.85`) aligned to scene cuts and UI actions (whooshes, bubble pops, barcode/scanner beeps, WhatsApp vibrate + ping, QRIS cha-ching, chimes, outro chord), then mix with `alimiter=limit=0.95`.
- **Done when:** the mixed audio MP3 is probed for clean duration and stream integrity, and all UI/scene timestamps match `silencedetect` boundaries.

## 3. Interactive 3D Preview Gate

- Build modular Three.js voxel assets (`*-chars.js`, `*-world.js`, `*-3d.html`) using a **bright, colorful palette** (avoid dreary grey/dark roofs).
- Make voxel chibi characters expressive per mood (`happy`, `stressed`, `thinking` with `?`, `working`, `celebrate` with beaming white-toothed smile + arms raised) and **clean normal hands** (no awkward protruding thumbs).
- Include a **`Cover Close-Up`** camera preset (character filling ~40–50% frame height), mood toggles, removable roof (`Buka Atap`), and an embedded audio player for the VO.
- Verify JS syntax (`node --check`) and `HTTP 200` on the preview server, then show the interactive HTML preview to the user before video rendering (unless the user explicitly skips preview).
- **Done when:** the user approves the 3D world and characters.

## 4. Zero-Glitch 3D Reels Rendering & Keyframe Inspection

- **Frame `0.0s` Cover Rule:** start at full brightness (zero dark fade-in), with a close-up beaming chibi character (~45% frame height), an ultra-clean bright background (avoid dark pillars/beams cluttering the top frame), vibrant moving details, Paper Hook Card already visible at `t = 0.0s`, and warm cream Paper Style subtitles (`#FAF7F0` card + `#1F1D1A` ink text).
- **Strict Visual Pacing Rule:** apply rapid **2–5s visual scene, camera, or character cuts** throughout the first 25 seconds — **never** hold one static character/angle for >5 seconds.
- Enforce painter's-algorithm depth hygiene: negative depth bias (`-0.35` to `-0.48`) for eyes/blush/mouth/glasses and strict floor-layer bias separation (`14.0`, `10.0`, `6.0`, `5.0`) to eliminate face clipping and floor bleed.
- Use **minimalist Paper Style UI** (`references/paper-ui-and-3d-spec.md`) with clamped `roundRectPath` radii (`Math.min(r, w/2, h/2)`), supported symbols only (`✓`, `★`, `->`, `•` — never Unicode color emojis on Linux canvas), and zero distracting corner header labels.
- Render `--keyframes` first and visually inspect every keyframe image before full rendering.
- Render full `540x960 @ 24fps` (`libx264 -preset veryfast -crf 19`) in synchronous ~200–230 frame chunks (`--start`/`--end`/`--out`), then losslessly concat (`-c:v copy`) and mux AAC audio with `-movflags +faststart`.
- **Done when:** all chunks concat cleanly and the final MP4 is generated with zero visual glitches.

## 5. Final QA, Caption & Posting Cadence

- Probe final MP4 (`Duration`, H.264 video stream, AAC audio stream) and extract start/mid/end verification frames directly from the final MP4 to visually inspect them.
- Deliver the verified MP4 alongside a ready-to-copy Reels caption (relatable hook, concise bullet takeaways, 1-word comment prompt, soft follow CTA, focused hashtags).
- Recommend spacing posts **~24 hours apart** during **evening prime time (`18:30–21:30 WIB` / `19:30–22:30 WITA`)**; never post during late-night hours or while a previous Reel is actively surging so Instagram gives each Reel an unthrottled initial test batch.
- **Done when:** final MP4 streams, visual QA frames, and caption are verified and delivered.
