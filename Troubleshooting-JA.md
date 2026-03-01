# Troubleshooting

[English](Troubleshooting) | [한국어](Troubleshooting-KO) | [日本語](Troubleshooting-JA)

## よくある問題

| 症状 | 原因 | 対処 |
| --- | --- | --- |
| `Build & Apply` が無効 | Root 未設定/スキャン結果なし | Root 設定後に `Scan` |
| `No scan results` | スキャンデータなし | `Scan` 実行 |
| `No enabled Material Plans` | 全グループ無効 | グループ有効化 |
| 出力フォルダエラー | Assets 外フォルダ指定 | `Assets/...` 配下を選択 |
| `Sample material is required...` | サンプル未設定 | サンプル設定またはポリシー変更 |
| NDMF 自動マージ未実行 | プロファイル/NDMF設定不備 | Profile追加と設定確認 |

## ログ確認

- 下部 `Log Console` でログ確認
- 出力フォルダの `MultiAtlasLog_*.asset` を確認

<img width="892" height="742" alt="Log Console view" src="https://github.com/user-attachments/assets/1956a485-3c1c-4125-8121-f730f3da02fd" />
