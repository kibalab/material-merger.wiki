# Installation

[English](Installation) | [한국어](Installation-KO) | [日本語](Installation-JA)

## 必要環境

- Unity `2022.3` 以上
- パッケージ: `com.kibalab.materialmerger`
- VRChat ワークフローの場合: VRChat SDK + NDMF（任意）

## インストール方法

### 1) 既にプロジェクトに含まれている場合

`Packages/com.kibalab.materialmerger` が存在すれば導入済みです。

### 2) Unity Package Manager で追加

`Window > Package Manager > + > Add package from disk...` から `package.json` を選択します。

例:

```text
F:\Unity\material-merger\Packages\com.kibalab.materialmerger\package.json
```

### 3) VCC 経由で追加（VRChat ユーザー）

- レポジトリ: [https://vpm.kiba.red/vcc](https://vpm.kiba.red/vcc)
- パッケージ一覧から Material Merger を追加

## インストール確認

1. Unity メニューに `K13A > Material Merger` があるか
2. ウィンドウで `Scan` / `Build & Apply` が表示されるか
3. Root を設定できるか
