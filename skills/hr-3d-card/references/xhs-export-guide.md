# Xiaohongshu Interactive Export Guide

Xiaohongshu notes do not run arbitrary HTML/WebGL embeds directly. Deliver interactive "drag to inspect different angles/faces" experiences using these two native formats:

## Format A: Scrubbable Progress-Bar Video (3:4, `1080x1440`)

1. Render a 3D thick-slab card (Front `HR · 3D` face + Brushed metallic side rim + Back `Original Cheki` collector face).
2. Encode with **All-Intra (`-g 1`)** H.264 so every single frame is a keyframe — scrubbing the bottom progress bar on mobile responds with zero stutter:
   ```bash
   ffmpeg -y -framerate 30 -i frames/f_%04d.png -vf "scale=1080:1440:flags=lanczos" \
     -c:v libx264 -g 1 -pix_fmt yuv420p -crf 17 -preset fast output_scrubbable.mp4
   ```
3. **Recommended motion curves**:
   - **Front + Back 360°**: `0%–55%` linear sweep `-26° → +26°` on HR front; `55%–100%` smooth ease flip `26° → 200°` showing metallic side thickness and original Cheki back.
   - **Pure Front 1:1**: `0%–100%` linear sweep `-26° → +26°` so thumb position maps 1:1 to tilting the card.
4. Overlay a subtle bottom progress-bar hint (`⇄ 按住底部进度条左右拖动 · 转卡看正反双面`) synced with frame progress.

## Format B: 5-Slide Swipe Carousel (`1080x1440` PNGs)

Export 5 static perspective renders for native left-right image swiping:
1. `01`: `-24°` (Left tilt — cool/ice-blue holographic sheen)
2. `02`: `-10°` (Slight left — 3D relief depth)
3. `03`: `0°` (Front hero view)
4. `04`: `+24°` (Right tilt — warm/gold starlight sparkle)
5. `05`: `+172°` (Flipped back — restored original Polaroid/Cheki)
