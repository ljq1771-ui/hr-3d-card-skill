# hr-3d-card-skill

Turn any portrait, idol Polaroid (Cheki), or illustration into a **Kayou-style HR · 3D Stereoscopic Lenticular Holographic Card** — complete with an interactive WebGL 2-flip viewer (`Original ⇄ HR 3D Relief`), print-ready grayscale depth maps, and Xiaohongshu scrubbable video/carousel exports.

## Features

- **Perspective Rectification & Dehazing**: Homography warp + soft-tone sleeve glare removal that preserves bright hair, skin, and paint strokes.
- **5-Layer Depth & Foil Mapping**: Separates background prism foil, mid-back silhouettes/props, subject portrait, foreground hands/items, and topmost embossed signatures/doodles.
- **HR · 3D Relief Prompting**: Preserves 100% of the subject's identity and hand-drawn doodles while upgrading the craft to multi-layer 3D relief + crushed-diamond holographic foil.
- **Interactive WebGL Lenticular Viewer**: 18-step parallax occlusion mapping, micro-lenticular vertical ridges, starlight glitter, and dynamic foil specular sweep.
- **Xiaohongshu Ready**: Includes specs for All-Intra (`-g 1`) scrubbable 3D videos and 5-slide swipe carousels.

## Installation

### Via Skills CLI (Antigravity / Claude Code / Codex / Cursor)

```bash
npx skills add <your-github-username>/hr-3d-card-skill
```

### Manual Project Installation

Copy `skills/hr-3d-card` into your workspace's `.agents/skills/` directory:

```text
your-project/
└── .agents/
    └── skills/
        └── hr-3d-card/
            ├── SKILL.md
            ├── references/
            └── templates/
```

## Usage

Upload an image in your AI coding agent and say:
- *"Turn this photo into an HR 3D lenticular card"*
- *"把这张拍立得做成可交互的裸眼 3D 光栅闪卡"*
- *"Generate a grayscale depth map for physical lenticular card printing"*

## Repository Structure

```text
hr-3d-card-skill/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── hr-3d-card/
        ├── SKILL.md
        ├── references/
        │   ├── depth-layering.md
        │   ├── hr-prompt-guide.md
        │   └── xhs-export-guide.md
        └── templates/
            └── card-viewer.html
```

## License

MIT
