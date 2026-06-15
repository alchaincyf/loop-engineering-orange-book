[English](README.md) | [中文版](README_zh.md) | **日本語**

<p align="center">
  <img src="banner.jpg" alt="Loop Engineering 橙皮書（オレンジブック）" width="80%" />
</p>

# Loop Engineering：もう「それ何?」とは言わせない

> 橙皮書（オレンジブック）シリーズ · 花叔（HuaShu）著

**loop engineering（ループエンジニアリング）** を一冊で一気に腹落ちさせる小さな本。この言葉は 2026 年 6 月のあの一週間で突然火がついた——[Peter Steinberger](https://x.com/steipete/status/2063697162748260627)、Anthropic で Claude Code を率いる Boris Cherny、Google の [Addy Osmani](https://addyosmani.com/blog/loop-engineering/) が、ほぼ同時に同じ変化を指さし、そして名前をつけた。

一言で言えば：**エージェントに一つひとつ指示を出す人でいるのはやめよう。代わりに指示を出してくれるシステムを設計するんだ。**

<p align="center">
  <img src="screenshots/page-cover.png" width="45%" />
  <img src="screenshots/page-toc.png" width="45%" />
</p>

## ダウンロード

| 版 | PDF |
|----|-----|
| 中文版（中国語） | **[PDF ダウンロード](https://github.com/alchaincyf/loop-engineering-orange-book/raw/main/Loop-Engineering橙皮书-v260615.pdf)** |
| English（英語） | **[PDF ダウンロード](https://github.com/alchaincyf/loop-engineering-orange-book/raw/main/Loop-Engineering-The-Complete-Guide-v260615.pdf)** |

## この本が扱うこと

ループエンジニアリングは、**ハーネスの一つ上の階にある**。ハーネスエンジニアリングが単発のエージェントを武装させる——どんなツールを渡すか、何をもって「完了」とするか——のに対して、ループエンジニアリングはその外側の殻だ。タイマーで回り、自分で小さな手伝い役を生み出し、出てきたものを検証し、何をやったかを覚え、次に何をするかを決める。一度組んでしまえば、あとはそいつがあなたの代わりにエージェントを突っつく。

**《Harness Engineering》** 橙皮書を読んだ人にとって、これはその上の階だ。とはいえ独立した一冊なので、前作を読んでいなくても問題ない。

**4 部・9 章：**

| 部 | 内容 | 章 |
|----|------|----|
| 一 · それは何か | 定義、一週間で火がついた経緯、prompt → context → harness → loop の 4 層スタック | §01–02 |
| 二 · どう回るのか | 一つの loop の 5 つの動作、組むのに必要な 6 つの部品、なぜコードを書く AI は自分に点をつけられないのか | §03–05 |
| 三 · どこで動き、何を払うのか | 3 つの実在する loop（Addy の朝のトリアージ、Stripe の Minions、スケジューリングの現実）と、4 つの代償——検証負債、理解の腐敗、トークンの暴走、認知の明け渡し | §06–07 |
| 四 · どう始めるか | 起動ボタンを押すだけの人ではなく、エンジニアであり続ける。そして今日、最初の loop を組む | §08–09 |

<p align="center">
  <img src="screenshots/page-ch01.png" width="45%" />
  <img src="screenshots/page-ch03.png" width="45%" />
</p>

## こんな人に

- すでに Claude Code / Codex / Cursor を使っているが、まだ一つひとつ手でエージェントに指示を与えていて、一つ上の段に上がりたい人
- 「もうエージェントに prompt を打つべきじゃない」がなぜ一週間で広まったのか気になる AI ヘビーユーザー
- 《Harness Engineering》橙皮書を読んで、その外側の loop がほしくなった人

本書の事例はすべて、公開された一次情報から取っている——Addy Osmani の起点となった記事、Anthropic のハーネスエンジニアリングのブログ、Stripe の Minions、そして Claude Code / Codex の公式ドキュメント。

## 橙皮書（オレンジブック）シリーズ

これは橙皮書シリーズの一冊——無料で実用的な AI ツールガイドだ。ほかにも Claude Code、Harness Engineering、Agent Skills、OpenClaw などがある。

橙皮書はすべて無料でダウンロードできる：**[huasheng.ai/orange-books](https://www.huasheng.ai/orange-books)**

## 著者について

**花叔（HuaShu）** · AI Native Coder · インディー開発者

全プラットフォーム合計 50 万人超のフォロワーを持つ AI コンテンツクリエイター。すべてのプロダクト——App Store の有料ランキングで 1 位を取った iOS アプリを含む——を AI ツールだけで作り上げ、コードを一行も手書きしていない。Nuwa.skill、huashu-design などをオープンソース化している。

- X/Twitter：[@AlchainHust](https://x.com/AlchainHust)
- YouTube：[@Alchain](https://www.youtube.com/@Alchain)
- Bilibili：[花叔v](https://space.bilibili.com/14097567/)
- WeChat 公式アカウント：花叔
- ウェブサイト：[huasheng.ai](https://www.huasheng.ai/)

## バージョン

- **v260615** — 第一版。ループエンジニアリングが立ち上がったまさにその週（2026 年 6 月）に書き上げた。Addy Osmani の起点となった記事と Claude Code / Codex 公式ドキュメントに基づく。
- AI ツールの進化は速い。最新情報は各プロダクトの公式ドキュメントを参照してほしい。

## ライセンス

[MIT License](LICENSE) — 商用を含め、自由に使用・複製・改変・配布できる。出典の明記は歓迎するが、必須ではない。
