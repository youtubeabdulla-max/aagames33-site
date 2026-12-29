# aagames33.com

The AA Games studio website: plain HTML and CSS served by GitHub Pages from the `main` branch,
with the custom domain in `CNAME`. No build step. The only JavaScript is a few lines on each game page that
start the trailer (and leave it paused for visitors who asked their device for less motion). For the owner's
editing steps see [HOW_TO_EDIT.md](HOW_TO_EDIT.md).

## Layout (new look, December 2026)

- `index.html`: home page: sky hero with the nine game posters in two fanned rows (5 + 4), a facts strip, one card per game
  ("Our games"), one spotlight per game ("Inside each game"), About, Help & privacy, contact
- `<game>/index.html`: one page per game, themed in that game's own colours and font: trailer in a phone
  frame, store pictures, artwork, about + features, upcoming skins, help, more games
- `<game>/` files: `icon.webp`, `poster.webp` (first store picture, with the game's logo), `art-N.webp`
  (AI scenes; ColorLand: key art, plus `wide-N.webp`), `shot-N.webp` (real game screens with captions),
  `trailer.mp4` + `trailer.webp`, `share.jpg`, `skins/` for upcoming skins. RIFT and Snow Slingers also have
  `play-1.webp` and `play-2.webp` (real screens for the home spotlight). Snow Slingers has no `art-N.webp`, but
  `logo.webp`, `track-N.webp`, `new-N.webp`, `racer-N.webp`, `kart-N.webp` and `type-N.webp`
- **Stack Card and Splash Havoc have two folders each.** The game pages are `stack-card/` and `splash-havoc-game/`.
  `umo-stack/` (help, privacy, terms, account deletion) and `splash-havoc/` (support, privacy) were made by those games'
  own sessions, are linked from the stores and are used by app review: don't edit, move or rename them from here
- `fleetzy/` is Fleetzy: Mech Strike's game page; `fleetzy-mech-strike/` holds its support page, privacy policy and
  terms (made by the fleetzy session, linked from the stores: keep them). `snow-slingers/` holds the game page and, made
  by the Snow Slingers session, `privacy.html` and `terms.html` (also linked from the stores)
- `carrom-crew/get/`, `chromo-rush/get/`, `rift-world-rush/get/`: ads landing pages that send iPhones to the
  App Store and Android to Google Play. Made by the ads session; they carry their own styles. Keep them.
- `assets/style.css`: all styles. Each game's colours are CSS variables on its card, spotlight and page
  `<body>` (`--g1 --g2 --g3 --accent --ink`); its title font is a `font-...` class; ColorLand and
  Chromo Rush also have `light` (Chromo's page sets its own page colours with `--bg --tint --edge`).
- `assets/fonts/`: Fredoka and Nunito for the studio, plus each game's own title font (Titillium Web,
  Rubik Black, Fredoka Bold, Kanit Black Italic, Poppins Bold, Lilita One), all subset to Latin as WOFF2 (Rubik as WOFF) and all under the
  SIL Open Font License (license files next to them)
- `404.html`, `robots.txt`, `sitemap.xml`, `favicon.ico`, `apple-touch-icon.png`, `assets/logo.svg`,
  `assets/og.jpg` (home link preview), `.nojekyll`
- The game cards are a sideways strip up to 999 px, three in a row from 1000 px and five in a row from 1160 px

All paths are root-absolute (`/assets/...`), so the site must be served from the domain root.

## Where the pictures and videos came from

**Stack Card, Splash Havoc, Snow Slingers and RIFT (23 Dec 2026)** and **Chromo Rush and Fleetzy (19 Dec 2026):** see
the sections below; for RIFT only `art-N.webp` is still from the table. The rest was
made by the **Store look** session on 11 Dec 2026 (and, for ColorLand's key art, the colorland session),
copied from the game folders (read only) and resized for the web:

| Site file | Carrom Crew, RIFT, Bonbon Blast | ColorLand |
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

### Stack Card, Splash Havoc, Snow Slingers and RIFT (23 Dec 2026)

All four trailers are cuts of **real gameplay recordings** (no slideshow, no mockup), silent, at most 4.8 MB.

- **Stack Card** (coming soon): clip from the full match recorded for App Review, with the phone's status bar cropped off
  and no sign-in or nickname shown; screens from its store pictures; the loose cards in the artwork are drawn
  from the game's current card design. Rules: always "Stack Card", no other card game's name, no price.
- **Splash Havoc** (coming soon): clip from its gameplay recording, screens from its store pictures. Rules: no price.
- **Snow Slingers**: version 3.1 is in the App Store since 29 Dec 2026 (Google Play: closed test only). Page and home page
  show 3.1. Everything is from the game itself (`SnowSlingers-3D`, read only): `trailer.mp4` is cut from the
  film of all nine battle races, `shot-N.webp` are its App Store pictures (`StoreAssets/3.1/ios`), `play-N.webp` cuts of them,
  `track-N.webp`, `move-N.webp`, `new-N.webp`, `racer-N.webp` and `kart-N.webp` its menu pictures (`Resources/Garage/BattleTracks.jpg`, `BattleGuide.jpg`, `Sets2.png`, `Cards.png`; `move-2`, `move-4` and
  `move-6` are frames of the film), `type-1.webp` to
  `type-3.webp` its art, `type-4.webp` its page JOIN ROOM; icon, logo, poster and `share.jpg` its icon, wordmark and opening picture. The words follow the store text
  (`StoreAssets/3.1/texts`). Rules: always "Snow Slingers" (never its working name), no penguin, no release date or price, no age
  rating; online races always with "from 13 years on".
- **RIFT: World Rush**: screens and clip from version 1.5.4.

### Chromo Rush and Fleetzy (19 Dec 2026)

Composed here from each game's own art, fonts and real captures (game folders read only). Neither has a
gameplay video yet, so `trailer.mp4` is a silent slideshow of the poster and the screens, labelled "Preview".

- **Chromo Rush**, the Paper Sky look of version 2.1.2: paper art and font from `04_ART/redesign_2_2/`, real captures from
  `14_VALIDATION/paper_sky/` and `SIM_QA_PAPER_SKY/` (no test prices, ads or "NO ADS" button in the pictures). `icon.webp` is
  still the live icon. When 2.1.2 is live in the stores, delete the "A new paper look is coming" line on its page.
- **Fleetzy: Mech Strike**, its new look: `18_MECH_ART/chatgpt_ui_2026-12-18/` (backgrounds; real captures `wp6_*` only, never
  the `round2_new_look` mockups) and the game's logo, mechs and AI rivals. More new-look screens are coming from its session.
  Rules: no other game's name, no naval words, no price, "free" or "no ads" claim, no release date.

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
- `app-ads.txt` (who may sell ads in the games) is here for the games whose store entry names `aagames33.com`, first Snow Slingers
  (24 Dec 2026). The games that name `youtubeabdulla-max.github.io` use the file there: keep both, with the same seller lines

## Text to update later

- RIFT: World Rush page (`rift-world-rush/index.html`), feature line "No account, no sign-in, plays offline":
  true today, but RIFT is joining the shared game backend. When RIFT ships accounts / sign-in, change or
  remove that line (check the RIFT store listing at the time for the right wording).
