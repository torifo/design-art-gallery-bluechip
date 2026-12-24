---
name: design-art-gallery-bluechip
description: "art gallery landing-page design study — 'bluechip' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'bluechip'-style art gallery site aesthetic. Only what cannot be sold by description. art galleryの「bluechip」テーマLPのデザイン参照スキル。"
---

# design-art-gallery-bluechip

A landing-page **design study** for a fictional **bluechip**-theme art gallery (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「bluechip」テーマのart gallery LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'bluechip'-style art gallery site — match its palette, typography and layout discipline.
- **JP:** 「bluechip」系のart galleryサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: markup, CSS (design tokens are the custom properties in `:root`) and vanilla JS
- `spec.md` — every decided value and why (see 「ボタンと配置の決まり（2026-12）」)
- `DESIGN_LEARNINGS.md` — what to carry into the next design
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
| | |
|---|---|
| **Brand** | NORE |
| **Persona** | bluechip |
| **Live Site** | `design.art-gallery-bluechip.riumu.net` |

### Design Concept
- **Color**: Pure museum white `#FFFFFF` × ink black `#1A1A1A` × deep oxblood `#5C1A1B` (accent only). Small type is `#5E5E5E` (6.5:1); the pale grey `#B8B8B8` is for hairlines and dots, never for type
- **Typography**: Bodoni Moda with its true italic (display, Didone, optical size held at 20 so the hairlines survive) × Inter (body 16px, labels 12–13px)
- **Aesthetic**: Museum-grade white cube × single-work hero × scroll-driven zoom-out
- **UX**: Four-item nav (on a phone, "Menu" opens a white wall with the names only), no cart, no price, no flashy motion. Enquire is a section of its own — no modal. Two buttons only, 14px in a 46px box, no radius
- **Caption style**: Side-rotated 90° museum-label format in 13px ink; two level lines above the work on a phone.
- **Motion**: The hanging line — stop at an artist and a hairline is drawn from the left, then the work appears on that line and stays still.
- **Photos**: Works are pictures that cannot be traced to a real artist, mostly abstract close-ups (paint, paper, stone, metal, thread, light). Every picture is checked by eye against the artist's medium, and no picture is used twice.

### 概要
| | |
|---|---|
| **ブランド** | NORE |
| **ペルソナ** | bluechip |
| **公開URL** | `design.art-gallery-bluechip.riumu.net` |

### デザインコンセプト
- **カラー**: ピュア museum white × インクブラック × ディープ・オックスブラッド（アクセントのみ）。小さな文字は `#5E5E5E`（6.5:1）、薄い灰 `#B8B8B8` は線と点だけで文字には使わない
- **フォント**: Bodoni Moda と本物の斜体（Didone系見出し。細い線が消えないよう opsz を 20 に固定）× Inter（本文 16px、札 12〜13px）
- **世界観**: 美術館級ホワイトキューブ × 1作品ヒーロー × スクロールズームアウト
- **UX**: ナビ4項目（スマホは「Menu」で白い壁に名前だけを出す）、カート無し、価格非表示、派手な動きなし。Enquire は独立した節（モーダルではない）。ボタンは2つだけで、14px・高さ46px・角丸なし
- **キャプション**: 縦組（90°回転）、美術館ラベルの Web 翻訳。墨色の 13px、スマホでは作品の上に 2 行
- **動き**: 掛け線。作家の名前で立ち止まると左から細い線が引かれ、作品がその行に現れて動かずに掛かる
- **写真**: 作品は、作り手が特定できない写真で見せる（多くは、絵の具・紙・石・金属・糸・光の抽象の近接）。作家の分野と合っているかを 1 枚ずつ目で確かめ、同じ写真を 2 度使わない

## Tech / 技術
- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN (Bodoni Moda + Inter)
- Native `popover` for the phone menu, `animation-timeline: view()` for the hero
- No framework, no build step — GitHub Pages ready

## How to apply / 適用方法
1. Reuse the custom properties in the `:root` of `index.html` (color / type / spacing tokens) as the design-system base.
2. Copy the `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

## Rules when reusing / 流用するときの決まり
- **Wrapping / 折り返し** — Wrap each phrase of a heading, title or date in `.ph` (`inline-block`) so it breaks between phrases, never inside an italic. / 見出し・題・日付は語のまとまりを `.ph` で包み、斜体の途中で折らない。
- **Color / 色** — Pale grey draws lines, `--fg-muted` sets type; on the black ground use the `--on-deep` set. Oxblood stays under 2% of the page. / 薄い灰は線だけ、文字は `--fg-muted`、黒地では `--on-deep` の組。オックスブラッドは面積の 2% まで。
- **Menu / メニュー** — One list, written once: a row in a wide bar, a full white wall under the bar on a phone (`popover`). Names only, no icons, no box. / リストは 1 つだけ書き、広い画面は横並び、スマホは帯の下全面の白い壁にする。名前だけを置き、箱や印を足さない。
- **Motion / 動き** — One idea: a hairline drawn from the left on whatever is touched. Works fade in and hold still; they never follow the pointer, slide or scale by themselves. / 動きは「触れた所に左から線を引く」の 1 つ。作品は静かに現れて止まり、カーソルを追わせない・滑らせない。
- **Alignment / 並び** — Bar, headings, lists and footer share one left edge (`--gutter`) and one section gap; empty wall is the layout, so do not fill it. / 帯・見出し・一覧・フッターの左端と節の間隔を 1 つにそろえる。余白は壁なので埋めない。
- **Never / やらないこと** — No type under 12px, no replaced cursor, no loader over one second, no text hidden until a script runs, no filled call-to-action, no real artwork or real gallery address under a fictional name. / 12px 未満の文字、カーソルの置き換え、1 秒を超えるローダー、スクリプトが動くまで隠れる文字、塗りの大きなボタンは使わない。実在の作品やギャラリーの住所を、架空の名前で載せない。

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
