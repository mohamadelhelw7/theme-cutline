# Changelog

## 1.0.3
- New: Theme settings → Store name → Store name on the site. The header, footer and menus show it instead of the name in Shopify settings (it starts as Cutline). The password page still shows the name in Shopify settings.

## 1.0.2
- **Fixed: ticked add-ons were not added to the cart.** The add-ons offered under Add to cart (upsell checkboxes) were skipped when Add to cart was pressed, so only the product went into the cart. They are now added with it.

## 1.0.1
- **Fixed: every add to cart was recorded twice** in Meta (and Google Ads). Shopify's pixels count a product form submit as an add to cart and count the cart request too, and Add to cart submitted its form before sending the request. Add to cart, the sticky bar and quick add now add straight from the click, without submitting the form, so each add is recorded once. Pressing Enter in the quantity box still adds once.

## 1.0.0
- First release of Cutline, a menswear theme built around a tailor's measuring tape: white pages, condensed capitals, a yellow tape, wooden suit hangers and card tickets pinned with safety pins.
- New sections:
  - Cutline header, with the text logo on a strip of tape, tape underlines on menu links and mega menus that open with a tape unrolling along the top.
  - Tape hero, with a measuring tape laid across the headline and photo. The tape's ticks, numbers and printed words roll together.
  - Suit rail, where collections hang on wooden suit hangers from a steel rail, with a numbered ticket on each hook.
  - Tape strip, a rolling measuring tape between sections that a black tape can cross.
  - Review tickets, with reviews on card tickets pinned along a tape.
  - Tape footer, with the signup on a wide tape with a metal end tab.
- Product page: photos on a cutting-table grid with a measuring tape down their edge that slides as shoppers scroll, and a card ticket on a safety pin that holds every buying block. Sizes sit as marks on a strip of tape, and the ticket swings when one is picked.
- Price ticket cards: a small ticket with the price is pinned to the photo's corner, and sizes over the photo arrive on a strip of tape.
- Cut line: scissors cut along a dashed line at the top of the window as shoppers read.
- Theme settings → Cutline sets the tape, the ticks and text on it, the ticket card, the wooden hangers, the rail and pins, and the strings.
- Five presets: Cutline, Workroom, Chalk, Olive and Redline.
- Clothing drawings for products without photos, in four drawing colors you can change.
- Included by default:
  - Header: moving announcement bar, mega menu and language selector.
  - Homepage: a hero that takes a video or one or two images, and adapts to the image or a chosen ratio. Plus email signup (in the footer), reviews, customer support and customer videos.
  - Product page: star rating, accordion rows, stock status, upsell, delivery timeline, reviews, size guide, and FAQs at the end.
  - Footer: payment icons and language selector.
  - Cart: a cart upsell and an optional free shipping bar, in the drawer and on the cart page.
  - Upsells: Upsell, Pair it with, Product add-ons, Offer banner, Free shipping progress and the Bundle builder, with stand-in products from the same collection until Shopify has suggestions.
- Full Arabic with right-to-left layout, using Changa and IBM Plex Sans Arabic.
