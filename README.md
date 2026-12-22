# Motion Graphics Video Skills

Agent skills installed from the **20 GitHub repos — Motion Design Studio** list ([source post](https://x.com/jamie_sleight/status/2135125649983451547)).

## Installed Agent Skills (32 total)

Registered for automatic discovery in Antigravity via [`.agents/skills.json`](.agents/skills.json).

### 1. Remotion Skills (`remotion-skills/`) — 14 skills
Source: `https://github.com/remotion-dev/skills`

- `remotion-best-practices` (encompasses all Remotion skills)
- `remotion-captions`
- `remotion-create`
- `remotion-docs`
- `remotion-elements`
- `remotion-interactivity`
- `remotion-license`
- `remotion-maps`
- `remotion-markup`
- `remotion-multimedia`
- `remotion-render`
- `remotion-saas`
- `remotion-studio`
- `remotion-upgrade`

### 2. Three.js Skills (`threejs-skills/`) — 18 skills
Source: `https://github.com/CloudAI-X/threejs-skills`

Targets **three.js r188**, React Three Fiber 9.8, drei 10.7, and gltf-transform 4.5.

- `threejs-animation`
- `threejs-asset-pipeline`
- `threejs-audio`
- `threejs-exporters`
- `threejs-fundamentals`
- `threejs-geometry`
- `threejs-interaction`
- `threejs-labels`
- `threejs-lighting`
- `threejs-loaders`
- `threejs-materials`
- `threejs-performance`
- `threejs-physics`
- `threejs-postprocessing`
- `threejs-react-three-fiber`
- `threejs-shaders`
- `threejs-textures`
- `threejs-webxr`

## Updating

These skill packs are vendored directly in this repository (upstream commits recorded below):

- `remotion-dev/skills` @ `2d814248b8204fd4ee081ec67a8d334f020a3b88`
- `CloudAI-X/threejs-skills` @ `208aaaf983468db1eb9d110ad3cb53afbd0039eb` (MIT License, see `threejs-skills/LICENSE`)

To refresh them from upstream:

```bash
rm -rf remotion-skills threejs-skills
git clone --depth=1 https://github.com/remotion-dev/skills.git remotion-skills
git clone --depth=1 https://github.com/CloudAI-X/threejs-skills.git threejs-skills
rm -rf remotion-skills/.git threejs-skills/.git
```

## Other Libraries Listed in the Post (not skills)

The remaining 18 items in the post are software libraries/tools rather than agent skill packs. Install them inside your video project as needed:

- **Composition + Storyboard:** `remotion-dev/remotion`, `excalidraw/excalidraw`, `tldraw/tldraw`
- **Typography + Assets:** `fontsource/fontsource`, `phosphor-icons`, `svg/svgo`, `lovell/sharp`
- **Animation + Motion:** `greensock/GSAP`, `motiondivision/motion`, `veltman/flubber`, `airbnb/lottie-web`
- **3D + Lighting:** `mrdoob/three.js`, `pmndrs/drei`, `pmndrs/react-three-fiber`
- **Audio + Export:** `katspaugh/wavesurfer.js`, `bbc/audiowaveform`, `FFmpeg/FFmpeg`, `Vanilagy/mediabunny`
