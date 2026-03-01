<img width="1920" alt="MaterialMerger" src="https://github.com/user-attachments/assets/8059d0b4-048e-4d23-97d3-e9c07c079d74" />

# Welcome to Material Merger Wiki

[English](Welcome) | [한국어](Welcome-KO) | [日本語](Welcome-JA)

Material Merger is a Unity Editor tool that merges multiple materials/textures into an atlas-based workflow.

- Useful for material organization and reduction in general Unity projects.
- Designed to support VRChat avatar pipelines, including NDMF build integration.

## Who Is This For?

### Unity Users (Primary)

- Scan material groups
- Edit merge plans per group
- Build atlases and apply to the scene

Start with [Unity Quick Start](Unity-Quick-Start).

### VRChat Users

See [VRChat Guide](VRChat-Guide).

- `MaterialMergeProfile` based setup
- NDMF auto-merge options
- Build-time behavior

## Quick Links

1. [Installation](Installation)
2. [Unity Quick Start](Unity-Quick-Start)
3. [Material Plan Guide](Material-Plan-Guide)
4. [VRChat Guide](VRChat-Guide)
5. [Troubleshooting](Troubleshooting)
6. [Screenshot Checklist](Screenshot-Checklist)

## Core Concepts

| Concept | Description |
| --- | --- |
| Root | Target GameObject root for scan/apply |
| Material Plan (Group) | Grouped materials by shader/keywords/render queue/transparency |
| Property Action | Per-shader-property atlas/bake/reset rule |
| Build & Apply | Generate atlas/material/mesh assets and apply to renderers |

## Open Tool

- Unity menu: `K13A > Material Merger`
- UI languages: Korean / English / Japanese

## Screenshots

### Main window overview
<img width="1174" alt="Material Merger main window with Root, Scan, Build and Apply, and plan list" src="https://github.com/user-attachments/assets/2df205ae-0e29-404a-8086-498f5fbdd4cf" />

### Scan result group list
<img width="1171" alt="Scan result showing multiple material groups with page and multi-material indicators" src="https://github.com/user-attachments/assets/ca9c667c-f48b-4e0e-a05c-25e60de529fb" />
