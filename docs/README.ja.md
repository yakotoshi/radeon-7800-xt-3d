<p align="center">
  <a href="README.es.md">Español</a> · <a href="../README.md">English</a> · <a href="README.zh.md">简体中文</a> · <strong>日本語</strong> · <a href="README.ko.md">한국어</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.ru.md">Русский</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.pt.md">Português</a>
</p>

<a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=ja"><img src="cover.ja.png" width="100%" alt="AMD Radeon RX 7800 XT · 操作できる3D分解図"></a>

<p align="center">
  <strong><a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=ja">3Dモデルを開く</a></strong> · <a href="https://github.com/yakotoshi/radeon-7800-xt-3d/raw/refs/heads/main/index.html">HTML をダウンロード</a> · <a href="#controls">操作方法</a> · <a href="#sources">出典</a>
</p>

## ファンの下には何がある？

カバーとヒートシンクを外すと、8個のメモリーチップに囲まれた Navi 32 GPU が見えます。基板を裏返し、GPU の真裏にある小さなコンデンサーを拡大してみましょう。

**2,133点の部品**を一つずつ選び、取り外して回転できます。各部品には短い説明があり、「仕組み」を開くと詳しい解説も読めます。

<a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=ja&amp;view=exploded"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../explore.png"><img src="../teardown.webp" width="100%" alt="分解図、GPU、基板裏面の部品"></picture></a>

### 1分で試してみる

1. **ツアー開始**を選びます。無音のツアーは2分17秒です。
2. ヒートシンクが浮き上がる [**0:42**](https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=ja&t=42) ごろに一時停止します。
3. **部品**を開き、[**0408**](https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=ja&t=42&part=0408) を検索します。セラミックコンデンサーを選ぶと拡大されます。
4. **取り外す**を選ぶと、元の取り付け位置が点線で示されます。**単体表示**で端子を間近から観察できます。
5. **再開**を選びます。コンデンサーが元の位置に戻り、ヒートシンクは中断した位置から動き始めます。

<a id="controls"></a>
## 操作方法

| 操作 | スマートフォン | パソコン |
| --- | --- | --- |
| 回転 | 1本指でドラッグ | 左ドラッグまたは矢印キー |
| 拡大・縮小 | 2本指を開く・閉じる | 見たい場所でホイールを回す |
| 平行移動 | 2本指でドラッグ | 右または中央ボタンでドラッグ |
| 視線軸で回転 | 2本指でひねる | Shift + ドラッグまたは Q / E |
| 部品を拡大 | ダブルタップ | ダブルクリックまたは F |
| カードを裏返す | 裏返すボタン | B |
| 画面に収める | 枠のボタン | Home |

### はじめに

スマートフォンまたはパソコンの WebGL 対応ブラウザーでモデルを開きます。地球のアイコンで言語を切り替えられます。パソコンでは `index.html` をダウンロードし、オフラインでも開けます。

シーン、立体形状、解説、全11言語、[Three.js](https://threejs.org/)、[Manrope](https://github.com/sharanda/manrope) フォントと各ライセンスを1つの HTML ファイルに収めています。ビルドもサーバーも不要です。

<a id="sources"></a>
## モデルの精度

**Radeon RX 7800 XT Made by AMD** のリファレンス設計をもとに、基板の両面、冷却機構、留め具を写真から復元しました。寸法、隠れた面、配線、一部の小さな部品は推定です。未確認の定格値や回路内の役割は各部品の注記で示しています。

はんだ付けされた部品も仮想的に取り外せます。カードの仕組みを学ぶためのモデルです。修理手順については、お使いの基板の資料をご覧ください。

- リファレンスカードの仕様 — [AMD](https://www.amd.com/en/products/graphics/desktops/radeon/7000-series/amd-radeon-rx-7800-xt.html)
- 基板と電源回路 — [Igor’sLAB](https://www.igorslab.de/en/radeon-rx-7800xtx-and-rx-7700xt-review/4/)
- 冷却機構 — [Igor’sLAB](https://www.igorslab.de/en/radeon-rx-7800xtx-and-rx-7700xt-review/5/)
- 分解写真 — [TechPowerUp](https://www.techpowerup.com/review/amd-radeon-rx-7800-xt/3.html) · [Hardware Busters](https://hwbusters.com/gpu/amd-radeon-rx-7800-xt-rx-7700-xt-performance-power-analysis-noise-output/5/)
- 外観、端子、寸法 — [LanOC](https://lanoc.org/review/video-cards/amd-radeon-rx-7800-xt?start=2)
