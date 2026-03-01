# Material Plan Guide

[English](Material-Plan-Guide) | [한국어](Material-Plan-Guide-KO) | [日本語](Material-Plan-Guide-JA)

スキャン結果（Material Plan）とプロパティ設定の意味を説明します。

<img width="1465" alt="Material plan overview" src="https://github.com/user-attachments/assets/d76d8429-e8a5-4588-9abc-d3934699a5cf" />

## グループ分割基準

- シェーダー（必須）
- Shader Keywords
- RenderQueue
- Opaque/Transparent

## グループヘッダーの見方

- チェック: ビルド対象
- `Page`: 生成ページ数
- `MultiMat N`: 複数マテリアル使用の指標
- `Single`: 単一マテリアル（マージ不要）

## プロパティテーブル

- `Property`
- `Type`
- `Action`
- `Target`
- `Info`

## Bake Mode

| タイプ | モード | 説明 |
| --- | --- | --- |
| Texture | Texture Atlas | アトラスへ含める |
| Color | Reset / Bake / Multiply | 色をリセットまたはベイク |
| Float, Range | Reset / Bake Scalar | グレースケールへベイク |
| Vector | Reset | デフォルトへ戻す |

## Diff Policy

| ポリシー | 動作 |
| --- | --- |
| Stop if Unresolved | 未解決差分があるプランをスキップ |
| Use First Material | 先頭マテリアル値を使用 |
| Use Sample Material | サンプルマテリアル値を使用 |
