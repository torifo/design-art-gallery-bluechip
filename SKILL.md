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
- `index.html` — full page markup
- `style.css` — design tokens (CSS custom properties) + layout
- `script.js` — vanilla JS (if present)
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
| | |
|---|---|
| **Brand** | NORE |
| **Persona** | bluechip |
| **Live Site (planned)** | `design.art-gallery-bluechip.riumu.net` |

### Design Concept
- **Color**: Pure museum white `#FFFFFF` × ink black `#1A1A1A` × deep oxblood `#5C1A1B` (accent only)
- **Typography**: Bodoni Moda (display, Didone) × Inter (body)
- **Aesthetic**: Museum-grade white cube × single-work hero × scroll-driven zoom-out
- **UX**: Five-item nav, no cart, no price, no flashy motion. Enquire is a separate page — no modal.
- **Caption style**: Side-rotated 90° museum-label format.

### 概要
| | |
|---|---|
| **ブランド** | NORE |
| **ペルソナ** | bluechip |
| **公開URL（予定）** | `design.art-gallery-bluechip.riumu.net` |

### デザインコンセプト
- **カラー**: ピュア museum white × インクブラック × ディープ・オックスブラッド（アクセントのみ）
- **フォント**: Bodoni Moda（Didone系見出し）× Inter（本文）
- **世界観**: 美術館級ホワイトキューブ × 1作品ヒーロー × スクロールズームアウト
- **UX**: ナビ5項目、カート無し、価格非表示、派手な動きなし。Enquire は独立ページ（モーダルではない）
- **キャプション**: 縦組（90°回転）、美術館ラベルの Web 翻訳

## Tech / 技術
- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN (Bodoni Moda + Inter)
- No framework, no build step — GitHub Pages ready

## How to apply / 適用方法
1. Reuse `style.css` custom properties (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
