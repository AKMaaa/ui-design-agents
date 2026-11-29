# ui-design-agents

UI を数値と根拠で作るための **AGENTS.md 専用リポジトリ**。Cursor の Skill として、画面の設計・レビュー・実装に同じ契約を読ませる。

出発点は、ゆめかさんの note「[【保存版】「なんとなく」を卒業するUIデザインのルール](https://note.com/yu_onsen3/n/nee57a99b8a3e)」で整理されていた実務ルール。文章のコピーではなく、エージェントが実行できるトークン・手順・チェックリストに書き直している。数値の一次情報は Apple HIG / Material 3 / デジタル庁デザインシステム。

## 入っているもの

| ファイル | 役割 |
|---|---|
| `AGENTS.md` | エージェント契約。このリポジトリで作業するとき常に効く |
| `DESIGN.md` | 余白・文字・色・タップのトークン |
| `.cursor/skills/ui-design/SKILL.md` | 依頼の分岐と必読順 |
| `references/workflow.md` | ピクセルの前にやる手順と AI の 1→10 の使い方 |
| `references/review.md` | 提出前チェックリスト |
| `references/tokens.md` | 実装用の値と CSS 変数テンプレ |
| `references/guidelines.md` | 公式ガイドへの照合 |

## このリポジトリで使う

Cursor でこのフォルダを開く。`AGENTS.md` がプロジェクト指示になり、Skill は UI の依頼で発火する。

例:

- 「設定画面の UI を作って」
- 「この画面の余白をレビューして」
- 「ボタンをトークン化して実装して」

## 別プロジェクトに入れる

必要なのは次の 2 系統。

1. 契約ファイルをプロジェクト直下へ（既存があればマージ）
   - `AGENTS.md`
   - `DESIGN.md`
2. Skill をコピー
   - `.cursor/skills/ui-design/` → 先方の `.cursor/skills/ui-design/`

個人の全プロジェクトで使いたい場合:

```bash
cp -R .cursor/skills/ui-design ~/.cursor/skills/ui-design
```

プロダクト固有の色やフォントがあるときは、先方の `DESIGN.md` でトークン値だけ上書きする。名前（`space-3`, `text-body`, `tap-min`）は維持する。

## エージェントへの任せ方

- 0→1 を丸投げしない。フローと主操作を先に渡す。
- できた 1 画面を入力に、「別レイアウト案」「ダミー文言」を 1→10 で広げる。
- 提出前は必ず `references/review.md` を通させる。

## 出典

- 学習用の整理: [ゆめか / note](https://note.com/yu_onsen3/n/nee57a99b8a3e)
- 数値の一次情報: [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/), [Material Design 3](https://m3.material.io/), [デジタル庁デザインシステム](https://design.digital.go.jp/)
