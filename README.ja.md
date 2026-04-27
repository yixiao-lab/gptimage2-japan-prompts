# GPT Image 2 Japan — プロンプトライブラリ

SNS投稿画像、商品画像、アニメ風アイコン、VTuberアバター、ゆるキャラマスコット、LINEスタンプ風イラストのための、**そのまま使える日本語AI画像プロンプト集**です。

このリポジトリのプロンプトはすべて [gptimage2.jp](https://gptimage2.jp) のテンプレートで実際に使われています。各テンプレートには対応するランディングページがあり、ブラウザから1クリックで生成できます。

> English version: [README.md](./README.md)

## このリポジトリについて

多くのAI画像生成ツールは、空白のプロンプト入力欄を提供します。日本のユーザー（小規模ECオーナー、VTuber、コンテンツクリエイター、メルカリ出品者）は、ゼロからプロンプトを書くより、用途別の信頼できるテンプレート（"Instagram投稿画像"、"メルカリ出品写真"、"LINEスタンプ風"、"VTuberアバター"）を求めていることが多いです。

このリポジトリは、[gptimage2.jp](https://gptimage2.jp) で使用している日本語プロンプトを公開し、誰でも以下のように利用できるようにすることを目的としています：

- ChatGPT、Sora、Midjourney、Stable Diffusion などにそのままコピー
- 変数（テーマ、配色、雰囲気、キャラ設定）を調整して自分の用途に合わせる
- gptimage2.jp の対応テンプレートページを開いて1クリックで生成する

すべてのプロンプトは [CC0-1.0](./LICENSE) で公開されています — 商用利用を含めて自由に使えます。

## テンプレート一覧

| テンプレート | 用途 | 比率 | プロンプト | テンプレートページ |
| --- | --- | --- | --- | --- |
| アニメ風アイコン | SNSプロフィール、アバター | 1:1 | [`prompts/anime-icon.md`](./prompts/anime-icon.md) | [/templates/anime-icon](https://gptimage2.jp/templates/anime-icon) |
| ゆるキャラマスコット | アプリ・ブランド素材 | 1:1 | [`prompts/kawaii-mascot.md`](./prompts/kawaii-mascot.md) | [/templates/kawaii-mascot](https://gptimage2.jp/templates/kawaii-mascot) |
| VTuberアバター | 配信プロフィール、チャンネル素材 | 3:4 | [`prompts/vtuber-avatar.md`](./prompts/vtuber-avatar.md) | [/templates/vtuber-avatar](https://gptimage2.jp/templates/vtuber-avatar) |
| LINE風スタンプ | リアクションスタンプセット | 1:1 | [`prompts/line-sticker.md`](./prompts/line-sticker.md) | [/templates/line-sticker](https://gptimage2.jp/templates/line-sticker) |
| Instagram投稿画像 | SNS投稿、noteアイキャッチ | 1:1 | [`prompts/instagram-post.md`](./prompts/instagram-post.md) | [/templates/instagram-post](https://gptimage2.jp/templates/instagram-post) |
| YouTubeサムネイル | 動画サムネイル | 16:9 | [`prompts/youtube-thumbnail.md`](./prompts/youtube-thumbnail.md) | [/templates/youtube-thumbnail](https://gptimage2.jp/templates/youtube-thumbnail) |
| 商品画像 | EC商品ページ、広告 | 1:1 | [`prompts/product-image.md`](./prompts/product-image.md) | [/templates/product-image](https://gptimage2.jp/templates/product-image) |
| メルカリ商品写真 | フリマ出品 | 4:3 | [`prompts/mercari-photo.md`](./prompts/mercari-photo.md) | [/templates/mercari-photo](https://gptimage2.jp/templates/mercari-photo) |
| セールバナー | EC・SNS広告 | 16:9 | [`prompts/sale-banner.md`](./prompts/sale-banner.md) | [/templates/sale-banner](https://gptimage2.jp/templates/sale-banner) |
| カフェメニューポスター | 店頭、メニュー告知 | 3:4 | [`prompts/cafe-menu-poster.md`](./prompts/cafe-menu-poster.md) | [/templates/cafe-menu-poster](https://gptimage2.jp/templates/cafe-menu-poster) |
| コスメ商品画像 | 美容商品ビジュアル | 1:1 | [`prompts/cosme-product.md`](./prompts/cosme-product.md) | [/templates/cosme-product](https://gptimage2.jp/templates/cosme-product) |
| 桜・抹茶・和風 | 季節投稿、和風ブランド | 1:1 | [`prompts/japanese-visual.md`](./prompts/japanese-visual.md) | [/templates/japanese-visual](https://gptimage2.jp/templates/japanese-visual) |

機械可読なインデックスは [`prompts/index.json`](./prompts/index.json) にあります。

## 使い方

### A: gptimage2.jp で生成する（推奨）

上記のテンプレートページのリンクを開き、**生成** ボタンを押すだけ。プロンプトと比率は自動でセットされます。

### B: 他のツールで使う

[`prompts/`](./prompts/) ディレクトリ内の任意ファイルから **Prompt (Japanese)** ブロックをコピーし、好きなツール（ChatGPT、Sora、Midjourney、Nano Banana、Stable Diffusion、Flux、Gemini Image など）に貼り付けてください。比率はファイル内に記載されています。

### ヒント — 変数を変えて自分用に

各プロンプトファイルには、調整しやすい **fields** が記載されています：

```
fields: 人物 / 瞳の色 / 髪型 / 服装 / 背景色
```

これらの語句をプロンプト内で書き換えると、自分のキャラ・ブランド・季節・キャンペーンに合わせた画像が作れます。

## 貢献

新しい日本語プロンプトの Pull Request を歓迎しています。特に以下の領域：

- 日本酒・和食・観光ビジュアル
- ライトノベル風キャラクター
- VTuber 立ち絵バリエーション
- ECカテゴリ別商品画像（食品・アパレル・雑貨）

[`prompts/anime-icon.md`](./prompts/anime-icon.md) のフォーマットを参考にしてください。

## ライセンス

プロンプトは [CC0-1.0](./LICENSE) で公開されています。出力結果の使用・改変・再配布・販売はすべて自由です（クレジット表記不要）。テンプレートが役に立った場合、[gptimage2.jp](https://gptimage2.jp) へのリンクをいただけると嬉しいですが、必須ではありません。

## リンク

- サイト：<https://gptimage2.jp>
- テンプレート一覧：<https://gptimage2.jp/templates>
- 料金：<https://gptimage2.jp/pricing>
