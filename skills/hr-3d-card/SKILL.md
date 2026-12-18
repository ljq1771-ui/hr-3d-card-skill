---
name: hr-3d-card
description: >-
  Transform portraits, decorated Polaroids (Cheki), or illustrations into
  Kayou-style HR 3D stereoscopic relief holographic cards and interactive
  WebGL lenticular 2-flip viewers. Use when asked to turn a photo into a 3D
  trading card, build a naked-eye 3D lenticular/holographic card widget,
  generate grayscale depth maps for physical lenticular printing, or export
  Xiaohongshu scrubbable 3D card videos and swipe carousels.
---

# HR · 3D Stereoscopic Lenticular Card Skill

Turn any flat portrait or decorated Polaroid/Cheki into a multi-layered **HR · 3D** collector card with 18-step WebGL parallax occlusion mapping, micro-lenticular 2-flip switching (`Original ⇄ HR 3D Relief`), starlight prism foil, and print-ready depth maps.

## Prerequisites & Inputs

- Source image (photo, portrait, or decorated Polaroid/Cheki).
- Optional target aesthetic: **Obsidian Silver-Gold** (default for dark/gothic), **Sakura Rose-Gold** (pastel/cute), or **Ultraman Cyber-Holo** (sci-fi).

## Workflow

### Step 1: Perspective Rectification & Dehazing

1. Overlay a coordinate grid on the source image to locate the 4 card corners accurately.
2. Apply homography perspective rectification to an upright `680x1080` canvas (`拍立得_高清矫正原图.png`).
3. Remove plastic sleeve haze and green/white glare spots via soft-tone levels stretch and gentle unsharp masking without clipping bright hair, skin, or white paint highlights.
4. **Done when**: The rectified image is upright, borders are straight, and all fine doodles/facial details are crisp and unclipped.

### Step 2: 5-Layer Depth & Foil Map Construction

Read [`references/depth-layering.md`](references/depth-layering.md) for the exact 5-tier depth elevation scale (`0.08` recessed background → `0.98` topmost embossed doodles/signatures) and multi-pass smoothing rules.

1. Segment the rectified image into 5 depth tiers and a foil-specularity mask (`R = depth`, `G = foil`).
2. Apply 3-pass separable smoothing so 3D parallax has zero jagged edge tearing, while re-injecting crisp elevation on topmost signatures/doodles.
3. Export both:
   - Print-ready pure grayscale depth map (`3D光栅定制_纯灰度景深图.png`, `420x666`).
   - Compact WebGL packed map (`web_map.jpg`, `160x254`).
4. **Done when**: Visually inspecting the depth preview confirms smooth transitions and clear separation between background, subject, foreground props, and topmost doodles.

### Step 3: HR · 3D Relief Card Generation & Alignment

Read [`references/hr-prompt-guide.md`](references/hr-prompt-guide.md) for the preservation rules and theme-specific prompt templates.

1. Invoke `image-generator` (or image-editing model) with the rectified image to sculpt the **HR · 3D** physical relief card while preserving 100% of the person, pose, outfit, and hand-drawn doodles.
2. Overlay a coordinate grid on the generated HR card and homography-warp two outputs:
   - Full framed print PNG (`HR立体闪卡_正面平铺版.png`, `900x1400`) + rounded die-cut RGBA PNG.
   - 1:1 pixel-aligned WebGL texture (`web_hr.jpg`, `420x666` or `560x888`) matching the rectified original photo coordinates so 2-flip lenticular switching has zero jump.
3. **Done when**: Flipping between the original photo and aligned HR texture keeps facial features and doodles locked in place.

### Step 4: Interactive WebGL Viewer & Deliverables

1. Populate [`templates/card-viewer.html`](templates/card-viewer.html) with the base64-encoded (or relative `./assets/`) textures (`ORIG`, `HR`, `MAP`) and theme palette.
2. For inline chat preview, embed via `<agent-embed>` keeping total widget height `<= 430px` with a single compact control bar (`光栅双变`, `HR 立体闪卡`, `原切镭射`, `3D景深` slider, `自动晃动`).
3. Save a standalone offline HTML file in the workspace output folder for double-click browser use.
4. **Optional exports**: If the user requests Xiaohongshu interactive formats or online hosting, read [`references/xhs-export-guide.md`](references/xhs-export-guide.md) for All-Intra (`-g 1`) scrubbable MP4 encoding and 5-slide swipe carousel specs.
5. **Done when**: All output files are verified and linked cleanly in the final response.
