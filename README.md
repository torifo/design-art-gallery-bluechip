[English](#english) | [日本語](#japanese)

---

<a id="english"></a>

# NORE — design-art-gallery-bluechip

> **"Only what cannot be sold by description."**

A design study exploring a fictional blue-chip art gallery — Gagosian / Pace / Hauser & Wirth tier — targeting **collectors aged 40–60 with $5M+ investable assets** who attend Art Basel and Frieze, hold TEFAF memberships, and never see a price tag in person.

NORE is a fictional gallery created for this design study. It is not a real gallery, dealer, artist, or work.

## Overview

| | |
|---|---|
| **Brand** | NORE |
| **Persona** | bluechip |
| **Live Site** | [design.art-gallery-bluechip.riumu.net](https://design.art-gallery-bluechip.riumu.net/) |

## Design Concept

- **Color**: Pure museum white `#FFFFFF` × ink black `#1A1A1A` × deep oxblood `#5C1A1B` (accent only). Small type is `#5E5E5E` (6.5:1); the pale grey `#B8B8B8` is for hairlines and dots, never for type
- **Typography**: Bodoni Moda with its true italic (display, Didone, optical size held at 20 so the hairlines survive) × Inter (body 16px, labels 12–13px)
- **Aesthetic**: Museum-grade white cube × single-work hero × scroll-driven zoom-out
- **UX**: Four-item nav (on a phone, "Menu" opens a white wall with the names only), no cart, no price, no flashy motion. Enquire is a section of its own — no modal. Two buttons only, 14px in a 46px box, no radius
- **Caption style**: Side-rotated 90° museum-label format in 13px ink; two level lines above the work on a phone.
- **Motion**: The hanging line — stop at an artist and a hairline is drawn from the left, then the work appears on that line and stays still.
- **Photos**: Works are pictures that cannot be traced to a real artist, mostly abstract close-ups (paint, paper, stone, metal, thread, light). Every picture is checked by eye against the artist's medium, and no picture is used twice.

## Tech Stack

- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN (Bodoni Moda + Inter)
- No framework, no build step — GitHub Pages ready

## Spec

See [spec.md](./spec.md) for the full design specification.

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-art-gallery-bluechip
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-art-gallery-bluechip
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-art-gallery-bluechip`). / エージェント再起動後、`description` に基づき自動マッチします。

## Part of

This repository is one of four design studies under the **art-gallery persona series**:

| Persona | Brand | Aesthetic |
|---------|-------|-----------|
| **bluechip** | NORE | Museum-grade white cube |
| emerging | HALF | DIY zine, anti-luxury |
| digital | HEX | Terminal, Web3 native |
| institutional | MASS | Scholarly, multilingual |

Navigator: [design showroom](https://design-showroom.riumu.net/)

---

<a id="japanese"></a>

# NORE — design-art-gallery-bluechip（日本語）

> **「説明では売れないものだけを」**

ブルーチップ・アートギャラリー（Gagosian / Pace / Hauser & Wirth 級）のデザイン研究。**40–60代、投資可能資産 $5M+ のコレクター層** — Art Basel / Frieze 巡回、TEFAF会員、価格を聞く前に決める層 — に特化した架空ギャラリーのサイトです。

NORE は本デザイン研究のために作成した架空ギャラリーです。実在のギャラリー・ディーラー・作家・作品ではありません。

## 概要

| | |
|---|---|
| **ブランド** | NORE |
| **ペルソナ** | bluechip |
| **公開URL** | [design.art-gallery-bluechip.riumu.net](https://design.art-gallery-bluechip.riumu.net/) |

## デザインコンセプト

- **カラー**: ピュア museum white × インクブラック × ディープ・オックスブラッド（アクセントのみ）。小さな文字は `#5E5E5E`（6.5:1）、薄い灰 `#B8B8B8` は線と点だけで文字には使わない
- **フォント**: Bodoni Moda と本物の斜体（Didone系見出し。細い線が消えないよう opsz を 20 に固定）× Inter（本文 16px、札 12〜13px）
- **世界観**: 美術館級ホワイトキューブ × 1作品ヒーロー × スクロールズームアウト
- **UX**: ナビ4項目（スマホは「Menu」で白い壁に名前だけを出す）、カート無し、価格非表示、派手な動きなし。Enquire は独立した節（モーダルではない）。ボタンは2つだけで、14px・高さ46px・角丸なし
- **キャプション**: 縦組（90°回転）、美術館ラベルの Web 翻訳。墨色の 13px、スマホでは作品の上に 2 行
- **動き**: 掛け線。作家の名前で立ち止まると左から細い線が引かれ、作品がその行に現れて動かずに掛かる
- **写真**: 作品は、作り手が特定できない写真で見せる（多くは、絵の具・紙・石・金属・糸・光の抽象の近接）。作家の分野と合っているかを 1 枚ずつ目で確かめ、同じ写真を 2 度使わない

## 技術

- 純粋な HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN（Bodoni Moda + Inter）
- ビルド不要で GitHub Pages 対応

## 仕様書

詳細は [spec.md](./spec.md) を参照。

## シリーズ

このリポジトリはアートギャラリー・ペルソナシリーズ4作のうちの1つ。
ナビゲーターページ: [デザインショールーム](https://design-showroom.riumu.net/)

## ライセンス

© 2026 torifo. All rights reserved.

無断での利用・改変・再配布はできません。

同梱の `SKILL.md` を手元のエージェントに読ませて、デザインの参考にすることはできます。

写真は Unsplash のもので、[Unsplash License](https://unsplash.com/license) に従います。
