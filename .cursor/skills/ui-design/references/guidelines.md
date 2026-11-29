# Guidelines

数値が衝突したときの一次情報。記事や記憶より公式を優先する。

## 参照順

1. プロダクト既存のデザインシステム
2. 対象 OS の公式
   - Apple [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
   - Google [Material Design 3](https://m3.material.io/)
3. 日本語 UI の公共側
   - [デジタル庁デザインシステム](https://design.digital.go.jp/)
4. このリポジトリの `DESIGN.md`（学習用の出発値）

## このリポジトリの出発値との対応

| 項目 | 出発値 | 公式での位置づけ |
|---|---|---|
| 余白 | 8 グリッド | 一般的な密度。Material も 4/8 ベース |
| 画面左右 | 16 | iOS でよく使う起点。大きい機種は 20 も |
| 本文 | 16 | 可読性の実務下限に近い。HIG は状況により 11pt 下限もあるが、本文には使わない |
| 行間 | 1.5+ | デジタル庁は本文 1.5 以上を推奨 |
| タップ | 44 | HIG は 44pt。Material は 48dp を推奨することが多い |
| コントラスト | 4.5:1 | WCAG AA 本文 |

OS やブランドの更新で推奨値は動く。迷ったらこのファイルのリンク先を開き、`DESIGN.md` をプロジェクト側で上書きする。

## 上書きルール

プロジェクト固有の値がある場合:

1. プロジェクトの `DESIGN.md` を正とする
2. 出発値と違う箇所に「なぜ」を 1 行書く
3. トークン名は維持し、数値だけ変える（`space-3` を 16 以外にするなら理由必須）
