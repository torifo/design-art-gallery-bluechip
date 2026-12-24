# NORE — design-art-gallery-bluechip Spec

**Status:** Approved
**Author:** torifo
**Created:** 2026-05-22
**Updated:** 2026-12-24

---

## 1. Overview

### Problem Statement
ブルーチップ・ギャラリー（Gagosian / Pace / Hauser & Wirth 級）のWebサイトは「美術館的な静謐さ」を要件としつつ、コレクターを次のアクション（展覧会訪問・カタログ請求・プライベートビューイング予約）へ導く必要がある。多くのサイトは前者に振り切るあまり「閲覧体験は美しいが何も起こさせない」状態に陥っているか、後者を優先して「商業的すぎて作品の格が落ちる」状態に陥っている。

### Goal
"NORE"（北極星のような響きを持つ造語）という架空のブルーチップ・ギャラリーのランディングページを実装し、**美術館級の静謐さ × 1作品=1スクロールの没入** × **抑制されたコレクター動線** が両立可能であることを検証する。

### Non-Goals
- EC機能・カート・即時購入
- ユーザー認証・マイページ
- リアルタイム入札（オークション機能）
- 多言語切替（英語のみ）

### Background
- NORE は本デザイン研究のために作成した架空ブランドであり、実在のギャラリー・アーティスト・作品ではない
- 作家の名前は実在の有名な人と重ねない。住所は実在しない番地、電話は 555-01xx、メールは `.example` にする
- `design-art-gallery-bluechip` リポジトリ予定
- art-gallery シリーズ4部作の第1作（市場ハイエンド軸）
- 姉妹シリーズ: apparel (LUEUR/ARCH/FRAY/FORM), furniture (HVILE/VELA/BURL/BLOC)

---

## 2. Persona

| 属性 | 詳細 |
|------|------|
| 年齢 | 40–60代 |
| 職業 | エグゼクティブ・実業家・相続層・美術ファンドマネージャー |
| 資産 | 投資可能資産 $5M+、年間アート購入予算 $100K–$2M |
| 行動 | Art Basel / Frieze / FIAC を年4–6回巡回、TEFAF会員、Sotheby's/Christie's プレビュー常連 |
| 共鳴する価値 | プロヴェナンス（来歴）、学芸員のキュレーション、寡黙な権威、museum-quality |
| 嫌うもの | ポップアップ、過剰な動き、カート、価格の前面表示、「今すぐ」「在庫残り◯点」的訴求 |
| 情報源 | Art Newspaper, Artforum, Frieze, ARTnews 印刷版 |

---

## 3. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | コレクター | 開いた瞬間にギャラリーの格と取扱作家の重みを感じたい | 「ここは本物だ」と確信し、フェアで足を運ぶ判断材料にしたい |
| US-02 | 同上 | 現在の展覧会の中心作品を、美術館鑑賞のような余白の中で見たい | 自宅・自室に置いた時の存在感を想像できる |
| US-03 | 同上 | アーティストの来歴と所蔵歴を読みたい | 投資判断、コレクション全体との整合性を検討できる |
| US-04 | ギャラリー学芸員（情報共有相手） | 展覧会プレスリリースを参照させたい | 短時間で情報を共有できる |
| US-05 | プライベートクライアント | 公開されていない作品の問い合わせ動線を見つけたい | 直接コンタクトを取れる |

---

## 4. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-01 | ページロードアニメーション（純白背景、ブランド名のみ、垂直線スライドイン）。合わせて 1 秒、動きを減らす設定では出さない | P0 |
| FR-02 | 極限まで余白を取った1作品ヒーロー（縦横どちらかが90vh以上） | P0 |
| FR-03 | 作品メタ情報サイドキャプション（作家名・タイトル・年・素材・寸法、左下固定） | P0 |
| FR-04 | スクロール駆動の作品ズームアウト（最初は止まっていて、歩き出すと枠の 78% → 60% へ遠ざかる。対応しない環境では 78% のまま） | P0 |
| FR-05 | Current Exhibition セクション（1展覧会=1スクリーン、フルブリード写真+チャプターナンバリング） | P0 |
| FR-06 | Artists 一覧（縦組リスト、アルファベット順、名前で立ち止まると作品がその行に掛かる。スマホでは生年と分野を名前の下に出す） | P0 |
| FR-07 | Press / Catalogue リンクストリップ（PDFアイコン+発行年） | P1 |
| FR-08 | Locations セクション（NY / London / Paris / Hong Kong、住所と現在開廊時間） | P1 |
| FR-09 | Enquire の動線（モーダルでなく、黒地の独立した節へ移る） | P0 |
| FR-10 | フッター（ニュースレター登録、SNS控えめ、Copyright） | P1 |
| FR-11 | スクロール時のナビ背景半透明化（pure white → rgba blur） | P0 |
| FR-12 | モバイル対応（360px基準、760px から広い組み。メニューは白い壁に切替） | P0 |
| FR-13 | カーソルは標準のまま（置き換えない） | P2 |

---

## 5. Design System

### Color Palette
```css
--bg:        #FFFFFF;   /* 純白（museum white） */
--bg-sub:    #F7F6F4;   /* かすかに温かい白 */
--bg-deep:   #0A0A0A;   /* 黒に近いチャコール（ダークセクション） */
--fg:        #1A1A1A;   /* 印刷インク的な黒 */
--fg-muted:  #5E5E5E;   /* 小さな文字（白地で 6.5:1） */
--fg-light:  #B8B8B8;   /* 区切り線と点だけ。文字には使わない */
--border:    #E8E8E6;   /* 極薄ホワイトキューブ罫線 */
--accent:    #5C1A1B;   /* ディープ・オックスブラッド（リンクホバー・強調） */
--on-deep:        #EDEAE5;   /* 黒地の文字 */
--on-deep-muted:  #B8B1A8;   /* 黒地の本文・見出しの札 */
--on-deep-accent: #B0585A;   /* 黒地に引く線用の、明るくしたオックスブラッド */
```

### Typography
```css
--font-display: 'Bodoni Moda', 'Didot', Georgia, serif;  /* Display, brand, hero */
--font-sans:    'Inter', 'Söhne', -apple-system, sans-serif;  /* Body, captions, nav */
```
- Google Fonts CDN: Bodoni Moda (wght 400, 500 と italic 400, opsz 6..96), Inter (wght 400, 500)
- 斜体は本物の Bodoni Moda Italic を読み込む（正体を傾けた偽の斜体にしない）
- 見出しは `font-variation-settings:"opsz" 20` に固定（任せると大きい字ほど線が細くなり、1 倍の画面で消える）
- Display サイズ: clamp(4rem, 11vw, 13rem), letter-spacing -0.02em
- Body サイズ: 16px / line-height 1.55
- キャプション: 札 12px / 壁のラベル・ナビ 13px / letter-spacing 0.06〜0.2em / uppercase

### Spacing
```css
--section: 5rem;     /* 節の上下。760px から 11rem */
--gutter:  1.25rem;  /* 頭の帯・節・フッターで共通の左右。760px から clamp(2.875rem, 6vw, 5rem) */
--bar:     60px;     /* 頭の帯の高さ。760px から 68px */
```

### Motion
```css
--ease:     cubic-bezier(0.22, 1, 0.36, 1);
--ease-slow: cubic-bezier(0.16, 1, 0.3, 1);
/* loader: 線 .5s → 名前 .4s → 白が引く .35s（合わせて 1 秒） */
/* hero artwork: scroll-driven scale(.78→.6), exit 0% から */
/* reveal: opacity .7s + 16px → 0（作品は動かさず opacity だけ） */
/* rule: リンクと作家の行に、左から線を引く .35〜.38s */
/* bar: bg fade .35s on scroll */
```

### Imagery
- 作品の写真は、作り手が特定できない抽象の近接を使う（絵の具・紙・石・金属・糸・布・光。映像の作家だけは、場面の 1 こま）。実在の絵・彫刻・壁画・展示を、架空の作家名で載せない
- ヒーロー作品画像: 5000px幅以上、高解像度、必ず中央のみ配置。スマホは縦長に切り抜いた版を読み込む
- Exhibition view: 同じ作家の作品を 1 枚、画面の幅いっぱいに見せる
- 題・素材・寸法は、写っているものに合わせる（横長の絵なら「140 × 210 cm」のように縦 × 横）
- 同じ写真は、art-gallery シリーズの 4 サイトを通して 1 回だけ使う
- 作家ポートレート: モノクロのみ、引きの構図
- カラー画像と白黒画像を意図的に混在させない（各セクション統一。作品そのものが白黒のものは別）

---

## 6. Architecture

```
index.html
├── .loader              # 純白×ブランド名×垂直線
├── header.top           # h1 "NORE"、nav（Exhibitions / Artists / Locations / Enquire。760px 未満は popover の白い壁）
├── .hero                # 1作品全画面、左下キャプション固定
│   ├── .artwork-frame   # 中央に絵画、四辺に museum 余白
│   └── .caption-side    # 縦組キャプション (作家|タイトル|年|素材|寸法)
├── .section#current     # Current Exhibition
│   ├── .chapter-num     # "01" 大型ナンバー
│   ├── .exhibition-img  # フルブリード installation view
│   └── .exhibition-meta # 展覧会名・期間・キュレーター名
├── .section#artists     # 縦組アーティストリスト
│   └── .artist-row      # 名前 + 生年・分野 + (立ち止まったとき) 作品
├── .section#press       # プレス・カタログPDFストリップ
├── .section#locations   # NY/London/Paris/Hong Kong グリッド
└── footer               # ニュースレター + SNS + © + Imprint
```

---

## 7. Key Design Decisions

| Decision | Chosen | Rationale |
|----------|--------|-----------|
| テーマ | Light / pure white | ホワイトキューブの忠実なWeb化、museum white を背景に |
| ヒーロー | 1作品全画面 + サイドキャプション | カードグリッドは商業的すぎる。1作品=1スクロールでmuseum体験 |
| Display font | Bodoni Moda | Didone系の極端コントラスト。Artforum/Frieze誌的、ブルーチップの定型 |
| Body font | Inter | 中立で読みやすい。Söhneを使う案もあったが商用CDN不安 |
| アクセント | オックスブラッド #5C1A1B | 美術館の壁の絵画の額装赤、抑制された権威色 |
| キャプション位置 | 左下固定、縦組（90deg回転）。低い画面では 2 行に折れ、スマホでは作品の上に横組 | museum label のWeb翻訳。向きは縦でも、墨色・13px で必ず読めるようにする |
| カート・価格 | 表示しない | コレクター層は「価格を聞く前に決める」、表示すれば即離脱 |
| Enquire | モーダルでなく、頁の終わりの独立した節 | 「軽い問い合わせ」を許さない設計、本気の人だけが到達する |
| ナビ | 5項目以下。広い画面は横に並べ、スマホは「Menu」で白い壁に名前だけを出す | 情報構造の単純さがブランド格を反映 |
| モーション | scroll-driven scale と、左から引く細い線だけ。作品は揺らさない | flashy animation は museum 体験を破壊する |
| カーソル | default | 4px の点は見失う。置き換えずに削ぎ落とす |
| Texture | grain なし | pure であることが美徳 |

---

## ボタンと配置の決まり（2026-12）

| 項目 | 値 |
|------|-----|
| ボタン（小） | 14px・高さ 46px・太さ 400・角丸 0・大文字（Menu / Subscribe） |
| 連絡先のリンク（標準） | 16px・高さ 46px 以上・下線つき。スマホでは同じ幅の行を縦に並べる |
| 主な動線 | 塗りのボタンは置かない。Enquire のメールだけ下線を `--on-deep-accent` にする |
| ほかのリンク | 押せる高さ 44px 以上（見た目は変えず余白で広げる） |
| 頭の帯 | 760px 未満 60px・以上 68px。スマホは「NORE」と「Menu」の 1 行 |
| スマホのメニュー | `popover`。帯の下全面が白い壁になり .3s で現れ、名前が .04s ずつ遅れて出る |
| 節の間隔 | 上下 5rem（760px 未満）／ 11rem（760px 以上） |
| 左右の余白 | `--gutter` 1 つ。帯・見出し・一覧・フッターの左端を同じ線にそろえる |
| 文字の色 | 本文 `--fg`、小さな文字 `--fg-muted`（6.5:1）、`--fg-light` は線と点だけ |
| 組みの切り替え | 760px（横のメニュー・縦組のラベル）と 1000px（4 列・作品が掛かる） |
| 店らしい動き | 掛け線：作家の行に左から線が引かれ、名前が色づき、作品がその行に静かに現れる。手本は UI Moments「Stroke Checklist」の線（.38s・左から） |

---

## 8. Layout Reference

### Hero (Desktop)
```
┌───────────────────────────────────────────────────┐
│ NORE                    Exhibitions  Artists  ... │  ← nav
├───────────────────────────────────────────────────┤
│                                                   │
│                                                   │
│         ┌─────────────────────┐                  │
│         │                     │                  │
│         │                     │                  │
│   T     │     [ ARTWORK ]     │                  │  ← museum frame
│   I     │                     │                  │
│   T     │                     │                  │
│   L     └─────────────────────┘                  │
│   E                                               │
│   ↻                                                │
│   (90° caption, left side)                       │
│                                                   │
└───────────────────────────────────────────────────┘
```

### Current Exhibition (Desktop)
```
┌───────────────────────────────────────────────────┐
│                                                   │
│  01                                               │  ← chapter number
│  ──                                               │
│                                                   │
│         [ INSTALLATION VIEW (full-bleed) ]        │
│                                                   │
│  Exhibition Title — Artist Name                   │
│  May 12 — July 8, 2026    Curated by ...          │
│                                                   │
└───────────────────────────────────────────────────┘
```

---

## 9. Accessibility

| 項目 | 実装 |
|------|------|
| コントラスト比 | fg #1A1A1A on bg #FFFFFF = 17.1:1 (AAA) |
| キーボード操作 | 全リンクtab可、先頭に「Skip to content」、focus-visible で 2px の輪郭（白地はオックスブラッド、黒地は --on-deep） |
| 画像 alt | 作家名・題・素材は画面の文字で出し、alt には絵に見えているものを書く |
| 縦組キャプション | 向きだけを変えたふつうの文字。区切りは文字でなく線で引き、そのまま読み上げられる |
| prefers-reduced-motion | ローダーを出さず、scroll-driven scale を無効化（78% のまま）、文字は最初から見える |
| 言語 | `<html lang="en">` 固定 |

---

## 10. Tech & Deploy

- 単一 `index.html`、CSS Custom Properties、Vanilla JS
- ライブラリ不使用（Lenis/GSAP 不要、scroll-driven animation は CSS で）
- フォント: Google Fonts CDN（Bodoni Moda + Inter）
- 画像: Unsplash CDN（無料の写真だけ。中身を目で見て選ぶ）
- デプロイ: GitHub Pages, `design-art-gallery-bluechip` リポジトリ
- カスタムドメイン: `design.art-gallery-bluechip.riumu.net` 予定

---

## 11. Inspiration & References

- gagosian.com — 1作品ヒーロー、museum余白、Didone系見出し
- pacegallery.com — フッターまでの最小情報量、抑制動線
- hauserwirth.com — Editorial が強い、ギャラリー as publisher
- davidzwirner.com — 展覧会ページの深いストーリーテリング
- whitecube.com — minimal navigation、location リスト

NORE は上記から「**1作品ヒーロー + Bodoni系見出し + museum余白**」を抽出した架空のブランド。
