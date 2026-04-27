# GPT Image 2 Japan — Prompt Library

A free, ready-to-use collection of **Japanese AI image prompts** for SNS posts, product photos, anime icons, VTuber avatars, kawaii mascots, and LINE-style stickers.

These prompts power [gptimage2.jp](https://gptimage2.jp). Every template in this repository has a matching landing page where you can run the prompt directly in the browser.

> 日本語版は [README.ja.md](./README.ja.md) を参照してください。

## What is this?

Most AI image generators give you a blank prompt box. Japanese users — small shop owners, VTubers, content creators, EC sellers — usually do not want to start from zero. They want a known-good template for a concrete task ("Instagram 投稿画像", "メルカリ出品写真", "LINEスタンプ風", "VTuber アバター").

This repo collects the Japanese prompts we use on [gptimage2.jp](https://gptimage2.jp) so anyone can:

- Copy a prompt into ChatGPT, Sora, Midjourney, Stable Diffusion, etc.
- Adjust variables (theme, color, mood, character traits) for their own use case
- Open the matching template page on gptimage2.jp to generate it in one click

All prompts are released under [CC0-1.0](./LICENSE) — use them freely, including for commercial work.

## Templates

| Template | Use case | Aspect | Prompt | Live page |
| --- | --- | --- | --- | --- |
| Anime Icon | SNS profile, avatar | 1:1 | [`prompts/anime-icon.md`](./prompts/anime-icon.md) | [/templates/anime-icon](https://gptimage2.jp/templates/anime-icon) |
| Kawaii Mascot | App / brand mascot | 1:1 | [`prompts/kawaii-mascot.md`](./prompts/kawaii-mascot.md) | [/templates/kawaii-mascot](https://gptimage2.jp/templates/kawaii-mascot) |
| VTuber Avatar | Streaming, channel art | 3:4 | [`prompts/vtuber-avatar.md`](./prompts/vtuber-avatar.md) | [/templates/vtuber-avatar](https://gptimage2.jp/templates/vtuber-avatar) |
| LINE-style Sticker | Reaction sticker set | 1:1 | [`prompts/line-sticker.md`](./prompts/line-sticker.md) | [/templates/line-sticker](https://gptimage2.jp/templates/line-sticker) |
| Instagram Post | SNS post, note cover | 1:1 | [`prompts/instagram-post.md`](./prompts/instagram-post.md) | [/templates/instagram-post](https://gptimage2.jp/templates/instagram-post) |
| YouTube Thumbnail | Video thumbnail | 16:9 | [`prompts/youtube-thumbnail.md`](./prompts/youtube-thumbnail.md) | [/templates/youtube-thumbnail](https://gptimage2.jp/templates/youtube-thumbnail) |
| Product Image | EC product photo | 1:1 | [`prompts/product-image.md`](./prompts/product-image.md) | [/templates/product-image](https://gptimage2.jp/templates/product-image) |
| Mercari Photo | Flea-market listing | 4:3 | [`prompts/mercari-photo.md`](./prompts/mercari-photo.md) | [/templates/mercari-photo](https://gptimage2.jp/templates/mercari-photo) |
| Sale Banner | EC / SNS ad banner | 16:9 | [`prompts/sale-banner.md`](./prompts/sale-banner.md) | [/templates/sale-banner](https://gptimage2.jp/templates/sale-banner) |
| Cafe Menu Poster | Storefront, menu | 3:4 | [`prompts/cafe-menu-poster.md`](./prompts/cafe-menu-poster.md) | [/templates/cafe-menu-poster](https://gptimage2.jp/templates/cafe-menu-poster) |
| Cosme Product | Beauty product visual | 1:1 | [`prompts/cosme-product.md`](./prompts/cosme-product.md) | [/templates/cosme-product](https://gptimage2.jp/templates/cosme-product) |
| Japanese Visual | Sakura / matcha / wafu | 1:1 | [`prompts/japanese-visual.md`](./prompts/japanese-visual.md) | [/templates/japanese-visual](https://gptimage2.jp/templates/japanese-visual) |

A machine-readable index is available at [`prompts/index.json`](./prompts/index.json).

## How to use

### Option A — Run on gptimage2.jp (recommended)

Open the live page link above and click **生成** (Generate). The prompt and aspect ratio are pre-filled.

### Option B — Use anywhere else

Copy the **Prompt (Japanese)** block from any file under [`prompts/`](./prompts/) into your tool of choice (ChatGPT, Sora, Midjourney, Nano Banana, Stable Diffusion, Flux, Gemini Image, etc.). Set the aspect ratio shown in the file.

### Tip — adjust the variables

Every prompt file lists the **fields** that work well to customize:

```
fields: 人物 / 瞳の色 / 髪型 / 服装 / 背景色
```

Replace those phrases inside the prompt to fit your character, brand, season, or campaign.

## Contributing

Pull requests with new Japanese prompts are welcome — especially for:

- 日本酒・和食・観光ビジュアル
- ライトノベル風キャラクター
- VTuber 立ち絵バリエーション
- ECカテゴリ別商品画像（食品・アパレル・雑貨）

Please follow the format used in [`prompts/anime-icon.md`](./prompts/anime-icon.md):

1. Frontmatter (id, title, aspect ratio, tags, use cases, fields)
2. English description
3. Japanese prompt block (the canonical prompt)
4. Recommended settings
5. Link back to the template page on gptimage2.jp

## License

Prompts are released under [CC0-1.0](./LICENSE). You may use, modify, redistribute, and sell outputs without attribution. If you find the templates useful, a link back to [gptimage2.jp](https://gptimage2.jp) is appreciated but not required.

## Links

- Site: <https://gptimage2.jp>
- Templates index: <https://gptimage2.jp/templates>
- Pricing: <https://gptimage2.jp/pricing>
- X (日本語): post link in repo bio
