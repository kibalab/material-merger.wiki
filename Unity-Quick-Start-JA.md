# Unity Quick Start

[English](Unity-Quick-Start) | [한국어](Unity-Quick-Start-KO) | [日本語](Unity-Quick-Start-JA)

Unity ユーザー向けの基本手順です。

## 1. ウィンドウを開く

- メニュー: `K13A > Material Merger`

<img width="221" alt="Unity menu K13A Material Merger" src="https://github.com/user-attachments/assets/40c1c1f3-8303-413d-8259-6b1159113dc4" />

## 2. Root を指定

- `Root` フィールドに対象 GameObject を指定します。

<img width="300" alt="Root field assigned" src="https://github.com/user-attachments/assets/01920dbb-6cba-4327-85aa-896eb7ccda52" />

## 3. Scan 実行

- `Scan` で配下のレンダラー/マテリアルを解析します。

<img width="350" alt="Scan result list" src="https://github.com/user-attachments/assets/72f875cb-4c7e-4082-b6aa-f1703b5dd5b4" />

## 4. Global Settings を確認

- Grouping Rules
- Application Method
- Atlas
- Policy

<img width="685" alt="Global settings panel" src="https://github.com/user-attachments/assets/77582eb0-92da-4c0b-8818-7a56357d3385" />

## 5. グループごとにプラン調整

- グループ有効/無効
- Output Material Name
- プロパティ Action/Target 設定

詳細は [Material-Plan-Guide-JA](Material-Plan-Guide-JA) を参照。

<img width="1468" alt="Group property table edit" src="https://github.com/user-attachments/assets/55df8a92-e494-4095-b59d-24d4e4b241e3" />

## 6. Build & Apply

1. `Build & Apply`
2. Confirm で内容確認
3. `Execute`

<img width="885" alt="Build confirmation and complete dialog" src="https://github.com/user-attachments/assets/b59bdc0a-b4f5-4649-9a2f-62eb4905bb2d" />

## 出力（デフォルト）

```text
Assets/_Generated/MultiAtlas/
  MultiAtlasLog_YYYYMMDD_HHMMSS.asset
  <PlanFolder>/
    <Property>.png
    <MergedMaterial>.mat
  _Meshes/
    <RemappedMesh>.asset
```

<img width="182" alt="Generated output folder" src="https://github.com/user-attachments/assets/69b93374-5529-4d5d-b2e0-56c317a0ae29" />
