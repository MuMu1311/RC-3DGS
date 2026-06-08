# lichtfeld-3dgs-trainer

A Codex Skill for LichtFeld Studio 3DGS training from COLMAP or RealityScan-exported data.

## What it does

- Parses Chinese batch prompts and 自动下料机-style task lists.
- Validates COLMAP/images inputs before expensive training.
- Records the boundary between RealityScan, ComfyUI, and LichtFeld workflows.
- Applies practical high-parameter defaults such as `30000` iterations, `10M -> 8M` cap fallback, and `4096` max width.
- Requires real PLY and manifest evidence before reporting success.

## When to use

Use this skill when the task mentions LichtFeld, 3DGS training, COLMAP-to-PLY, RealityScan COLMAP exports, ComfyUI 3DGS handoff, 自动下料机, sequential batch training, or high-parameter Gaussian Splatting training.

## Installation

Copy:

```text
.agents/skills/lichtfeld-3dgs-trainer
```

to your Codex skills directory, or use this repository as a repo-scoped skill.

## Safety

This repository does not include private data, raw media, model files, scan data, tokens, or secrets.

## Structure

```text
.agents/
  skills/
    lichtfeld-3dgs-trainer/
      SKILL.md
      agents/
      references/
      scripts/
```

## License

MIT
