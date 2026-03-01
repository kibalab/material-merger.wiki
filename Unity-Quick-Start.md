# Unity Quick Start

[English](Unity-Quick-Start) | [한국어](Unity-Quick-Start-KO) | [日本語](Unity-Quick-Start-JA)

This page explains the basic workflow for Unity users.

## 1. Open the tool

- Menu: `K13A > Material Merger`

<img width="221" alt="Unity menu path K13A then Material Merger" src="https://github.com/user-attachments/assets/40c1c1f3-8303-413d-8259-6b1159113dc4" />

## 2. Assign Root

- Set the target GameObject in the `Root` field.
- Usually use the top-level character/prefab root.

<img width="300" alt="Root field assigned to target avatar or object" src="https://github.com/user-attachments/assets/01920dbb-6cba-4327-85aa-896eb7ccda52" />

## 3. Run Scan

- Click `Scan` to analyze renderers/materials under Root.
- Material Plan groups will be created from the scan.

<img width="350" alt="Scan result with populated group list" src="https://github.com/user-attachments/assets/72f875cb-4c7e-4082-b6aa-f1703b5dd5b4" />

## 4. Check Global Settings

Configure these first in `Global Settings`.

- Grouping Rules: `Group by Keywords`, `Group by RenderQueue`, `Split Opaque/Transparent`
- Application Method: `Clone Root on Apply`, `Deactivate Original Root`, `Keep Prefab on Clone`
- Atlas: `Atlas Size`, `Grid`, `Padding`
- Policy: `Unresolved Diff Policy`, optionally `Sample Material`

<img width="685" alt="Global Settings section for grouping, apply method, atlas, and policy" src="https://github.com/user-attachments/assets/77582eb0-92da-4c0b-8818-7a56357d3385" />

## 5. Adjust per-group plan

For each group:

- Enable/disable group
- Set output material name
- Select texture properties for atlasing
- Set bake mode/target texture for scalar and color properties

See [Material Plan Guide](Material-Plan-Guide) for details.

<img width="1468" alt="Expanded group property table with action and target edits" src="https://github.com/user-attachments/assets/55df8a92-e494-4095-b59d-24d4e4b241e3" />

## 6. Build & Apply

1. Click `Build & Apply`
2. Review run/skip groups in confirm window
3. Click `Execute`

After completion, the dialog shows the log asset path.

<img width="885" alt="Build confirmation and completion dialog with log path" src="https://github.com/user-attachments/assets/b59bdc0a-b4f5-4649-9a2f-62eb4905bb2d" />

## Output (default)

Default output folder is `Assets/_Generated/MultiAtlas`.

```text
Assets/_Generated/MultiAtlas/
  MultiAtlasLog_YYYYMMDD_HHMMSS.asset
  <PlanFolder>/
    <Property>.png
    <MergedMaterial>.mat
  _Meshes/
    <RemappedMesh>.asset
```

<img width="182" alt="Generated MultiAtlas output folder in Unity Project view" src="https://github.com/user-attachments/assets/69b93374-5529-4d5d-b2e0-56c317a0ae29" />

## Recommended start settings

- Start with `Clone Root on Apply` enabled.
- Decide direct apply only after validating quality and compatibility.
