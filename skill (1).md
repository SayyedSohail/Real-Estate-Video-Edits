---
name: real-estate-reel-pro
description: Create and revise broadcast-grade vertical (9:16, 1080x1920) real estate marketing reels from scripts, project brochures, renders, voiceovers, and reference videos. Enforces zero-overlap sky-extended framing, unified single-font typography with proper metric-based line spacing, dedicated per-amenity slides with bespoke vector icons and synced SFX, official brochure asset restoration, and verified H.264/AAC -16 LUFS exports.
---

# Real Estate Reel Pro

A production-ready workflow for turning project brochures, architectural renders, and voiceovers into polished, high-retention `1080 × 1920` (9:16) vertical real estate marketing reels ready for Instagram Reels, YouTube Shorts, and WhatsApp Status.

## Core Principles

1. **Zero Building & Subject Overlap**
   - Frame architectural renders in the middle vertical band with a seamless sky extension above and street/midnight gradient below so headlines always sit inside clean negative space.
   - Never place text over facades, windows, balconies, project signage, or people's faces.
2. **Unified Single-Font Typography & True Metric Spacing**
   - Keep every horizontal text line in **one unified font family and size** (do not mix two different font families inside a single line).
   - Highlight 1–2 power words purely through color contrast (e.g., Champagne Gold `#FFD676` against Ivory `#FFFCF5`).
   - Compute vertical gaps using true font metrics (`ascent + descent`) plus generous breathing margins (minimum `14–22 px` between lines, `24–28 px` below pills/icons) instead of guessed pixel offsets.
   - Use soft multi-pass drop shadows over subtle feathered top/bottom scrims rather than heavy center boxes.
3. **One Visual Slide Per Spoken Amenity**
   - Cut to a dedicated visual slide on each spoken amenity (e.g., *24/7 Security*, *CCTV Surveillance*, *Generator Backup*, *8-Passenger Lift*, *Modern Amenities*) paired with a matching vector icon medallion and a subtle synced pop-chime/whoosh cue.
   - Keep every generated or selected amenity visual **true to the project's actual scale** (e.g., standalone 5-storey tower gate & watchman, covered stilt parking, tot-lot—never mismatched high-rise townships).
4. **Brochure-First Accuracy & Clean Asset Restoration**
   - Cross-check all project names, tower counts, flat sizes, Vaastu claims, approvals (HMDA / RERA ID), promoter logos, and booking phone numbers directly against the official PDF brochure.
   - Exclude conflicting or unrelated renders.
   - Clean brochure background patterns cleanly to a flat brand tone on the closing end card, and remove overlapping corner badges from official night renders before animating.
   - Keep optional disclosure badges (`"Illustrative visual"`) clean and removable upon client approval.
5. **Broadcast-Grade Audio & Masters**
   - Keep the voiceover crystal clear and forward.
   - Duck instrumental background music cleanly under speech and align transition SFX strictly to spoken phrase cuts.
   - Normalize final output near **`-16 LUFS`** integrated loudness with headroom (peak `<= -1.5 dBFS`).
   - Preserve a **clean text-free picture master** and **isolated instrumental stem** so a music-only export can be delivered instantly without re-rendering scenes.

## Production Workflow

### Step 1: Asset Audit & Storyboard Approval
1. Inspect the voiceover duration and transcribe exact sentence/pause timestamps.
2. Audit all uploaded renders and the official PDF brochure:
   - Extract exact project name, spelling, location, unit specs, approvals (HMDA/RERA), promoter name/logo, and booking numbers.
   - Flag and exclude any render that conflicts with the project's actual floor count or architecture.
3. Present a visual **9:16 storyboard** (frames, scene timings, exact on-screen copy, and amenity cuts) for approval before rendering the video.

### Step 2: Visual Preparation
1. Generate missing `9:16` vertical visuals for lifestyle hooks and individual amenities—matched strictly to the project's scale, text-free, with open negative space in the upper or lower third.
2. For each actual architectural render, apply a **sky-extended vertical canvas** (`sky_pad_ratio ~ 0.26–0.29`, feathered seam `75–95 px`) so headlines sit cleanly in the sky zone.
3. Prepare official brochure closing card assets (logo, promoter mark, approval badges, and restored night render).

### Step 3: Audio Engineering
1. Clean and level the voiceover (`24–48 kHz`).
2. Trim/loop a tasteful instrumental score (e.g., 92–100 BPM felt piano, warm strings, subtle percussion) and duck it under speech (`-14 dB` to `-18 dB` below voice).
3. Layer subtle, synced transition SFX: soft low-end whooshes on major scene shifts and delicate ascending chimes on individual amenity cuts.
4. Export `master_mix.wav` (`48 kHz`, stereo) normalized near `-16.0 LUFS`.

### Step 4: Frame Rendering & Typography
- Resolution: **`1080 × 1920`** (`9:16`), Frame rate: **`24 fps`** (or `30 fps` if matching live-action footage).
- Motion: Smooth continuous Ken Burns zoom (`1.00 → 1.08`) and gentle pan; keep all text rock-steady with subtle L-to-R blur-to-sharp reveals (`0.45–0.65 s`).
- Icons: Render bespoke icons at `4×` supersampling and downsample with Lanczos filtering for razor-sharp edges.
- Export simultaneously:
  1. Clean text-free master (`clean_master.mp4`)
  2. Final branded reel (`project_reel_final.mp4`, H.264 `yuv420p`, CRF 18, AAC `192 kbps`, `48 kHz` stereo, `+faststart`).

### Step 5: Mandatory Quality Verification
Before delivering the MP4:
1. Run full decode test:
   ```bash
   ffmpeg -v error -i project_reel_final.mp4 -f null -
   ```
2. Confirm stream metadata and A/V sync (`delta < 1 frame`):
   ```bash
   ffprobe -v error -show_streams -of json project_reel_final.mp4
   ```
3. Check integrated loudness (`ebur128`, target `~ -16 LUFS`).
4. Extract a QA contact sheet covering **every scene, every amenity cut, and the closing card**; visually inspect for zero building/subject overlap, proper line spacing, clean cutouts/edges, and exact brochure spelling/numbers.

## Optional Music-Only Export
Once the branded reel is approved, generate a clean music-only cut in seconds using the preserved instrumental stem:
```bash
ffmpeg -y -i project_reel_final.mp4 -i isolated_instrumental.wav \
  -map 0:v:0 -map 1:a:0 -c:v copy -c:a aac -b:a 192k -ar 48000 -ac 2 \
  -shortest -movflags +faststart project_reel_music_only.mp4
```

## Deliverable Checklist
- [ ] Approved 9:16 visual storyboard PDF
- [ ] Final branded reel (`1080 × 1920`, H.264 `yuv420p`, stereo AAC, `-16 LUFS`, `+faststart`)
- [ ] Clean text-free master + isolated instrumental stem preserved
- [ ] Zero building/face overlap, unified single-font lines, true metric spacing
- [ ] Every amenity slide visually matched to project scale with bespoke vector icon
- [ ] Verified official brochure details (spelling, specs, approvals, contact numbers)
- [ ] Zero decode errors and `< 1 frame` A/V delta
