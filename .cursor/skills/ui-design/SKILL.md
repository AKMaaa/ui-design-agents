---
name: ui-design-fundamentals
description: >-
  Applies numbered UI fundamentals (8px spacing grid, mobile type scale,
  60:30:10 color, 44px tap targets, safe area, tokens/components) when
  designing, reviewing, or implementing screens. Use whenever the user
  mentions UI, UX, 画面, Figma, レイアウト, 余白, 配色, ボタン, タップ,
  デザインレビュー, DESIGN.md, AGENTS.md, or wants a screen made consistent.
---

# UI Design Fundamentals

数値で揃える UI の作り方。センスの話に逃げる前に、トークンとチェックリストで止める。

## いつこの Skill を使うか

- 新しい画面・コンポーネント・デザインシステムを作る
- 既存 UI のレビュー、ポートフォリオ、実装の見た目調整
- 「なんか汚い」「余白が変」「ボタンが押しにくい」の修正

## 必読順

1. リポジトリ直下の [AGENTS.md](../../../AGENTS.md) と [DESIGN.md](../../../DESIGN.md)
2. 作業の種類に応じて、下の reference を **1 ファイルだけ** 追加で読む

| 依頼 | 読むファイル |
|---|---|
| 新規画面 / 0→1 | [references/workflow.md](references/workflow.md) |
| 数値の確認 | [references/tokens.md](references/tokens.md) |
| レビュー / 提出前 | [references/review.md](references/review.md) |
| 公式値との照合 | [references/guidelines.md](references/guidelines.md) |

## 作業分岐

**新規** → フローを書いてからトークンで組む。キャンバスに図形を置き始めない。  
**レビュー** → チェックリストで欠陥を列挙し、直す順番は「余白 → 文字 → 色 → タップ → コンポーネント」。  
**実装** → `DESIGN.md` のトークンを CSS 変数 / コンポーネント props に写す。マジックナンバーを増やさない。  
**AI 拡張** → ユーザーが作った 1 画面を入力に、別レイアウト案・ダミー文言・アイコン案だけ出す。ゼロから丸投げして終わらせない。

## ハードルール（毎回）

- 余白・サイズは 8 グリッド。微小のみ 4。
- スマホ本文 16 / 行間 1.5–1.7。キャプション 12 未満禁止。
- 画面左右 16。セーフエリアの外に操作を置かない。
- タップ 44×44 以上。隣接タップは 8 以上離す。
- 色は 60:30:10。アクセントは主 CTA。赤は破壊的操作だけ。
- 主操作は画面に 1 つ。ボタンは Primary/Secondary と Default/Pressed/Disabled をセットで出す。

## 出力の型

設計・実装の提案では、値の横にトークン名を付ける。

```
padding: 16px  /* space-3, 画面左右マージン */
font-size: 16px  /* text-body */
min-height: 44px  /* tap-min */
```

レビューでは次の形で返す。

- 致命: タップ不足、本文が読めない、セーフエリア欠け
- 構造: 余白の仲間外れ、ジャンプ率不足、CTA が複数
- 磨き: トークン化、バリアント不足、アイコンの線幅

ユーザーが根拠を求めたら、`DESIGN.md` の該当行と公式ガイド名を添える。記事の言い回しをコピーしない。
