# Themes

A theme is a folder of Liquid templates, JSON templates, sections, snippets, settings, locale files and assets, in the common storefront theme layout:

```
assets/  blocks/  config/  layout/  locales/  sections/  snippets/  templates/
```

OpenSale runs it with its own engine, built on [LiquidJS](https://liquidjs.com) with the storefront tags, filters and objects added. The only file a theme must have is `layout/theme.liquid`.

## How a page is rendered

1. The request path picks a template: `/` → `index`, `/products/<handle>` → `product`, `/collections/<handle>` → `collection`, `/pages/<handle>` → `page`, `/blogs/<blog>` → `blog`, `/blogs/<blog>/<article>` → `article`, `/search` → `search`, `/cart` → `cart`, `/gift_cards/<code>` → `gift_card` with a card from the store ([store.md](store.md#gift_cards)), `/password` → `password` (in `layout/password.liquid` unless the template names another layout, as a storefront shows it while the shop is closed with a password; sending its form goes to the home page), anything unknown → `404`. A record's `template_suffix`, or `?view=<suffix>`, picks an alternate such as `templates/product.special.json`.
2. A JSON template lists sections and their order; each section is a file in `sections/` with a `{% schema %}`. A Liquid template is rendered directly.
3. The result is placed into the layout at `{{ content_for_layout }}`. Section groups (`sections/header-group.json` and the like) are rendered where the layout says `{% sections 'header-group' %}`.
4. Objects such as `shop`, `product`, `collection`, `cart`, `settings` and `request` come from the store folder ([store.md](store.md)) and the visitor's session.

The storefront also answers the endpoints theme JavaScript expects: `/cart.js`, `/cart/add.js`, `/cart/change.js`, `/cart/update.js`, `/cart/clear.js`, `/products/<handle>.js`, `/search/suggest.json`, `/recommendations/products.json`, `/localization`, and section rendering through `?sections=` and `?section_id=`.

In a shop with more than one language, the same pages and endpoints answer under a prefix such as `/fr/…`, and every address the engine builds carries it. See [localisation.md](localisation.md).

### Theme blocks and `closest`

`{% content_for 'blocks' %}` renders the blocks stored for the section or block it is in; `{% content_for 'block', type: '…', id: '…' %}` renders one static block. Any other argument of a static block, such as `variant: 'mobile'`, is a variable inside that block, not a setting.

`closest.product`, `closest.collection`, `closest.article`, `closest.blog` and `closest.page` hold the resource of that type nearest to the code reading it. Starting from the template's own resource (the product on a product page, and so on), each section and block narrows it in turn: first an argument such as `closest.product: product` on the `content_for` that placed it, then the file's own setting of that type (`"type": "product"`). The nearest one wins; `closest.product: null` clears it. Approximated: the platform's reference lists these sources but not their order, so the order above is the engine's; `closest.metaobject.<type>` is filled only from `metaobject` settings and `closest.metaobject.<type>` arguments, since no page here is a metaobject page.

A setting value, stored or the schema default, may refer to a dynamic source: `{{ closest.product.title }}`, `<h1>{{ product.title }}</h1>`, `{{ product.metafields.custom.care }}`, `{{ settings.color_palette.foreground }}`. References are read when the setting is, against the page objects of the section or block the setting belongs to, so `closest` is that block's. A value that is one reference and nothing else keeps the type of what it names: a `product` setting gets the product, an `image_picker` the image, a `color` the colour. Text settings print each reference. A reference that names nothing reads as empty, never as the braces; one that does not parse also reads as empty and is logged as a warning. `liquid` settings are rendered as Liquid, and `html` settings are shown as written. Approximated: the platform accepts only certain metafield types per setting type and rejects any other Liquid; the engine reads any reference, and filters in it run.

### The cart

Carts are per browser and held in memory while the server runs. `/discount/<code>` and `?discount=<code>` remember a code on the cart's attributes, but there are no discounts, so the cart shows list prices. `/checkout` is a placeholder page listing the cart: checkout is not part of a theme.

### Customer account pages

`/account/login`, `/account/recover`, `/account/register`, `/account/reset/<id>/<token>` and `/account/activate/<id>/<token>` render the theme's `customers/login`, `customers/register`, `customers/reset_password` and `customers/activate_account` templates. With no signed-in customer, `/account` and `/account/addresses` show the sign-in template. In `opensale dev`, an account page the theme has no template for, as in themes built for platform-run customer accounts, shows a list of the store's sample customers to sign in as instead ([cli.md](cli.md#previewing-account-pages)); a program that embeds the engine gets the 404 page there. Forms render, but there is no customer system behind them.

To see the signed-in pages, give the store sample `customers` ([store.md](store.md#customers)); the bundled sample store and `opensale demo` both have one. `opensale dev` then lets a sample customer sign in at `/account/login` with any password or by picking one at `/__opensale/customers`, or signs every browser in as one with `--customer <email>` ([cli.md](cli.md#dev)). Tests set the customer and the cart in one request ([testing.md](testing.md)). `/account` renders `customers/account`, `/account/orders/<id>` (or the order number, as `/account/orders/1002`) renders `customers/order`, and `/account/addresses` renders `customers/addresses`, with `customer`, `order`, `line_item`, `address` and `fulfillment` filled from the store. Address, register and recover forms go back to where they came from and change nothing; `/account/logout` signs out.

What the sample data approximates:

- An order has one tax rate on its whole amount (`tax_lines` has one entry), and line items carry no tax lines of their own.
- Discounts on an order are order-wide: a percentage or fixed amount shared over the lines by their price, or free shipping. No discounts on chosen products or collections, and no automatic discounts beyond what is written.
- `fulfillment_status` is worked out from the shipments unless given: units refunded before they were sent no longer count as owed. `fulfillment.fulfillment_line_items` lists the lines a shipment names. There are no returns, exchanges, duties, selling plans or pickup.
- `order.transactions` is one sale for the total (or none for a pending order) and one refund per refund. Payment details beyond the method's name are empty.
- `customer.payment_methods`, `store_credit_account` and company (B2B) fields are empty.

## Search and filters

`/search` fills `search`, and `/search/suggest` and `/search/suggest.json` fill `predictive_search`, from one search engine, tuned by `search` in `store.json` ([store.md](store.md#search)). The objects keep their usual names: `search.performed`, `search.terms`, `search.results`, `search.results_count`, `search.types`, `search.sort_by`, `search.sort_options`, `search.filters`, and `predictive_search.resources.products`, `.collections`, `.pages`, `.articles` and `.queries`. `type`, `sort_by`, `resources[type]` and `resources[limit]` mean what they did.

**What a search finds.** Every word must match, in any field; a word in double quotes must stand with its neighbours in that order. `title:`, `vendor:`, `product_type:` (or `type:`), `tag:`, `sku:` and `body:` limit a word to one field. A word matches:

- itself, without regard to capital letters or accents;
- another form of it, such as "candles" for "candle" and "glazing" for "glazed", **in English only** (the language the page is shown in). Other languages match whole words;
- with typing mistakes, only when the word itself is nowhere in the catalogue: one wrong, missing, extra or swapped letter in words of four to seven letters, two from eight. Words of three letters or fewer, and words with digits such as SKUs, must be exact;
- the start of a longer word: the last word while typing a suggestion, and any word of three letters or more on the search page, below whole words;
- inside a longer word, as "glaze" in "unglazed", as the weakest match;
- a synonym from `store.json`, both ways, phrases included, a little below the word itself.

**What counts most.** A product is searched by its title, SKUs, vendor, type, tags, variant titles and option values, the custom fields listed in `search.fields`, and its description (the first 1,000 characters). A word in the title counts most, then a SKU, then vendor, type and tags, then variant titles, custom fields, and last the description. A title equal to the whole search, or holding all of it in order, counts extra. Articles are searched by title, tags, excerpt and content; pages and collections by title and text. Results are ordered by that score, then products in stock before sold-out ones, then catalogue order. A rule in `search.rules` for the exact words puts chosen products first and leaves others out; it applies to `search.results` and to suggestions.

**Filters** reach themes as `collection.filters` and `search.filters`, through the usual URL parameters, whose meanings have not changed:

| Parameter | Filter |
|---|---|
| `filter.v.availability` | `1` in stock, `0` sold out |
| `filter.v.price.gte`, `filter.v.price.lte` | Price from and to, in whole units of the shop's currency (`15` is 15.00). The filter's `min_value.value`, `max_value.value` and `range_max` are in cents and its labels in the shop's money format. |
| `filter.p.vendor`, `filter.p.product_type` | Vendor, type |
| `filter.p.tag` | A tag, written in full, as `colour_Red`. Tag filters gathered by how tags start share this parameter: their values are still the whole tag, and only the `label` leaves the start off (Red). A value group's name, as `Blue`, is a value of its own and belongs to its filter only. |
| `filter.v.option.<name>` | An option, its name in lower case with `_` for spaces, as `filter.v.option.colour` |
| `filter.p.m.<namespace>.<key>` | A product custom field. Yes/no fields have the values `true` and `false`, labelled Yes and No. |

Values of one filter are alternatives; different filters must all hold, and the variant filters (availability, price, options) must hold on the same variant. A value's `count` is how many products would be listed if it were chosen as well, given every other filter already chosen. A grouped value has the group's name as its `value` and `label`. When any group of a filter has a colour, the filter's `presentation` is `swatch` and each such value has `swatch.color`, a colour object that prints as `#rrggbb` and has `.red`, `.green`, `.blue` and `.rgb`; `swatch.image` is always `nil`. Each value also has `url_to_add` and `url_to_remove`, and each filter `url_to_remove`, which keep the other parameters and go back to the first page.

What is not done: filters on variant custom fields (`filter.v.m.*`), yes/no fields as a `boolean` filter, swatch images, synonyms that work one way only or per language, rules for words other than the exact search, suggested searches in `predictive_search.resources.queries` (always empty), and stemming for any language but English. Harbor does not draw filters; Maren does. The index lives in the server's memory and is built again, on the first search after, whenever the catalogue changes.

## What is and is not supported

The measured answer is [compat/COMPATIBILITY.md](../compat/COMPATIBILITY.md), regenerated by `npm run compat`. It lists every tag, filter, object and object property the engine recognises against the published reference for the theme format, and names the ones it lacks. Being listed means the engine recognises the name, not that its output is identical to another platform's.

The report records the commit of the reference data it was measured against, so the same code always gives the same report. `npm run compat -- --latest` moves it to the newest reference.

Objects are counted from one sample of each, built by `scripts/compat.ts` from the example theme and catalogue. An object the engine builds but that sample does not reach is listed as missing. Missing objects are listed in the reference's order, not ranked by how often themes use them. For real themes, see [Sweeping real themes](#sweeping-real-themes).

For one particular theme, [`opensale check`](#theme-check) is the quicker answer.

Known gaps:

- **App blocks and app embeds** have nothing behind them and render nothing. The compatibility report lists each one with the app it came from, and each app block a page tries to show is logged as a warning.
- **Features outside the theme**: checkout, checkout extensions, accelerated wallet buttons, platform-run customer accounts, and scripts injected for analytics or consent are not part of a theme and are not here.
- **Images** are resized ([Images](#images)), but `crop: 'region'` with its `crop_left`, `crop_top`, `crop_width` and `crop_height`, the `quality` parameter and focal points are not: a region crop is answered as if no crop were asked for.
- **3D model media**, **selling plans**, **markets and multiple currencies** and **article comments** are not implemented. Video *settings* resolve to a video object; products have no video media.
- **`shop.features`, `shop.checkout` and form field defaults** are absent and read as empty.
- **A theme that prints an object where an address is expected** gets `[object Object]`. The engine does not guess a URL for it.
- **Themes that assume no port in the address**: some theme scripts rebuild addresses from the hostname alone, which breaks in-page requests on `127.0.0.1:9292`.
- **Licence checks**: some commercial themes verify a licence with their vendor or disable features elsewhere. OpenSale does not interfere with that.

**Platform scripts.** `shopify_asset_url` points at `/__opensale/global/<name>`, and OpenSale answers there with code of its own, never the platform's files. `qrcode.js` (as in `'vendor/qrcode.js' | shopify_asset_url`, which gift card pages load) gets an independent QR code encoder: `new QRCode(element, { text, width, height, colorDark, colorLight, correctLevel, imageAltText })` draws the code into `element` as an image with `imageAltText` as its alt text, `QRCode.CorrectLevel` has `L`, `M`, `Q` and `H` (default `H`), and `makeCode(text)` and `clear()` redraw and empty it. Any other script there gets small helpers such as `Shopify.formatMoney` and `Shopify.CountryProvinceSelector`; a stylesheet there is empty.

**Stock in themes.** `variant.inventory_quantity` is what is left to sell: `inventory_quantity` less `inventory_reserved` from `store.json`. It can be below zero for a variant that keeps selling when sold out. `variant.inventory_policy` is `continue` for such a variant and `deny` otherwise, `variant.available` is whether it can be bought now, and `variant.incoming` is true when `inventory_incoming` is above zero. A variant whose stock is not counted always reads as available.

You are responsible for having the right to use a theme you preview. See the [note on themes](../README.md#your-themes).

### Metafields and metaobjects

A metafield takes its type from its definition in `metafield_definitions` ([store.md](store.md#metafields)). `{{ product.metafields.custom.care }}` prints the value, `.type` gives the type, and `.value` gives the value in a form Liquid can work with:

| Type | `.value` |
|---|---|
| Text, numbers, true or false, colour, web address, JSON | The value itself |
| `date`, `date_time` | A date the `date` filter accepts |
| `money` | Prints and compares as the amount in the smallest unit, so `{{ m.value \| money }}` works; also `.amount` and `.currency_code` |
| `rating` | `.value`, `.scale_min`, `.scale_max` |
| `rich_text_field` | The tree; `{{ m \| metafield_tag }}` writes it as HTML |
| `file_reference` | An image object for an image, which `image_url` and `image_tag` accept; a file object with `url` for anything else |
| `product_reference`, `variant_reference`, `collection_reference`, `page_reference` | The product, variant, collection or page |
| `metaobject_reference` | The entry |
| `list.<type>` | An array of the above |

A reference to something that has since been deleted reads as empty, and is left out of a list. Printing a reference without `.value` gives the stored handle. Customers have `customer.metafields`; `order.metafields` is always empty.

Custom content is read through `metaobjects` (also `shop.metaobjects`):

```liquid
{{ metaobjects.testimonial.ada.author }}
{% for entry in metaobjects.testimonial.values %}
  {{ entry.author }}: {{ entry.stars.value }} ({{ entry.system.handle }})
{% endfor %}
```

An entry's fields behave like metafields: `entry.<field>` prints the value, `entry.<field>.value` gives the typed value. `entry.system` has `handle`, `type` and `id`. `values_count` gives the number of entries. Entries have no pages of their own, so `entry.system.url` is empty.

## Images

`image_url`, `img_url` and its relatives, `asset_img_url` and the `srcset` that `image_tag` writes all produce addresses such as `/files/mug.jpg?width=600`, and the server answers them with the picture at that size. Made pictures are kept in a folder under the system's temporary folder and reused.

| Parameter | What it does |
|---|---|
| `width`, `height` | One of them: the picture at that width or height, in its own shape. Both: the largest size of its own shape that fits inside them. |
| `crop` | With both sizes: the picture is cut to exactly that shape, keeping its `center`, `top`, `bottom`, `left` or `right`. |
| `pad_color` | With both sizes and no crop: the whole picture inside that shape, with this colour around it (three or six hex digits). |
| `format` | `jpg`, `pjpg` (progressive), `png`, `webp` or `avif`. Transparent parts become white in a JPEG, or `pad_color` when one is given. |

- **Never larger than the original.** A width past the original's gives the original's size. A crop larger than the original is cut to the same shape at the largest size the original allows.
- **Widths are rounded up to a list.** A picture is made at one of 37 widths between 16 and 5760 pixels, the next one at or above what was asked for, so `width=610` and `width=660` are the same picture, 660 wide. The widths themes usually ask for (100, 160, 240, 300, 352, 450, 600, 832, 900, 1200, 1600, 1920 and others) are on the list as they are. No side is ever longer than 5760.
- **The format follows the browser** when the address names none: AVIF or WebP for a browser whose `Accept` header takes it, when that comes out lighter than the original's own kind, which is what every other browser gets. Such an answer carries `Vary: Accept`. At its own size, a picture that is already lighter than anything made from it is sent as it is.
- **The camera's orientation is applied**, and everything else the camera wrote into the file (place, time, device) is left out. Colours are converted to sRGB.
- **Left as they are:** SVG (never drawn as pixels, whatever its file name says), moving GIF and WebP, files over 25 MB or 50 million pixels, and anything that is not a JPEG, PNG, GIF, WebP or AVIF. A file at another site (`files_fallback`, or an absolute address in the catalogue) is not fetched: its address is written as before and whatever serves it decides.
- **`image.width`, `image.height` and `image.aspect_ratio` are the picture's real size**, read from the start of the file, so the `width` and `height` that `image_tag` writes keep the page from jumping while pictures load. A size written in the catalogue wins. A file whose size cannot be read is taken as 1000 by 1000.

An address without any of these parameters gets the file exactly as it was uploaded. In `opensale dev`, a picture the store does not have is answered with a placeholder of the size asked for, marked `x-opensale-placeholder: 1` ([cli.md](cli.md#pictures-the-store-does-not-have)).

Resizing uses the optional `sharp` package. When it is not installed, or `OPENSALE_IMAGES=off` is set, every picture is sent at its original size. `OPENSALE_IMAGE_CACHE_MB` (default 512) caps the folder of made pictures; `OPENSALE_IMAGE_WORKERS` sets how many are made at once.

## Theme check

```sh
opensale check examples/theme
```

```
52 files checked, 0 issues
```

It parses every Liquid file in `layout`, `templates`, `sections`, `snippets` and `blocks`, every section's `{% schema %}`, every JSON template and section group, and `config/settings_data.json`. It reports, with one line on what to do about each:

| Kind | What it finds |
|---|---|
| `error` | Tags and filters the engine does not know, Liquid syntax errors, and schema, template or settings JSON that does not parse. |
| `missing-layout` | No `layout/theme.liquid`. |
| `missing-section` | A JSON template or section group that uses a section type with no file in `sections/`, and `{% section 'x' %}` or `{% sections 'x' %}` naming a section or group the theme lacks. |
| `missing-snippet` | `{% render 'x' %}` or `{% include 'x' %}`, in a tag or inside `{% liquid %}`, naming a snippet the theme lacks. |
| `translation` | A text asked for by a literal name, `{{ 'cart.title' \| t }}`, that the default language file (`locales/*.default.json`) does not have. Shoppers see "Translation missing: en.cart.title" in its place. Listed once per file and name. A name given a `default:`, a name held in a variable, and a theme with no default language file are left out. |
| `object` | A top-level object the theme reads that the engine does not provide, such as `checkout` or `app`. It reads as empty on the page. |
| `app-block` | A block in a JSON template or section group whose type is an app block (`shopify://apps/<app>/blocks/<block>/…`), with the app and block names. Switched-off blocks are left out. |
| `app-embed` | An app embed switched on in `config/settings_data.json`, with the app and block names. |
| `strict` | A tag or output a strict Liquid parser refuses, though it runs here. `--fix` rewrites those with one certain meaning. See [strict-liquid.md](strict-liquid.md). |

A theme with problems looks like this, and the command exits with status 1:

```
layout/theme.liquid
  undefined filter: frobnicate, file:/path/to/theme/layout/theme.liquid, line:1, col:1
  what to do: Fix or remove the line it names. Until then that part of the page shows an error in place of its output.
templates/index.json
  section "a" uses type "gone", which has no sections/gone.liquid
  what to do: Add sections/gone.liquid, or remove it from this file. Shoppers see nothing in its place.
snippets/card.liquid
  line 3 reads "app", an object the engine does not provide
  what to do: It reads as empty here. Remove it, or show the same thing with a theme setting or a custom field.

3 files checked, 3 issues
```

`checkTheme(dir)` from the package returns the same findings with `kind` and `fix`, without the `strict` ones unless it is called as `checkTheme(dir, { strict: true })`.

A theme can switch the `object` and `translation` checks off where it means what it wrote. The comments many themes already carry are honoured: `{% # theme-check-disable UndefinedObject %}` (or `TranslationKeyExists`) until the matching `theme-check-enable` or the end of the file, and `theme-check-disable-next-line` for one line. Without a name the comment covers both. The page is not changed by them: the object still reads as empty, and the text is still missing.

What it cannot see, because it reads files without rendering them:

- The check stops at the first parse problem in each file, so fix and run it again.
- A snippet or section named by a variable (`{% render name %}`) is not checked.
- Objects are checked by their top-level name only: a missing property such as `shop.features` is not reported. A name counts as provided when the engine has it on some page, when any file in the theme assigns or captures it, or when any `render` or `include` passes it by that name, so a snippet that reads a variable nobody passes is only reported if no other file uses the name either. Variables in the arguments of `{% section %}`, `{% sections %}`, `{% layout %}` and `{% content_for %}` are not checked, and when `config/settings_data.json` does not parse, objects are not checked at all.
- Theme blocks (`blocks/*.liquid`) that a template names but the theme lacks are not reported.
- Snippets an app copied into the theme are ordinary snippets to the check: they parse, and whatever app data they read shows up as objects the engine does not provide.

## Developing a theme with `opensale dev`

For work on a theme's files in your own editor:

```sh
opensale dev path/to/theme --store path/to/store
```

```
  OpenSale  http://127.0.0.1:9292
  theme     /path/to/theme
  store     /path/to/store
```

- `--store` names a folder holding `store.json` and `files/`. `examples/store` is one; the format is in [store.md](store.md). Without it, `./store` is used if it holds a `store.json`, otherwise the sample store that ships with OpenSale.
- The browser reloads when a file in the theme or the store folder changes. `--no-live-reload` turns that off.
- There is no checkout: `/checkout` is a placeholder. Carts are per browser and held in memory.

### Reading errors

A Liquid error does not take the page down. The part that failed is replaced by a red box or a line naming the file and the message, and the rest of the page renders. The same line is printed in the terminal beside the request:

```
GET / 200 12ms
  ! layout/theme.liquid:1: tag "unknowntag" not found
```

Things that fail quietly, and are worth knowing when output is missing:

- An object the engine does not have renders as nothing.
- A filter the engine does not have passes its input through unchanged when rendering. `opensale check` is what reports it.
- A missing translation prints a "Translation missing" notice where the text should be. Add the key to the theme's locale file.

### Limits a theme runs inside

A page may render for 15 seconds, run 500,000 loop iterations per file, nest `render` and `include` 100 deep, and print 20 million characters per file. Past a limit the page stops with an error box naming the limit. A snippet that renders itself hits the nesting limit at once; it no longer takes the server down.

Values passed into a translation with `t:` are escaped for you. If your theme escapes them first (`{{ 'key' | t: name: value | escape }}` is fine; `t: name: value_already_escaped` is not), you will see doubled entities such as `&amp;amp;`: remove your own escaping.

A theme can only read files inside its own folder. `inline_asset_content`, `render`, `include` and `section` treat any name that points outside it as missing.

### A workable routine

1. `opensale check` the theme and clear what it reports.
2. `opensale dev` it with a catalogue that resembles the real one, and click through each page type: home, product, collection, cart, search, a page, a blog post, the 404 page.
3. Watch the terminal for `!` lines and the browser console for failed requests.
4. Test checkout and real customer accounts wherever the theme will run: they are not part of the engine. The account templates can be previewed here with sample customers.

To check several themes in one go, `npm run sweep -- --store <store-dir> <theme-dir>...` checks and renders each across every page type, in normal and editor mode, and lists failures and suspect output (`[object Object]`, `NaN`). `--locale <code>` renders each page a second time in that language and lists links that lost their language prefix. It does not cover metaobject templates.

## Sweeping real themes

`npm run sweep:themes` renders every template of every theme in a theme cache outside this repository against `examples/store`, as a visitor and in design mode, and writes [compat/themes.md](../compat/themes.md): per theme, templates rendered, failing renders, distinct errors, content checks, console errors, unknown tags, filters and objects, and render time. It holds names and counts only, never theme code.

A render without errors can still be the wrong page, so each theme also gets content checks (`scripts/visual-check.ts`): the product page must have one template section holding the product's title, its price and a form adding it to the cart; the collection page must link its products; the password page must have its form; the gift card page must show the card's code and balance; and no page may print Liquid as text, a `{{` or `{%` left outside scripts, styles, inert templates, code and comments (a money format's `{{amount}}` in an attribute is allowed). When Chrome or Chromium is installed (or `OPENSALE_CHROME` names one), the main pages are also loaded in a headless browser and uncaught exceptions and `console.error` calls are counted (`scripts/browser.ts`, no browser package needed). Scripts a theme loads from other sites are fetched live, so that count can change on its own. `-- --no-browser` skips the browser.

- The cache is `~/.cache/opensale-themes/<name>/`, or the folder in `OPENSALE_THEMES_DIR`. It must be outside the repository; the scripts refuse a folder inside it.
- `npm run themes:fetch` downloads the free reference themes their maker publishes on GitHub (the latest release, or the default branch when there is none) and keeps only the theme folders.
- Any other theme you have the right to use can be dropped into the cache by hand, as a folder holding `layout/theme.liquid`, or copied with `npm run themes:fetch -- --from <dir> --as <name>`.
- `npm run sweep:themes -- <name>...` sweeps only those. Their rows and details in `compat/themes.md` are replaced, the other themes' rows are kept, and a line under "Generated" names the rows a partial sweep updated and when. Run it with no names to regenerate the whole report.

The latest sweep, of the 24 free themes from the largest Liquid theme store and a local copy of one of them: 25 themes, every template rendered (gift card and password pages included), 627 pages and 4,758 renders, 0 Liquid errors, all 10 content checks passed in every theme, and 1 browser console error, from a theme whose own home page places two sections that each declare the same script variable at the top level. The gift card pages of the 16.x family draw their QR codes with OpenSale's own encoder (see [Platform scripts](#what-is-and-is-not-supported)).

Themes are never committed: they stay in the cache, and `.gitignore` keeps theme folders and archives out of the repository.

## The Maison theme

`examples/themes/maison` is a third theme with the same sections, settings and templates as Maren, in a lighter look: thin uppercase headings with serif accent words, pill buttons, a see-through header over a full-width hero, a mosaic of collection tiles and a two-across product gallery. A shop can move between the two without losing a section type, apart from the three Maren renamed (`collection-cards`, `page-cards`, `title-banner` are `collection-carousel`, `page-carousel`, `page-banner` here) and the colour scheme names.

```sh
opensale dev examples/themes/maison --store examples/store
```

## The Maren theme

`examples/themes/maren` is a larger theme that ships with OpenSale under its licence. It is written from scratch for this engine: plain CSS, one small script, no build step and no requests to other sites.

```sh
opensale dev examples/themes/maren --store examples/store
opensale check examples/themes/maren
```

What it looks like: a workshop catalogue. Serif headings in sentence case beside a plain sans for everything else, warm paper with a deep pine green and one clay accent, soft-cornered buttons, pictures on a quiet mat with a caption under them, and hairlines instead of shadows.

### Its design system

Every section follows the same few rules, so a change to a theme setting moves the whole shop together.

- **Type.** Headings use a serif from the reader's own device (Iowan Old Style, Palatino, then Georgia) at weight 400, in sentence case, with tracking of -0.01em. Text uses the system sans at 15px with a line height of 1.6. The scale is fluid: hero 40 to 80px, then 34 to 60, 28 to 42, 22 to 28 and 19px, with labels at 13px in semibold. A word the merchant marks with italics in a heading is not set in italics: it takes the accent colour (or an underline, or true italics, by a theme setting). A short label above a heading is small, muted and led by a 20px rule.
- **Space.** Steps of 4px: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96 and 112. Sections are 112px apart on wide screens and about half of that on phones. The page gutter runs from 20 to 56px.
- **Grid.** Twelve columns inside a page of at most 1440px with a 24px gap. Product grids use two columns on phones and three or four above; collection tiles span four, six, eight or twelve columns.
- **Colour.** Six schemes, each with a background, text, a button pair and an accent pair: paper, stone, sage and clay are light; pine and night are dark. Muted text is the text colour mixed 70% into the background, lines 16%, soft fills 5%. Every pairing in every scheme measures at least 4.5 to 1.
- **Shape.** Pictures and cards have 4px corners, buttons and fields 6px. No shadows anywhere; depth comes from tone and from a dimmed page behind drawers.
- **Components.** Buttons are 44 or 52px high by a theme setting, filled or outlined, never capitals. Fields are filled with a soft tone and gain a border on focus. Tick boxes are small squares. Drawers float 12px inside the window with rounded corners, quick view is a centred window, and both become full-width sheets on phones. Product cards put the name on the left and the price on the right under a 4 by 5 picture, with a full-width Quick add bar on hover. Collection tiles are numbered and captioned below the picture, never over it.
- **Motion.** One easing curve, 0.2 to 0.35s for controls and 0.8s for sections arriving, all switched off for readers who ask for less motion.

What is in it:

- **Header and footer groups.** An announcement bar that shows one message at a time with arrows to step through the rest, a header with the menu on the left, the logo in the middle and search, region, account, wishlist and bag as words on the right (icons on phones), which can sit see-through over the first section of the home page, a menu with wide panels and a promotion picture, a search field that suggests products, collections, pages and articles as the shopper types, a newsletter block, a row of selling points and a footer with link columns and the shop's name set large.
- **Shopping.** A collection page with filters in a column beside the grid (a drawer on small screens, or always, by a setting), a toolbar with the count and sorting, chips for the filters in use, numbered pages or a Load more button, and promotion tiles inside the grid. A product page with one large picture, a rail of thumbnails and a buy panel that stays in view (two-across and stacked galleries are settings), boxed options or colour swatches, a stock message, a quantity stepper, folding rows, sharing and an add bar on phones. Quick view from any product card. A cart drawer and a cart page, each with a free delivery bar, an order note and suggested products.
- **A wishlist without accounts.** A heart on cards and on the product page keeps a list in the shopper's own browser. The wishlist page draws its cards from each product's `/products/<handle>.js`, and its share button makes a link with the product handles in it. It opens at `/search?view=wishlist` unless the merchant picks a page that uses the `page.wishlist` template.
- **Content sections.** Hero with slides (words beside the picture, or over it), wide picture or video, statement, collection tiles, moving text, selling points, editorial, picture with text (with an optional contact prompt), half and half with points, content block, shop the pictures, get the look, shop by style, detail cards, visit us, location, values list, trade pitch, help centre, questions in groups, page navigation, title banner, page cards, logos, testimonials, countdown, latest articles, customer gallery, custom Liquid, contact form, featured product, product highlight, product carousel and collection cards.
- **Alternate templates**, each filled in: `page.contact`, `page.faq`, `page.category`, `page.landing`, `page.wishlist`, `product.gift-card` and `product.trade`. Try one on any page or product with `?view=`, for example `/pages/about?view=landing`.
- **A gift card page**, `templates/gift_card.liquid`, at `/gift_cards/TIDE7K2M9QXR4F8B` with the sample store's card.

Theme settings cover six colour schemes, fonts and heading style, page width and spacing, corner shapes, product cards, badges, swatches, the wishlist, the cart, search and motion.

It is built to be quick: one stylesheet under 60 KB and one deferred script of about 35 KB before compression, every picture with its size and a `srcset`, only the first hero picture loaded eagerly, and script for a section running only where that section is on the page. `test/maren-theme.test.ts` holds it to those sizes and renders every template.

What it does not do, because the engine does not offer it yet: ways to pay are not listed for themes, so the footer shows no payment icons; unit prices are never set.
