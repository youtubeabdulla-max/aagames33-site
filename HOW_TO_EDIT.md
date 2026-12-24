# How to edit aagames33.com

The website is a set of plain files in this GitHub repository. When you save ("commit") a change on
github.com, the website updates by itself, usually in about a minute. There is nothing to build or install.

## Change some text (the quick way)

1. Go to <https://github.com/youtubeabdulla-max/aagames33-site> (signed in as youtubeabdulla-max).
2. Open the file you want to change (see the table below). For a game page, click the game's folder first,
   then `index.html`.
3. Click the **pencil icon** (Edit this file) at the top right of the file.
4. Change the words. Only change text that sits between a `>` and a `<`, and leave the parts inside `< >` as
   they are. Example: in `<p class="tagline">Flick, pocket, cover the Queen</p>` you change only
   `Flick, pocket, cover the Queen`
5. Click the green **Commit changes...** button, then **Commit changes** in the box that opens.
6. Wait about a minute and open <https://aagames33.com>. If you still see the old text, your browser is
   showing a saved copy: wait a few minutes or open the site in a private window.

## Where things are

| What you see on the site | File to edit |
|---|---|
| Home page (top text, poster fan, one spotlight per game, About, Help & privacy, contact) | `index.html` |
| Carrom Crew page | `carrom-crew/index.html` |
| Chromo Rush page | `chromo-rush/index.html` |
| RIFT: World Rush page | `rift-world-rush/index.html` |
| Bonbon Blast page | `bonbon-blast/index.html` |
| ColorLand page | `colorland/index.html` |
| Fleetzy: Mech Strike page | `fleetzy/index.html` (its support, privacy and terms are in `fleetzy-mech-strike/`) |
| Snow Slingers page | `snow-slingers/index.html` (its privacy and terms are next to it) |
| Stack Card page | `stack-card/index.html` (its help, privacy, terms and account deletion are in `umo-stack/`: leave them) |
| Splash Havoc page | `splash-havoc-game/index.html` (its support and privacy are in `splash-havoc/`: leave them) |
| Page shown for a broken link | `404.html` |
| Colours, sizes, fonts | `assets/style.css` |
| A game's pictures and trailer | that game's folder (see the list below) |
| Upcoming skin pictures | that game's `skins` folder |
| Pages for ads that send phones to the right store | `carrom-crew/get/`, `chromo-rush/get/`, `rift-world-rush/get/` (made by the ads work: leave them) |

In each game's folder:

- `icon.webp`: the game's icon
- `poster.webp`: the small poster in the fan at the top of the home page and under "More from AA Games"
- `art-1.webp`, `art-2.webp`, `art-3.webp`: the big artwork (art-1 and art-2 are also the spotlight pictures on the
  home page; RIFT and Snow Slingers use `play-1.webp` and `play-2.webp` there). ColorLand's Artwork section shows `wide-1.webp` and `wide-2.webp` instead (landscape pictures)
- `shot-1.webp`, `shot-2.webp`, ...: the real game screens under "Screenshots"
- `trailer.mp4` and `trailer.webp`: the trailer in the phone, and the picture shown before it plays (Chromo Rush
  and Fleetzy have a slideshow called "Preview" until there is a real video)
- Snow Slingers only: everything shows the new 3D version. `logo.webp` is its logo, `track-1.webp` to `track-8.webp` the tracks,
  `racer-1.webp` to `racer-12.webp` the racers, `type-1.webp` to `type-4.webp` the four ways to race. It has no `art-N.webp`.
  `now-1.webp` to `now-4.webp` are the first version that is in the App Store today

**When the 3D version of Snow Slingers is in the App Store:** in `snow-slingers/index.html` delete the line with `store-note`
and the whole section "In the App Store today", and change `status soon">New 3D version coming soon` to `status">Out now on iPhone`.
In `index.html` change `3D coming soon` and `3D version coming soon` the same way, and the line "First version out on iPhone".
Or ask Claude to do it.

- `share.jpg`: the picture that shows when someone shares the page in a chat app

Each game has its own colours and font, the same ones its store pictures use. They are in the
`style="--g1: ...; --g2: ...; --g3: ...; --accent: ...; --ink: ..."` part of the game's spotlight on the home
page and of the `<body ...>` line near the top of its own page: `--g1` to `--g3` are the background
gradient from light to dark, `--accent` the highlight colour and `--ink` the dark outline. You can change the
colour codes there; change both places so they match.

## When a game goes live on a store

Do this in **two files**: the home page `index.html` and the game's own `index.html`.

1. Find the line with `Coming soon to` for that store, for example
   `<span class="store soon"><small>Coming soon to</small>Google Play</span>`.
2. Right above it is a note that starts with `<!-- When it is live, replace the next line with:`.
   Copy the `<a class="store" ...>...</a>` part out of that note.
3. Replace the whole `<span class="store soon">...</span>` line with what you copied, then delete the note.
4. Change the game's label, in both files: `<span class="status soon">Coming soon</span>` becomes
   `<span class="status">Out now</span>` when it is out on both stores, or `Out now on iPhone` /
   `Out now on Android` when it is out on one (keep `class="status"` without `soon` once it is out anywhere).
5. On the home page, also update the line under "Our games" (for example "5 games out now and 4 on the way").
6. Commit, then tap the new button on your phone to check it opens the store.

The store links, ready to use:

| Game | App Store | Google Play |
|---|---|---|
| Carrom Crew | live already | live already |
| Chromo Rush | live already | live already |
| RIFT: World Rush | live already | live already |
| ColorLand | live already | `https://play.google.com/store/apps/details?id=com.colorland.app` |
| Bonbon Blast | `https://apps.apple.com/app/id6816154385` | `https://play.google.com/store/apps/details?id=com.angames.bonbonblast` |
| Fleetzy: Mech Strike | `https://apps.apple.com/app/id6813872280` | `https://play.google.com/store/apps/details?id=com.fleetzy.game` |
| Snow Slingers | live already | `https://play.google.com/store/apps/details?id=com.angames.snowslingers` |
| Stack Card | `https://apps.apple.com/app/id6849911863` | ask Claude when it is live |
| Splash Havoc | `https://apps.apple.com/app/id6850170420` | `https://play.google.com/store/apps/details?id=com.aagames.splashhavoc` |

(Checked on 23 Dec 2026.)

## Add an upcoming skin

1. Get the picture ready: square (about 600 x 600 pixels), PNG, JPG or WebP, ideally under 300 KB.
   Give it a simple name: small letters and dashes, no spaces, for example `gold-striker.png`.
2. On GitHub open the game's folder, then its `skins` folder. Click **Add file** > **Upload files**, drag the
   picture in, and click **Commit changes**.
3. Open the game's `index.html` and click the pencil. Find the **Upcoming skins** section (on ColorLand
   and Fleetzy it is called **Coming next**; on Snow Slingers it is under **Twelve racers**). It has a note with a 4-line example:

   ```html
   <article class="skin">
     <img src="/carrom-crew/skins/gold-striker.png" alt="Gold Striker" loading="lazy">
     <div><b>Gold Striker</b><span>Coming in December</span></div>
   </article>
   ```

   Copy those 4 lines and paste them **under** the note, after its closing `-->`. Change the picture's file
   name, the skin name (it appears twice: in `alt="..."` and in `<b>...</b>`), and the date text.
4. Delete the box that says "New skins are on the way" (the 4 lines that start with
   `<div class="skin-empty">` and end with `</div>`) once your first skin is in.
5. Commit. For more skins, paste more 4-line blocks one under another.

## Change the contact e-mail

The address is on every page (the Contact box, the footer, and the Help box on each game page): 11 files,
`index.html`, `404.html` and the 9 game pages (the help, privacy and terms pages in `fleetzy-mech-strike/`, `snow-slingers/`,
`umo-stack/` and `splash-havoc/` have it too). In each file, replace the old address everywhere it appears
(it is written twice on some lines: once after `mailto:` and once as the visible text). The quickest way is
to ask Claude: "change the contact e-mail on aagames33.com to ...".

## Replace a picture or the trailer

Upload a new file with **exactly the same name** into the same folder (for example
`carrom-crew/shot-2.webp`): GitHub replaces the old one. If your new picture is a PNG, upload it as
`shot-2.png` and change `shot-2.webp` to `shot-2.png` in the game's `index.html`.

- Screenshots and the trailer are tall phone shape (like 1290 x 2796); artwork is 9 x 16 (like 720 x 1280).
- Keep pictures small (under about 300 KB each) and the trailer under about 5 MB, or the page gets slow.
  Store-size files are much bigger: ask Claude to make web-size copies, as it did for the December 2026 look.
- The trailer must be an `.mp4` file (H.264 video) so it plays on every phone.

## Text to update later

- **RIFT: World Rush** page: the feature line "No account, no sign-in, plays offline" is true today. RIFT is
  joining the shared game backend, so when RIFT gets accounts or sign-in, change or remove that line in
  `rift-world-rush/index.html`.

- **Chromo Rush** page: when version 2.1.2 (the new paper look) is live in the stores, delete the line "A new paper look is
  coming in the next update. These pictures show it." in `chromo-rush/index.html`.

## Made a mistake?

Nothing is lost: GitHub keeps every version. Open the file, click **History**, open the version from before
your change, copy its text, then edit the file and paste it back. Or ask Claude to undo it for you.

## Ask Claude instead

You can ask any Claude session things like "on aagames33.com, change the Carrom Crew tagline to ..." or
"add this skin to the Chromo Rush page". The files are in `~/Desktop/AN GAMES/aagames33-site`, and Claude
can preview the change, commit it and push it over SSH (see `README.md`).

## Please don't touch

- `CNAME`: it holds `aagames33.com`. Deleting it takes the site off your domain.
- The DNS records at Cloudflare for `aagames33.com`:
  - the website's: the four `A` records, `www`, and the `_github-pages-challenge-youtubeabdulla-max` TXT
  - the game backend's: `api` and `_acme-challenge.api`
  - Carrom Crew's own server: `carrom-server` and `_acme-challenge.carrom-server`
  - e-mail for support@aagames33.com: the three `MX` records, the `v=spf1 ...` TXT and the
    `cf2024-1._domainkey` TXT (Cloudflare Email Routing)
  - the `google-site-verification` TXT (your Google Workspace)
- The `umo-stack/`, `splash-havoc/` and `fleetzy-mech-strike/` folders: the app stores link to those pages.
- The `get/` pages in the Carrom Crew, Chromo Rush and RIFT folders: ads link to them.
- `app-ads.txt` tells Google who may sell ads in the games. Don't delete or rename it. There is a second one at
  `youtubeabdulla-max.github.io/app-ads.txt` for the games whose store page names that address. Ask Claude to change both together
