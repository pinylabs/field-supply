# Field Supply

> **Preview: the full template is being built by the Pinies.** This repository is a small working EmDash site: its home page is the accepted design, and the rest is EmDash's own `starter-cloudflare` template. The Pinies' real build lands here later.

A dark, wide-type EmDash shop for a small clothing label, its products, cart and checkout from Shopify.

![Field Supply's home page](.piny/preview.webp)

## Demo

The live demo: [field-supply.piny.cloud](https://field-supply.piny.cloud/).

## Start it

- **In Piny:** pick it in the Templates tab.
- **Outside Piny:** `npm create astro -- --template github:pinylabs/field-supply`, then `pnpm install` and `pnpm dev`, and open `/_emdash/admin` to set up the site.

It needs Node 22 or later and pnpm. On Cloudflare it uses a D1 database (`DB`) and an R2 bucket (`MEDIA`), as EmDash's Cloudflare templates do.

## Build and deploy it

It runs on Cloudflare Workers and keeps its content in Cloudflare's services, named in `wrangler.jsonc`: a D1 database (`DB`) and an R2 bucket for media (`MEDIA`). To put it on your own Cloudflare account:

1. Sign in with Wrangler: `pnpm exec wrangler login`.
2. Make the database and the bucket, and put the database's id that Wrangler prints into `wrangler.jsonc`, as its `database_id`:

   ```sh
   pnpm exec wrangler d1 create field-supply
   pnpm exec wrangler r2 bucket create field-supply-media
   ```

3. Build and deploy: `pnpm run deploy`, which runs `astro build` and then `wrangler deploy`.

Then open `/_emdash/admin` on the deployed site to set it up. Cloudflare's [Astro guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/astro/) and Wrangler's [commands](https://developers.cloudflare.com/workers/wrangler/commands/) say more.

## Change its look

The pages are drawn with Tailwind CSS 4. Every colour, face, type size, radius and layout size is a token in [`src/styles/theme.css`](src/styles/theme.css): edit that file to change the look. [`src/styles/global.css`](src/styles/global.css) holds the rest: the motion, which stops under reduced motion, a few shared parts, and the styles of what EmDash renders.

## Photos and video

The site's own copies are in `seed/media`, each at the width its largest place needs. The seed brings them into the site's media library (R2, and the local copy of it in development), so an editor can replace any of them in the admin or, with EmDash's Edit mode turned on, in place on the page, and the shop, journal and product pages draw them through EmDash's `<Image>` at the sizes each place needs, which Cloudflare's Images binding resizes for each width a page asks on a site that Piny publishes. Each `$media` entry in `seed/seed.json` names its file by the repository's raw address at the commit that added it, since EmDash only downloads seeded media from a public address. The preview home draws the same files from `seed/media` through `astro:assets`, at the widths its marquee and cards need. Every page credits them in its footer.

- Home: the hero marquee: [Mike Von](https://unsplash.com/@thevoncomplex) on Unsplash, [Unsplash License](https://unsplash.com/license), from [its page](https://unsplash.com/photos/man-wearing-orange-jacket-and-white-hat-sitting-on-pavement-QW9FrzPj70U), kept as `seed/media/coach-jacket.jpg`.
- Home: the hero marquee: [Mike Von](https://unsplash.com/@thevoncomplex) on Unsplash, [Unsplash License](https://unsplash.com/license), from [its page](https://unsplash.com/photos/woman-in-gray-t-shirt-and-gray-pants-sitting-on-gray-concrete-bench-during-daytime-YsiSAp3ccvk), kept as `seed/media/loop-sweatpant.jpg`.
- Home: a product, and its second picture: [The Ian](https://unsplash.com/@theian20) on Unsplash, [Unsplash License](https://unsplash.com/license), from [its page](https://unsplash.com/photos/men-wearing-a-grey-hoodie-jacket-leaning-in-a-wall-during-daytime-ZCoqcrWp9GY), kept as `seed/media/sand-hoodie.jpg`.
- Home: a product; the product page: [Dev Benjamin](https://unsplash.com/@dev_irl) on Unsplash, [Unsplash License](https://unsplash.com/license), from [its page](https://unsplash.com/photos/young-woman-with-blonde-hair-wearing-a-dark-hoodie-xqhif3j_SAg), kept as `seed/media/night-hoodie.jpg`.
- Home: a product: [Muhammad Reza Pahlevi](https://unsplash.com/@rezaphlvx) on Unsplash, [Unsplash License](https://unsplash.com/license), from [its page](https://unsplash.com/photos/a-man-wearing-a-t-shirt-that-says-out-of-the-ordinary--7oth7kZEo8), kept as `seed/media/ordinary-tee.jpg`.
- Home: a product, and the marquee: [Mediamodifier](https://unsplash.com/@mediamodifier) on Unsplash, [Unsplash License](https://unsplash.com/license), from [its page](https://unsplash.com/photos/white-hoodie-and-distressed-jeans-kJXGTOY1wLQ), kept as `seed/media/heavy-hoodie.jpg`.

## Licence

MIT. Built on EmDash's `starter-cloudflare` template, MIT, Copyright 2026 Cloudflare Inc.; its notice is kept in [LICENSE](LICENSE). Made by the Pinies in [Piny](https://piny.studio/). The Piny Studio mark in `public/brand` is Piny's and is not covered by this template's MIT licence.

The footer shows the five Pinies who made the site, drawn as Piny draws them, in `src/components/PiniesFaces.astro`. From left to right: Sara, the Designer (a violet circle, with her pencil); Kai, the Developer (a coral triangle, with a laptop); Your Innie, in the middle and a little larger (a green square, with the golden key); Lee, QA (an amber hexagon, with a magnifying glass); and Mia, the Reviewer (a blue diamond, with a lightbulb). Beside "EmDash" in the footer is EmDash's mark, `src/components/EmDashMark.astro`: the `LogoIcon` of `@emdash-cms/admin` 1.4.0, MIT, Copyright 2026 Cloudflare Inc.

The fonts, Archivo and IBM Plex Mono, come from their Fontsource packages, installed from the lockfile, and Astro serves them from the site itself: no font service is asked. Each is under the SIL Open Font License 1.1, which its package holds.
