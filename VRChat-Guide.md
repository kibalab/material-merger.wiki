# VRChat Guide

[English](VRChat-Guide) | [한국어](VRChat-Guide-KO) | [日本語](VRChat-Guide-JA)

This page explains how to use Material Merger for VRChat avatar projects.

## NDMF Usage

### Enable profile-based automation

Enable NDMF options in `MaterialMergeProfile` Inspector:

- `Enable merge in NDMF build`
- `Use temporary output folder` (recommended)

## NDMF Options

| Option | Description | Recommended |
| --- | --- | --- |
| Enable merge in NDMF build | Runs material merge in NDMF Optimizing phase | ON |
| Use temporary output folder | Writes generated assets to NDMF temporary folder | ON |

## Execution Conditions

NDMF auto-merge runs only when all conditions are met:

1. Build target root has `MaterialMergeProfile`
2. Profile `ndmfEnabled` is enabled
3. NDMF package is installed so integration plugin is active

If any condition is not met, auto-merge is skipped.

## Tips

1. Validate with clone-apply first, then lock your pipeline.
2. Keep separate profiles per avatar for easier maintenance.
3. If results differ from expected, check [Troubleshooting](Troubleshooting).
