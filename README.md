# aagames33.com

The AA Games studio website: plain HTML and CSS served by GitHub Pages from the `main` branch,
with the custom domain in `CNAME`. No build step. The only JavaScript is a few lines on each game page that
start the trailer (and leave it paused for visitors who asked their device for less motion). For the owner's
editing steps see [HOW_TO_EDIT.md](HOW_TO_EDIT.md).

## Layout (new look, December 2026)

- `index.html`: home page: sky hero with a fan of the five game posters, a facts strip, one card per game
  ("Our games"), one spotlight per game ("Inside each game"), About, Help & privacy, contact
- `<game>/index.html`: one page per game, themed in that game's own colours and font: trailer in a phone
  frame, store pictures, artwork, about + features, upcoming skins, help, more games
- `<game>/` files: `icon.webp`, `poster.webp` (first store picture, with the game's logo), `art-N.webp`
  (AI scenes; ColorLand: key art, plus `wide-N.webp`), `shot-N.webp` (real game screens with captions),
  `trailer.mp4` + `trailer.webp`, `share.jpg`, `skins/` for upcoming skins
- `carrom-crew/get/`, `chromo-rush/get/`, `rift-world-rush/get/`: ads landing pages that send iPhones to the
  App Store and Android to Google Play. Made by the ads session; they carry their own styles. Keep them.
- `assets/style.css`: all styles. Each game's colours are CSS variables on its card, spotlight and page
  `<body>` (`--g1 --g2 --g3 --accent --ink`); its title font is a `font-...` class; ColorLand also has `light`.
- `assets/fonts/`: Fredoka and Nunito for the studio, plus each game's own title font (Titillium Web,
  Lilita One, Fredoka Bold, Kanit Black Italic, Poppins Bold), all subset to Latin as WOFF2 and all under the
  SIL Open Font License (license files next to them)
- `404.html`, `robots.txt`, `sitemap.xml`, `favicon.ico`, `apple-touch-icon.png`, `assets/logo.svg`,
  `assets/og.jpg` (home link preview), `.nojekyll`

All paths are root-absolute (`/assets/...`), so the site must be served from the domain root.

## Where the pictures and videos came from

All made by the **Store look** session on 11 Dec 2026 (and, for ColorLand's key art, the colorland session),
copied from the game folders (read only) and resized for the web:

| Site file | Carrom Crew, Chromo Rush, RIFT, Bonbon Blast | ColorLand |
|---|---|---|
| `shot-N.webp` (540 wide) | real game screens: `.../store_look_2026-12-11_screens_only/iphone/` (Bonbon: the `-shot-` slides of `store_look_2026-12-11/iphone/`) | `colorland/store/store_look_2026-12-11_screens_only/iphone/` (corrected caption "A PICTURE OF THE DAY") |
| `poster.webp` (400 wide) | first slide of `store_look_2026-12-11/iphone/` (AI scene + game logo) | composed here: key art + icon + name, in ColorLand's new cream style |
| `art-N.webp` (720 x 1280) | Store look's AI scenes `ai_art/<game>.jpg`, `_2`, `_3` | tall compositions of the two key-art pictures |
| `wide-N.webp` | | `colorland/store/graphics/keyart/keyart_*.jpg` (landscape, shown under Artwork) |
| `trailer.mp4` (540 wide) | `store_look_2026-12-11/promo_video/*_promo_886x1920.mp4` | made here: a 14 s slideshow of the 4 corrected screens (the Store look ColorLand promo still had the old caption and art style) |

The AI scenes and key art are promotional art: fine on the website, not as App Store screenshots (each
folder's README says where they may be used). `icon.webp` is unchanged from October except Bonbon Blast
(`BonbonBlast/Assets/_Game/Art/AppIcon.png`, the current icon).

Store status, store names and the game texts were checked against the live App Store and Google Play
listings on 11 Dec 2026; Bonbon Blast's text is its submitted 1.2.0 listing (not live yet).

## Preview and publish (for Claude sessions)

- Preview: serve the folder at the root of a local web server and open it in a browser, for example
  `python3 -m http.server 8433` from this folder, then <http://localhost:8433>. Check phone width (375 px) too,
  and the trailer with "reduce motion" on (it should wait for a tap).
- Publish: commit to `main` and `git push` (remote `git@github.com:youtubeabdulla-max/aagames33-site.git`,
  SSH; HTTPS pushes stop at a username prompt). Pages rebuilds in about a minute.
- DNS is at Cloudflare and all records are "DNS only" (grey cloud). The website's records: apex `A`
  185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153; `www` CNAME
  `youtubeabdulla-max.github.io`; `_github-pages-challenge-youtubeabdulla-max` TXT (domain verification).
- Records in the zone that are **not** the website's. Never change them from here:
  - game backend: `api` (A, AAAA) and `_acme-challenge.api` (CNAME to Fly)
  - Carrom Crew's own server: `carrom-server` (A, AAAA) and `_acme-challenge.carrom-server` (CNAME to Fly)
  - e-mail (Cloudflare Email Routing, support@aagames33.com forwards to youtubeabdulla@gmail.com):
    3 MX `route1/2/3.mx.cloudflare.net`, apex TXT `v=spf1 include:_spf.mx.cloudflare.net ~all`,
    TXT `cf2024-1._domainkey`. Moves to Google Workspace only when the owner's Workspace setup shows its
    MX step, exactly as Google says.
  - apex TXT `google-site-verification=...` (the owner's Google Workspace verification)
- `app-ads.txt` stays on `youtubeabdulla-max.github.io` (the stores list that address); don't add one here.

## Text to update later

- RIFT: World Rush page (`rift-world-rush/index.html`), feature line "No account, no sign-in, plays offline":
  true today, but RIFT is joining the shared game backend. When RIFT ships accounts / sign-in, change or
  remove that line (check the RIFT store listing at the time for the right wording).
