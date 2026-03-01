# VRChat Guide

[English](VRChat-Guide) | [한국어](VRChat-Guide-KO) | [日本語](VRChat-Guide-JA)

VRChat アバター向けの使用方法です。

## NDMF 使用

`MaterialMergeProfile` の Inspector で以下を有効にします。

- `Enable merge in NDMF build`
- `Use temporary output folder`（推奨）

## NDMF オプション

| オプション | 説明 | 推奨 |
| --- | --- | --- |
| Enable merge in NDMF build | NDMF Optimizing フェーズで自動マージ | ON |
| Use temporary output folder | NDMF 一時フォルダへ出力 | ON |

## 実行条件

1. ルートに `MaterialMergeProfile` がある
2. `ndmfEnabled` が有効
3. NDMF パッケージが導入済み

条件を満たさない場合は自動マージはスキップされます。
