# Material Plan Guide

[English](Material-Plan-Guide) | [한국어](Material-Plan-Guide-KO) | [日本語](Material-Plan-Guide-JA)

This page explains scanned Material Plans and property actions.

<img width="1465" alt="Material plan list and property table overview" src="https://github.com/user-attachments/assets/d76d8429-e8a5-4588-9abc-d3934699a5cf" />

## How groups are split

A group is always split by **shader**, and optionally further by:

- Shader keywords (`Group by Keywords`)
- Render queue (`Group by RenderQueue`)
- Opaque/transparent (`Split Opaque/Transparent`)

## Reading group headers

- Checkbox: include/exclude group from build
- `Page`: number of atlas pages generated for this group
- `MultiMat N`: renderers using multiple materials from this group (some may be skipped)
- `Single`: one-material group (merge not needed)

## Group list actions

- `Expand/Collapse All`
- `Enable/Disable All`
- Reorder with drag handle `::`
- Drop on another group to merge plans

## Property table columns

- `Property`: shader property name
- `Type`: Texture / Color / Float / Range / Vector
- `Action`: operation to apply
- `Target`: texture slot used for bake/multiply result
- `Info`: texture/value difference indicators

## Bake mode summary

| Type | Modes | Meaning |
| --- | --- | --- |
| Texture (TexEnv) | Texture Atlas (checkbox) | Include texture in atlas |
| Color | Reset / Bake Color / Multiply Color | Reset or bake/multiply to texture |
| Float, Range | Reset / Bake Scalar | Bake scalar to grayscale texture |
| Vector | Reset | Reset to shader default |

## Diff policy

| Policy | Behavior |
| --- | --- |
| Stop if Unresolved | Skip plan if unresolved differences remain |
| Use First Material | Use first material values |
| Use Sample Material | Use the selected sample material values |

## Tips

1. Start with texture properties only.
2. Then apply color/float/range bake step by step.
3. If output is unexpected, check `diff:N`, `tex:N`, `ST:N` in `Info`.
