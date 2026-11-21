# Cutline setup guide

Cutline is a clean white shop for menswear, with a tailor's measuring tape running through it, wooden suit hangers on a steel rail and card tickets pinned with safety pins. This guide takes you from install to a store that's ready to sell. Setting names are written as they appear in the theme editor.

## 1. Install

- **From GitHub**: go to **Online Store → Themes → Add theme → Connect from GitHub** and pick the repository and the `main` branch. Changes pushed to `main` show up automatically.
- **From a zip**: go to **Online Store → Themes → Add theme → Upload zip file**.

If a change doesn't show up on a GitHub-connected theme, open the theme card, click **View logs**, then **Actions → Reset to last commit**.

## 2. Pick a style

Go to **Customize → Theme settings → Theme styles**. You can change anything afterwards.

| Style | Look |
| --- | --- |
| Cutline | White, ink and a yellow tailor's tape |
| Workroom | Dark pages with the yellow tape |
| Chalk | Chalk-grey pages with a white tape |
| Olive | White with an olive tape |
| Redline | White with a tailor's red tape and wider headings |

## 3. Colors and the tape

**Theme settings → Colors** has six color schemes. In the Cutline style:

| Scheme | Color | Used for |
| --- | --- | --- |
| 1 | White | The page |
| 2 | Soft grey | Reviews, the FAQ and other quiet bands |
| 3 | Ink | The announcement bar |
| 4 | Stone | Free to use |
| 5 | White with tape-colored buttons | Free to use |
| 6 | The tape color | Free to use |

**Theme settings → Cutline** sets:

- **Tape**: the color of every measuring tape, the tape under sizes, the footer signup and the strip behind the text logo.
- **Ticks and text on the tape**: black by default. Keep it readable on the tape color.
- **Ticket card**: the ticket on the product page, the price tickets on cards and the review tickets.
- **Wooden hangers**, **Rail, hooks and safety pins** and **Strings**.

## 4. Fonts

**Theme settings → Typography**:

- **Heading font**: Archivo condensed (the default), Archivo or JetBrains Mono, or any font from Shopify's library. **Heading width** sets how narrow the condensed headings are.
- **Body font**: Archivo, or any library font. Small labels, prices and numbers use JetBrains Mono.
- **Arabic**: Changa for headings and IBM Plex Sans Arabic for text. They only load when a page shows Arabic.
- **Accent words**: wrap words in *asterisks*, for example `Cut to *measure*`. **Accent words in headings → On a strip of tape** sets them on a strip of tape with ticks.

## 5. Announcement bar

The announcement bar moves as a ticker in ink. Edit the messages in **Customize → Announcement bar**. **Speed** is in pixels per second, and **Mode** switches it to rotating or static.

## 6. Header

**Customize → Header** uses the **Cutline header**:

- The logo sits in the center (or at the start with **Logo position**), with the menu at the start and Search, Account and Bag written as words at the end. **Search, account and bag** can switch to icons.
- With a text logo, **Set the text logo on a strip of measuring tape** sets it in condensed capitals on a slightly tilted strip of tape.
- Menu links are underlined with a strip of tape when shoppers point at them.
- **Dropdown style → Mega menu** (the default) opens each menu item with sub-links as a white panel, one column per sub-menu. A strip of tape unrolls along its top edge as it opens, and the columns come in one after another. Add a **Mega menu image** with a caption to show a photo with a ticket pinned to it. Create the menu in **Online Store → Navigation**.
- **Show language selector on desktop** is on. It appears once you add a second language in **Settings → Languages**. On phones the language and country are in the menu drawer.

## 7. Homepage

The homepage has nine sections. Each one can be moved, hidden or removed.

### Tape hero

- A bold condensed headline, text and two buttons beside a photo, with a measuring tape laid across both. The tape's ticks, centimetre numbers and printed words roll slowly together.
- **Photo or video**: one **Image**, two images side by side (**Second image**), or a **Video** that plays muted on a loop. **Phone image** replaces the images on phones. **Photo position on computers** puts it after or before the text.
- **Height**: full screen, large, medium, **Adapt to the image or video** (the whole image shows at its own shape) or **Aspect ratio below**, from 16:9 to 2:3, with its own **Aspect ratio on phones**.
- **Measuring tape**: **Words printed on the tape** (separate them with commas, or leave empty for a plain tape), **Print the centimetre numbers on the tape**, **Tape angle** (straight, slight or steep) and **Tape speed**.

### New in

Products from a collection with the price ticket cards. Pick the collection in the section.

### Suit rail

Collections hang on wooden suit hangers from a steel rail, like a tailor's rail. The hangers swing into place when the rail comes into view, and each one sways when pointed at. A small numbered ticket hangs from each hook. On phones the rail scrolls sideways.

- Add a **Suit hanger** block for each collection. Its **Photo** and **Label** default to the collection's own, and **Link** defaults to the collection. The number of products shows beside the name.
- **Rail** switches between a steel tube, black iron and a wooden pole, and **Hang a ticket with the name from each hook** turns the tickets off.

### Tape strip

A measuring tape on its own between two sections. **Angle** lays it straight or slanted, **Cross it with a second tape** adds a black tape crossing it, and **Speed** sets how fast it rolls.

### Our way, Before and after

- **Our way** is a short statement that lights up word by word as shoppers scroll.
- **Before and after** compares two photos of the same piece, for example smart and casual. Shoppers drag the line between them.

### Review tickets

Reviews written on card tickets, pinned with safety pins along a strip of measuring tape, each at a slight angle. They sway into place when the tape comes into view.

- Paste real reviews only, one per **Review** block, with the **Stars** and the **Piece they bought**.
- Add a **Customer photo** only when the customer agreed to share it.

### Worn by you

The **Reels** section: short vertical videos from your shoots or your customers. Upload each video under **Content → Files** (9:16 works best), then add a caption and the product.

### Customer support

Lists how to reach you:

- Each **Contact option** block opens a WhatsApp chat, a phone call, an email or a link.
- WhatsApp uses the number in the block, or **Theme settings → WhatsApp** when the block is empty.

The email signup lives on the tape in the footer, so it shows on every page.

## 8. Product cards

**Theme settings → Product cards → Card layout → Price ticket** (the default) shows:

- the photo, with a small card ticket pinned to its corner showing the price (and the old price on sale items);
- the name under the photo in condensed capitals;
- color swatches and sizes. With **Where sizes show on cards → Over the photo on hover**, the sizes arrive on a strip of tape at the bottom of the photo.

The ticket swings when shoppers point at the card. Quick add, quick view, size buttons and saved items all work.

## 9. Product page

The product template has seven sections.

### 1. Product ticket

- **The photos** are laid out like a cutting table: the first one large, the rest two to a row. **Photos on computers** can also show them two to a row or one under another. Tapping a photo opens it full screen, and picking a color brings that color's photo into view. **Photo side** puts them at the start or the end, and **Photo shape** sets their shape.
- **The measuring tape** runs down the edge of the photos and slides as shoppers scroll, as if it were measuring them. On phones the photos swipe and the tape runs under them, moving with the swipe. **Measuring tape beside the photos** turns it off.
- **The ticket** hangs from a safety pin beside the photos and stays in view while they scroll (**Keep the ticket in view while the photos scroll**). It has a strip of tape down its edge. Everything to buy lives on it:
  - the collection and type, the SKU when the product has one, the name, the price and the star rating, then a cut line with scissors;
  - the buying blocks:
    - options and the **Size guide**; sizes sit as marks on a strip of tape, and the chosen one is boxed in black;
    - stock status and the buy buttons;
    - the **Upsell** ("Wear it with") and the back in stock alert;
    - save, the **Delivery timeline**, payment icons and WhatsApp;
  - the description, then the **Details** accordion rows.
- The ticket swings when a size or color is picked.
- **On phones**: the photos come first with the tape under them, then the ticket.

### 2–7. The other sections

**Wear it with** (frequently bought together), **Reviews**, **Worn by you** (videos), **You may also like**, **Recently viewed** and, at the end, **Questions and answers** with four questions to fill in.

### Size guide, Upsell and Delivery timeline

- **Size guide**:
  - The block opens a drawer with your size table.
  - Write the table as text, one row per line with cells separated by `|`, or pick a page that has your size chart.
  - Replace the example measurements with your real ones.
- **Upsell**:
  - The block suggests products under the buy buttons, as checkboxes (ticked items are added with the product), small cards or a compact list.
  - The products can be related, complementary (set in Search & Discovery) or picked by you.
- **Delivery timeline**: shows ordered, ships and delivered dates. Set the days to prepare, the delivery range, the cutoff hour and the days you don't deliver to your real times.

## 10. Cart

- **Theme settings → Cart**: after adding to the cart, open the drawer, the cart page or checkout.
- **Free shipping bar**: turn on **Show a free shipping bar in the cart** and enter **Free shipping from** in your store currency. The bar shows in the cart drawer and on the cart page. It's only a message: set the real rate in **Settings → Shipping and delivery**.
- **Cart upsells**:
  - The cart drawer suggests products under the items. Set this in **Customize → Cart drawer**.
  - The cart page suggests them under the cart. Set this in **Theme settings → Cart → Cart page**.

## 11. Collection page

**Main collection** shows the collection name, description and price ticket cards with filters. Set up filters with the **Search & Discovery** app.

## 12. Footer

The **Tape footer**:

- **Show the newsletter on a wide tape**: a wide measuring tape with ticks along both edges and a metal end tab carries the **Heading**, a line of **Text** and the email form. Signups are saved in **Customers** with the `newsletter` tag.
- **Blocks**: your brand, menus and text sit in 2 to 4 columns.
- **Bottom line**:
  - the copyright and policy links;
  - the **language selector** (with **Also show country and currency**);
  - social links;
  - payment icons.
- **Close the page with a rolling tape**: a measuring tape with printed words at the very end.

The popup and the mobile tab bar are in the footer group, turned off.

## 13. Motion

**Theme settings → Motion**:

- **Cut line**: scissors cut along a dashed line at the top of the window as shoppers read down the page.
- **Scroll reveal**: **Reveal sections on scroll**, its style and duration, and **Stagger cards and grid items**.
- **Page transitions** and **Product photo flies from the card to the product page** (in Chrome, Edge and Safari).
- Cutline's other movements have their settings in their own sections: the rolling tapes (hero, tape strip and footer), the hangers swinging onto the rail, the ticket swinging when a size is picked, the tape beside product photos, and the tape that unrolls on mega menus.
- Visitors who turn on reduced motion in their device settings see every page without movement.

## 14. Before you add photos

**Theme settings → Layout → Frames without a photo → Clothing drawings** shows a flat drawing (tee, hoodie, pants, cap, sneaker, tote or jacket) until you add photos. When a product or collection name says what it is, in English or Arabic, the drawing matches it. **Drawing color 1–4** set the four colors of the drawings.

## 15. WhatsApp, Arabic and EGP

- **Theme settings → WhatsApp**: turn on the floating button and enter your number with the country code, digits only (for example `201001234567`).
- Add Arabic in **Settings → Languages**. The theme switches to right-to-left automatically, and the tapes roll the other way. Translate products with **Translate & Adapt**.
- The currency format comes from **Settings → General → Store currency**. **Theme settings → Language and currency** can hide `.00`.

## 16. Store setup checklist

- **Menus**: `main-menu` (the header and the footer's first menu) and `footer`. Give menu items sub-links for the mega menu.
- **Photos**: add several photos per product, and a photo for each color so picking a color shows it.
- **Collections**: one per category (for example shirts, trousers, jackets and knitwear). Hang each on the Suit rail.
- **Search & Discovery**: for filters and complementary products. Complementary products feed the upsells.
- **Shipping**: set rates in **Settings → Shipping and delivery**, then match the delivery timeline and the free shipping bar to them.
- **Reviews**: install a reviews app. The stars read the `reviews.rating` metafield.

## 17. Pages to create

| Page | Template |
| --- | --- |
| About | `about`: your page content, a statement, story rows, review tickets and customer support |
| Contact | `contact` |
| Reviews | `reviews` |
| Shipping | `shipping`: the delivery areas with time and fee |
| Build your bundle | `bundle`: the Bundle builder |

## 18. Speed and accessibility

- Fonts are bundled and only the ones in use load. Images are sized responsively and lazy loaded.
- Effects only run while on screen. Visitors who turn on reduced motion see the tapes still and the tickets and hangers without swinging.
- The menu, search, drawers, the photos, the ticket and the accordion rows work with the keyboard and screen readers. Screen readers hear a tape's words once.

## 19. Upsells and bundles

Five upsell types are included. Add the first four as blocks on the product page (**Customize → Products → Add block → Upsells**), and the Bundle builder as a section on any page.

- **Pair it with**: products that go with this one, each with its own add button, so they go to the cart on their own.
  - **Style**: rows, a spotlight box, a slider of cards, or rows with a Quick view button (best for products with many options).
  - **Products**: related (chosen by Shopify), complementary (set in the Search & Discovery app) or picked by you.
  - **Note under each product**: a short line, such as a real discount you set up in **Discounts**. Leave it empty if there is none.
- **Product add-ons**: extras that go to the cart together with this product when ticked, shown as checkbox rows, tiles that show a check, or cards with a switch. **Badge on each add-on** adds a short label. Use it only for something true.
- **Offer banner**: a small banner with an image or icon, a heading and a line of text, in a dashed, filled or outlined frame. It can link to a page. Set up the offer itself in **Discounts** first.
- **Free shipping progress**: shows how far the cart is from free shipping, with a "You" marker on the bar, and updates when something is added. Enter **Free shipping from** in your store currency, matching **Settings → Shipping and delivery**. Left empty, it uses **Theme settings → Cart → Free shipping from**.
- **Bundle builder** (a section): shoppers fill a set number of slots and add the whole bundle to the cart at once.
  - Add a **Tab** block for each collection, or pick one **Collection** for a single list.
  - **Pieces in a bundle** sets the number of slots, from 2 to 8. **Let shoppers add the bundle before it's full** allows smaller bundles.
  - The bundle doesn't change prices by itself. For a bundle discount, create an automatic discount in **Discounts** (for example an amount off when buying 3 items from these collections) and describe it in **Offer line**.
  - To make a bundle page, go to **Online Store → Pages → Add page** and pick the **bundle** template.

Products already in the cart are left out of the suggestions, and sold out products are not shown.

**In a new store** Shopify has no suggestions yet, so these upsells, Frequently bought together, the product recommendations and the cart suggestions show other products from the same collection, or from the whole store, until it does. Products you pick in a block are always shown first. Frequently bought together uses **Heading before Shopify has suggestions** meanwhile, so it doesn't claim the products are bought together.
