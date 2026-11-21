# Cutline, a Shopify theme

A premium Online Store 2.0 theme for menswear brands: clean white pages, condensed capitals and a tailor's measuring tape running through the shop, with wooden suit hangers on a steel rail and card tickets pinned with safety pins. It has Arabic and right-to-left support, Egyptian delivery features, and selling tools that usually need apps.

- **Setup guide:** [docs/setup-guide.md](docs/setup-guide.md)
- **دليل الإعداد بالعربية:** [docs/setup-guide.ar.md](docs/setup-guide.ar.md)
- **Changes:** [CHANGELOG.md](CHANGELOG.md)

## Install

- **GitHub (recommended):** Online Store → Themes → Add theme → Connect from GitHub → this repo, `main` branch.
- **Zip:** `shopify theme package` in this folder, then Online Store → Themes → Add theme → Upload zip.
- **Local preview:** `shopify theme dev --store your-store.myshopify.com`

## What's included

**Five style presets:**
- **Cutline:** white, ink and a yellow tailor's tape.
- **Workroom:** dark pages with the yellow tape.
- **Chalk:** chalk-grey pages with a white tape.
- **Olive:** white with an olive tape.
- **Redline:** white with a tailor's red tape and wider headings.

**Cutline sections**
- **Cutline header:** a white bar with the text logo in condensed capitals on a strip of measuring tape. Menu links are underlined with a strip of tape, and mega menus open with a tape that unrolls along their top edge. The language selector is included.
- **Tape hero:** a bold condensed headline beside a photo, video or two photos, with a measuring tape laid across both. Its ticks, centimetre numbers and printed words roll together.
- **Suit rail:** collections hang on wooden suit hangers from a steel rail, each with a small numbered ticket on its hook. The hangers swing into place and sway when pointed at.
- **Tape strip:** a rolling measuring tape between sections, straight or slanted, which a black tape can cross.
- **Review tickets:** real reviews on card tickets pinned with safety pins along a strip of tape.
- **Tape footer:** the newsletter on a wide measuring tape with a metal end tab, the menus, the bottom line and a closing tape.

**The product page is a tailor's ticket.**
- The photos are laid out like a cutting table: the first large, the rest two to a row.
- A measuring tape runs down the edge of the photos and slides as shoppers scroll, as if it were measuring them. On phones it runs under the photos and moves with the swipe.
- A card ticket hangs from a safety pin beside the photos, with a strip of tape down its edge, and stays in view while they scroll:
  - the collection, type and SKU, the name, the price and rating, and a cut line with scissors;
  - sizes as marks on a strip of tape, with the chosen one boxed in black;
  - stock, the buy buttons, the upsell, the delivery timeline, payment icons and WhatsApp;
  - the description and accordion rows.
- The ticket swings when a size or color is picked.

**Product cards** show the photo with a small price ticket pinned to its corner, which swings when shoppers point at the card. Sizes over the photo arrive on a strip of tape.

**Motion**
- **Rolling tape:** the measuring tapes roll slowly, with ticks, numbers and words moving together.
- **Swinging hangers:** hangers swing onto the rail and sway when pointed at.
- **Swinging tickets:** the product ticket swings when a size is picked, and price tickets swing on hover.
- **Measuring photos:** the tape beside product photos slides as the page scrolls.
- **Tape unroll:** mega menus open with a strip of tape that unrolls across their top.
- **Cut line:** scissors cut along a dashed line at the top of the window as shoppers read down the page.

**Also included:**
- **Merchandising:** the moving announcement bar, the before and after slider and the delivery timeline.
- **Upsells:** the Upsell block, Pair it with, Product add-ons, an Offer banner, Free shipping progress and the Bundle builder.
- **Customer care:** a Customer support section and the Reels video section.
- **Cart:** a cart upsell and an optional free shipping bar, in the drawer and on the cart page.
- **Shared engine:** every section from the shared engine, plus quick view, a sticky add to cart bar and frequently bought together.
- **Store tools:** predictive search, saved items, back in stock alerts and WhatsApp.
- **Egypt and Arabic:** full Arabic with right-to-left layout, and price formats for EGP.

**Technical:**
- Theme blocks everywhere, with no external libraries or remote assets.
- Bundled fonts: Archivo (one variable file from condensed to wide) and JetBrains Mono, with Changa and IBM Plex Sans Arabic for Arabic.
- Effects only run on screen and turn off for visitors who prefer reduced motion.

## Versioning

`theme_version` in `config/settings_schema.json` goes up with every change, and `shopify theme package` names the zip after it.
