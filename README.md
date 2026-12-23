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

- **Color**: Pure museum white `#FFFFFF` × ink black `#1A1A1A` × deep oxblood `#5C1A1B` (accent only)
- **Typography**: Bodoni Moda (display, Didone) × Inter (body)
- **Aesthetic**: Museum-grade white cube × single-work hero × scroll-driven zoom-out
- **UX**: Five-item nav, no cart, no price, no flashy motion. Enquire is a separate page — no modal.
- **Caption style**: Side-rotated 90° museum-label format.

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

- **カラー**: ピュア museum white × インクブラック × ディープ・オックスブラッド（アクセントのみ）
- **フォント**: Bodoni Moda（Didone系見出し）× Inter（本文）
- **世界観**: 美術館級ホワイトキューブ × 1作品ヒーロー × スクロールズームアウト
- **UX**: ナビ5項目、カート無し、価格非表示、派手な動きなし。Enquire は独立ページ（モーダルではない）
- **キャプション**: 縦組（90°回転）、美術館ラベルの Web 翻訳

## 技術

- 純粋な HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN（Bodoni Moda + Inter）
- ビルド不要で GitHub Pages 対応

## 仕様書

詳細は [spec.md](./spec.md) を参照。

## シリーズ

このリポジトリはアートギャラリー・ペルソナシリーズ4作のうちの1つ。
ナビゲーターページ: [デザインショールーム](https://design-showroom.riumu.net/)
