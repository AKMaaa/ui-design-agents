# Tokens

`DESIGN.md` の早見。実装とレビューで値を拾うときだけ読む。

## Spacing scale

```
4   8   16   24   32   40   48   64
```

| 関係 | Token | px |
|---|---|---|
| アイコン↔ラベル | `space-1` or `space-2` | 4 / 8 |
| 見出し↔本文 | `space-2` | 8 |
| 画面左右 / カード内 | `space-3` | 16 |
| 関連ブロック | `space-4` | 24 |
| 別セクション | `space-5` | 32 |

8 で割れない値を足したくなったら、近い 8 グリッドに寄せる。寄せられないなら既存システムの例外として理由を書く。

## Type scale（mobile first）

| Role | px | lh | 備考 |
|---|---|---|---|
| Caption | 12–14 | 1.4–1.5 | 11 以下は実機で潰れることが多い |
| Body | 16 | 1.5–1.7 | 既定。日本語は 1.6+ |
| Title | 24 | 1.3–1.4 | 本文とのジャンプを確保 |
| Display | 32 | 1.2–1.3 | 画面に 1 つまでが無難 |

PC に広げるときは本文を無理に上げず、行長と余白を先に広げる。

## Color roles

```
base 60%   main 30%   accent 10%
```

- Base: 背景
- Main: テキストとブランド面
- Accent: 主ボタンだけ

テキストは真っ黒全面禁止。非優先は muted。無効は disabled で、本文に使わない。

意味色はメンタルモデルに従う。決定は action（青〜ブランド）、成功は success、削除は danger。

## Tap

- 見た目アイコン 24
- ヒット 44 以上（快適なら 48）
- ヒット同士 8 以上

CSS 例:

```css
.icon-button {
  width: 44px;
  height: 44px;
  display: grid;
  place-items: center;
}
.icon-button svg {
  width: 24px;
  height: 24px;
}
```

## CSS 変数テンプレ

プロジェクトにトークンがまだ無いとき、この名前で作る。

```css
:root {
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 16px;
  --space-4: 24px;
  --space-5: 32px;
  --space-6: 40px;
  --space-7: 48px;
  --space-8: 64px;

  --text-caption: 12px;
  --text-body: 16px;
  --text-title: 24px;
  --text-display: 32px;
  --lh-body: 1.6;

  --color-bg: #f7f7f7;
  --color-surface: #ffffff;
  --color-text: #111111;
  --color-text-muted: #666666;
  --color-action: /* ブランドの主操作色 */;
  --color-danger: #c62828;

  --tap-min: 44px;
  --radius-sm: 8px;
  --radius-md: 16px;
}
```

角丸も 8 グリッド（8 / 16）に寄せる。中途半端な `13px` 半径を増やさない。
