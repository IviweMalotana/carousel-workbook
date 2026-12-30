# The Carousel Shelf — display page for the new product carousels

**Published workbook:** https://iviwemalotana.github.io/carousel-workbook/ (GitHub Pages, from the public repo `IviweMalotana/carousel-workbook`). The deployed copy is generated from this folder; its header/footer links to `../cv/...` were pointed at `#downloads` / removed because the CV pages are not in that repo. Re-publish by copying this folder into a clone of the repo, re-applying those two link tweaks, committing and pushing to `main`.

`showcase/index.html` — open in a browser. One page, four collections, 131 frames, all assets + fonts copied into `showcase/` so the page is fully self-contained and loads offline.

## What is on the page

**01 · MyLittleBA** — 14-slide mobile walkthrough, 1080 × 1920 PNG.
Source: `C:\Users\Administrator\Desktop\mylittleba-mobile-carousel-1080x1920\` (left untouched). The display set is rendered from `assets/mylittleba/_slides.html` (same copy + raw phone screenshots; every slide's baked-in number matches the page counter and the zip). **v4 order: "Meet your new senior BA." opens the deck as slide 01; the old cover becomes 02 and the rest shift by one.**

| # | Slide | # | Slide |
|---|---|---|---|
| 01 | **Meet your new senior BA.** (cover / CTA with URL + outcome pills) | 08 | Code changes, ready to implement. |
| 02 | Your senior BA, on tap. | 09 | **See the new screen before it's built.** The proposed Welcome back / gift-note screen inside the same black phone frame as every other slide (`design-screen-phone.png`), headline + one-line subline above it |
| 03 | Start with a sentence. | 10 | Every feature in one list (Priorities) |
| 04 | The BA asks the right questions. | 11 | All the detail in one popup (change detail) |
| 05 | Answer inline. | 12 | One workspace. One repo. (GitHub settings) |
| 06 | A full change pack appears in chat. | 13 | Sync a living baseline. |
| 07 | User stories, ready to review. | 14 | Your workspace in your pocket (menu) |

Narrative: CTA cover → hook → the 4-step loop (sentence → questions → inline brief → change pack) → the outputs (stories, code, **design + clickable prototype**, priorities, detail) → where it lives (repo, living baseline) → menu.

Slide 09 art: `assets/mylittleba/design-screen-phone.png` is built from `design-screen-raw.png` (a tight crop of the proposed screen: purple surround + cream "Welcome back!" card with the new Gift note field, from `Desktop/mylittleba-carousel-raw/output-design.png`), padded with the same purple (#3d2241) to a 712 × 1540 full-bleed phone screen so it sits inside the standard black `.phone` frame like every other slide. Fact source: `mylittleba/docs/PROTOTYPES.md` — every request gets one self-contained, sandboxed, clickable HTML prototype alongside the diagrams.

**02 · Sales Assist (whatsmynextline)** — 9-slide TikTok carousel, 1080 × 1920 PNG.
Source: `C:\Users\Administrator\Documents\GitHub\sales-assist\.shots\tiktok\` → copied to `assets/sales-assist/`. Captions written from the screens themselves.

**03 · BeDifferentPackaging (Help Me Build)** — two formats, five brands each:

| Format | Brands | Size | Files |
|---|---|---|---|
| TikTok carousels | Terra, Cake, Elora, Melabody, Noir | 1080 × 1920 | `assets/bdp-tiktok/<brand>/01-hook … 08-checkout` |
| Mobile flow strips | same five | 750 × 1334 | `assets/bdp-mobile/<brand>/00-create-brand … 06-checkout-review` |

Source: `...\worktree\f3d240\glowing-sailor\docs\evidence\brand-video\` (`tiktok-carousels/` and `mobile/`), copied in. `downloads/tiktok-carousels.zip` is the original zip from that pack.

**04 · The Case Files (resume work)** — 7 decks × 4 slides, 1080 × 1350 (4:5). **Redone as v3** (`cv/carousels-v3/` → `assets/case-files/`, replaces the earlier butter/photo poster version): off-white cover with the photo as a rounded card, butter "manual way" list, ink build flow with connector nodes and tool pills, solid-colour "the number" slide. Self-hosted fonts, every slide rendered from `cv/carousels-v3/index.html`. Deck chips switch between:

| # | Case file | Company · area | The number |
|---|---|---|---|
| 01 | Direct Debit | bOnline · payments | 6 hrs back every week |
| 02 | Billing engine | bOnline · revenue ops | 7× billing capacity |
| 03 | Fraud & identity checks | bOnline · risk | 303% more fraud detected |
| 04 | HR & ATS platform | 1Nebula · hiring | 6 months to an owned platform |
| 05 | Support assistant | bOnline · customer support | 60% resolved without an agent |
| 06 | Year-End Accounts | consulting · UK accountancy | 1 upload → accounts, tax, PDF + iXBRL |
| 07 | Emerald Path | Dixon AI · platform | 3 months, blank page to production |

Each deck is: problem → the manual way → what I built → the number. The viewer is the same component; only the frame aspect differs (`#viewer-cf` is 4:5, all other collections are 9:16). Source copy lives in the `CASE_FILES` array in `index.html` (aligned with the plain-language v3 copy in `cv/carousels-v3/index.html` and `CASE-STUDIES.md`). The footer "Case files" link points to `cv/carousels-v3/index.html`.

## How it works

- Each collection has a stage viewer: big slide, ← → buttons, counter, caption, "open full size", and a thumbnail strip.
- BeDifferentPackaging has format tabs (TikTok / Mobile flow strips) and brand chips (Terra / Cake / Elora / Melabody / Noir).
- Click any slide (or thumbnail / "open full size") for the lightbox. Arrow keys work in the lightbox and on the page (they step whichever viewer is nearest the middle of the screen). Esc closes.
- Five download-ready zips in `downloads/`:
  - `mylittleba-mobile-carousel-1080x1920.zip` (2.9 MB)
  - `sales-assist-tiktok-1080x1920.zip` (1.2 MB)
  - `tiktok-carousels.zip` (9.4 MB — original from the BDP pack)
  - `bdp-mobile-flow-strips-750x1334.zip` (3.4 MB)
  - `case-files-carousels-1080x1350.zip` (6.4 MB — 28 PNGs, 7 decks, v3 design)

## Why it wasn't loading in the in-app browser

The first version pulled Archivo Black / DM Sans / Fraunces from Google Fonts with a render-blocking `<link>`. In an environment where that request hangs, the page stays blank. Fonts are now self-hosted in `showcase/fonts/` (4 woff2 files, ~225 KB) with `@font-face` inline in `index.html` — zero external requests. Verified with networking fully blocked.

## Slide orders (all three collections)

- **MyLittleBA**: hook → loop → outputs → repo/baseline → menu → CTA (table above).
- **Sales Assist**: landing → create workspace → dashboard → call room → the live price-objection answer → calls & Q&A → call recap → company documents → playbook.
- **BeDifferentPackaging · TikTok**: hook → brief → reference → picks → customisation → preview → cart → checkout.
- **BeDifferentPackaging · mobile flow strip**: create brand → prompt → brief & reference → picks → customisation → preview → cart → checkout review.

## Renderer fix

The stage image used to swap asynchronously (preload + 350 ms fallback). Clicking ← → quickly could let an older preload land after a newer one, so the picture, counter, caption and highlighted thumbnail drifted apart. The image is now set synchronously in the same function that updates the counter/caption/thumbs, so they can never disagree. Arrow keys also stay on the viewer you last touched while it is on screen.

## Editing captions or brands

Everything lives in the `DATA` block near the bottom of `index.html`: `MLBA.slides`, `SA.slides`, `BDP_BRANDS`, `TT_STEPS`, `MB_STEPS`, `CASE_FILES`. To add a fourth product, copy its PNGs into `assets/<name>/`, add a data object with the same `{src, n, label, title, sub}` shape, add a `.collection` section + a `VIEWER_IDS` entry, and call `buildViewer` / `renderViewer` for it.

## Notes

- Sources (Desktop folder, sales-assist `.shots/tiktok`, worktree, original zip) are untouched.
- Only external things left on the page are outbound profile links in the footer.
