---
name: real-estate-reel-workflow
description: End-to-end workflow for planning, scripting, generating, and assembling high-converting vertical 9:16 real estate Instagram Reels and performance ads from project brochures, floor plans, logos, and reference videos. Use when creating real estate promo reels, decoding reference ad styles (voiceover, captions, fonts, audio mix, persistent price/CTA overlays), generating SFX-only cinematic scenes (family entry, comfort/security/luxury beats, cloth-unveil reveal, Google Earth zoom-in, floor-by-floor construction, multi-angle lifestyle payoff), designing emerald-gold 2x2 amenity cards and twilight end-slates, extracting transparent PDF logos, or exporting sidechain-ducked broadcast audio masters and Google Flow Frames-to-Video prompts.
allowed-tools: image_gen video_generation text_to_speech music_gen execute_bash memory_view memory_save
---
# Real Estate Reel Workflow

Build high-converting vertical 9:16 (1080 x 1920) real estate Instagram Reels and Meta performance ads by combining brochure assets, reference-ad styling, approval-gated storyboards, SFX-only video clips, persistent brand/offer overlays, motion-graphics amenity grids, and a single ducked master audio mix.

## When to Use

- Producing a vertical 9:16 real estate launch, showcase, or lead-gen ad Reel from a project brochure PDF, renders, and logo.
- Decoding a reference real estate Reel to capture its voiceover cadence, caption typography, persistent lower-third offer bar, and audio mix.
- Generating modular short scenes: family home entry, feature-synced beats (comfort, security, luxury), cloth-unveil building reveal with transparent sky logo, Google Earth location zoom-in, floor-by-floor construction time-lapse, and multi-angle family lifestyle payoff cuts.
- Preparing locked Start/End Frame prompts for external generators (such as Google Flow) when an AI quota limit is reached.
- Mixing a Telugu/Tenglish or Indian English commercial voiceover with an instrumental score using FFmpeg sidechain ducking.

## Step-by-Step Workflow

### 1. Audit Assets and Decode the Reference Style

- Extract exact project specs from the brochure PDF (project name, tagline, location, unit mix, facing, square footage, floor count above stilt parking, pricing, amenities, official booking phone numbers, HMDA/RERA numbers, and developer logos).
- Inspect any attached reference Reel and record three layers:
  - **Voiceover style:** narrator persona, warm smiling delivery, brisk commercial pace (about 140 to 155 WPM), lift on numbers and brand reveals, rhythmic 3-part benefit cadence, and clear CTA.
  - **Caption and overlay typography:** editorial serif pairing (`Playfair Display` / `Cormorant Garamond` bold italic for heroes and regular for connectors) paired with crisp sans-serif for offer/CTA bars; box-free white with soft drop shadow or champagne/antique gold (`#D4A843`) accents; safe zones clear of Meta/Instagram UI.
  - **Audio architecture:** single continuous uplifting major-key corporate-acoustic instrumental (piano arpeggios, light acoustic pluck, soft shaker, warm string swell on finale) ducked beneath the voiceover with a 3 to 4 second end-slate swell.
- Persist newly decoded style patterns to memory so future campaigns reuse them automatically.

### 2. Produce the Audio Master (Voiceover + Music + Mix)

- Write the plain-text voiceover script with `<short pause>` tags at natural beats. Spell out acronyms and numbers for clean pronunciation (for example, `two B H K`, `C C T V`, `twenty-four by seven`).
- Set the appropriate BCP-47 `language_code` (for example, `te-IN` for Telugu/Tenglish scripts or `en-IN` for Indian English). Use natural Unicode script for regional words paired with English terms when needed.
- Listen back to verify pronunciation, brand name accuracy, and pacing before mixing.
- Generate an instrumental-only background bed matched slightly longer than the voiceover (intro buffer plus 3 to 4 second outro swell).
- Mix in FFmpeg with presence EQ, light compression, sidechain ducking so the music sits 18 to 22 dB beneath speech, a gentle intro delay (0.6s), outro fade, and loudness normalization to `-14 LUFS`, `-1.5 dBTP` true peak (zero clipping):

```bash
ffmpeg -y -i "$VO" -i "$BGM" -filter_complex "
[0:a]aformat=sample_rates=48000:channel_layouts=stereo,highpass=f=70,equalizer=f=3500:t=q:w=1.2:g=1.5,acompressor=threshold=-18dB:ratio=2.5:attack=10:release=120:makeup=2,adelay=600|600,apad=whole_dur=${TOTAL_DUR}[vo_main];
[vo_main]asplit=2[vo_out][vo_sc];
[1:a]aformat=sample_rates=48000:channel_layouts=stereo,atrim=0:${TOTAL_DUR},asetpts=PTS-STARTPTS,highpass=f=50,volume=-11dB,afade=t=in:st=0:d=0.4,afade=t=out:st=${FADE_START}:d=2.5[bgm_pre];
[bgm_pre][vo_sc]sidechaincompress=threshold=0.02:ratio=6:attack=35:release=450:makeup=1[bgm_ducked];
[vo_out][bgm_ducked]amix=inputs=2:duration=first:dropout_transition=0:normalize=0,loudnorm=I=-14:TP=-1.5:LRA=8[out]
" -map "[out]" -c:a libmp3lame -b:a 320k "$OUT"
```

- Deliver all three tracks: final mixed master MP3, clean voiceover WAV, and standalone instrumental track.

### 3. Prep Clean Transparent Assets from PDFs

- Render PDF logo and floor-plan pages at high DPI using `pdftoppm -png -r 220` (or `300` for logos).
- Remove white backgrounds cleanly via Euclidean distance alpha matting with smooth edge feathering and crop tightly with small padding.
- Place processed reference PNGs at the workspace root and reference them with `file://` URIs when calling image generation.

### 4. Generate Keyframes and Get Approval Before Video

Always generate 9:16 still previews first and wait for user approval before rendering expensive video clips:

- **Hero Reveal (Cloth Unveil):** Reframe the exact apartment render vertically with generous sky above. Keep the transparent logo 100% legible with zero background box, layered behind the roofline. Confirm cloth color, logo size, and unveil direction before animating.
- **Construction-to-Completion Storyboard:** Produce clean 9:16 frames:
  - Screen 1: Fresh foundation slab with rebar columns and glowing blueprint lines matching the actual floor plan.
  - Screen 2: Mid-construction floor-by-floor rise (RCC columns, slabs, brick walls, and translucent wireframe upper floors).
  - Screen 3 (optional): Elevated 3D floor-plan cutout highlighting unit layout, facing, and square footage.
  - Screen 4: Completed tower hero shot with open sky for brand logo and CTA.
- **Strict Floor-Count Check:** Before presenting any mid-construction frame, count every stacked window/balcony level above stilt parking against the real finished render. Remove extra brick, shuttering, or wireframe floors immediately so proportions match 100%.

### 5. Generate Modular 9:16 Video Clips (SFX-Only Default)

- **Audio Default Rule:** On all short generated clips, strictly specify **NO background music, NO instrumental score, NO melody, NO vocals**. Request only clean, realistic **supporting sound effects (SFX)** matching the on-screen action (silk cloth whoosh and flutter, subtle shimmer chime on logo reveal, blueprint ticks, muted structural locking thuds, gentle ambient breeze). Keep the music bed strictly for the final master mix.
- **Scene Modules:**
  - *Opening Emotional Hook (0 to 5s):* Continuous medium-wide interior dolly showing an Indian family entering their new home for the first time with natural light and authentic expressions.
  - *Feature-Synced Beat Montage (5 to 9s):* Fast, purposeful 1.5 to 3 second shots directly mapped to voiceover nouns (for example: smart digital lock for Security -> golden-hour balcony living-room glide for Comfort and Luxury Lifestyle).
  - *Cloth-Unveil Reveal (9 to 15s):* Start with the building 100% covered and sky empty -> sweep silk cloth cleanly off -> rise transparent logo upward from behind the roofline (trim to ~4s in the final timeline if the generator outputs a longer container).
  - *Google Earth Location Dive (optional):* Continuous 3D aerial zoom from globe -> state -> city -> suburb -> neighborhood -> seamless drone tilt landing on the exact apartment render.
  - *Floor-by-Floor Construction (15 to 23s):* Animate sequentially between approved locked frames with no abrupt cuts or extra invented floors.
  - *Multi-Angle Lifestyle Payoff (29 to 35s):* Cut between 3 to 4 tight/wide angles of the family genuinely enjoying their home (medium-wide board game -> joyful child reaction close-up -> hands/activity detail -> warm smiling family portrait) for real commercial film energy.

### 6. High-Converting Performance-Ad Edit Architecture

Layer these persistent editorial and conversion elements cleanly over the assembled 9:16 timeline (for Meta/Instagram lead-gen campaigns):

- **Top Header Strip (persistent, 0s to end-slate):** Left = transparent white/light project logo; Right = developer logo (for example, `BRC INFRA`). Keep compact and unobtrusive in the top safe margin.
- **Persistent Lower-Third Offer & Trust Ribbon (0s to end-slate):**
  - High-contrast warm ivory/cream curved-ribbon card anchored cleanly above the app bottom controls.
  - Left side: bright location pin + neighborhood/landmark + official approval badges (HMDA, RERA).
  - Right side: crisp micro-tag (`NO GST | OC RECEIVED` or equivalent verified status), `BEST OFFER PRICE`, oversized bold coral/red hero price (for example, `₹52 Lacs*` + `All Inclusive`).
  - Bottom full-width dark rounded CTA pill: `Call us on [WhatsApp icon] <number 1> | <number 2>`.
  - **Cleanliness rule:** During dense graphic screens (like the Amenities grid), temporarily fade or soften the offer ribbon if needed, and verify micro-tags never sit over bright/busy pixels with low contrast.
- **Branded Motion-Graphics Amenities Slate (23 to 29s):**
  - Deep emerald-green (or brand primary) vertical gradient background with clean serif heading (`Amenities`).
  - **2 x 2 rounded-corner outline cards** with thin gold line-art icons and crisp white labels popping in one by one synced directly to each spoken amenity (for example: 24/7 Security -> CCTV Surveillance -> Generator Backup -> 8-Passenger Elevator).
- **Twilight Brand End-Slate (last 4 to 5s):**
  - Split vertical layout: top half = dramatic twilight illuminated exterior render of the completed tower; bottom half = warm ivory/cream panel containing the full color project logo, tagline, unit/location line, rounded dark navy CTA pill (`BOOK YOUR SITE VISIT TODAY`), verified booking numbers, approval badges (HMDA, RERA, developer logo), website, and association mark (for example, CREDAI).

### 7. External Flow Fallback (Preventing Morphing)

When switching to Google Flow (or another external generator) due to quota limits:

- Never use **Ingredients** mode with 3+ images if the ending frame must match an exact render; Ingredients treats images loosely and frequently alters the final building.
- Switch to **Frames to Video (Start and End Frames)** and split the transition into locked pairs:
  - Clip A: Screen 1 (Foundation) -> Screen 2 (Rising Floors).
  - Clip B: Screen 2 (Rising Floors) -> Screen 4 (Completed Tower).
- Add explicit lock phrasing: keep camera angle, road, crosswalk, trees, and building position unchanged, and end 100% identical to the end frame.

### 8. Final QA Consistency Checklist

- **Phone number & data match:** Confirm every booking number, RERA ID, price, and tagline on the persistent lower-third bar matches the final end-slate **digit-for-digit**.
- **Contrast & margin check:** Ensure micro-tags (like `NO GST | OC RECEIVED`) and thin gold outlines remain cleanly legible over every underlying video frame without bleeding across ribbon edges.
- **Timing & energy:** Check zero dead air, tight word-synced visual cuts, smooth multi-angle lifestyle pacing, and clean 4 to 5 second twilight end-slate hold with instrumental swell and fade-out.
- **Export format:** 1080 x 1920 vertical H.264 MP4 (`yuv420p`), stereo AAC audio, fast start enabled, zero clipping (`-14 LUFS`, `-1.5 dBTP`).

## Gotchas

- **Mismatched phone numbers across overlays:** Persistent ad ribbons and brochure-derived end-slates often pull numbers from different sources; always audit both side-by-side before export.
- **Wrong floor count in mid-construction AI images:** Image generators often add an extra shuttering level plus extra wireframe levels. Always count brick + shuttering + wireframe floors against the real building before requesting approval.
- **Unwanted background music baked into short clips:** Explicitly repeat `Strictly NO background music, NO instrumental score, NO melody, NO vocals` inside the prompt whenever generating short action clips so they mix cleanly with your master score.
- **White box behind logos:** Never paste a raw PDF screenshot directly; extract an alpha-matted transparent PNG first and explicitly forbid boxes, borders, and white cards.
- **Truncated or altered final frames in multi-image video generation:** Use Start/End Frames-to-Video pairs rather than multi-image Ingredients mode whenever architectural accuracy matters.