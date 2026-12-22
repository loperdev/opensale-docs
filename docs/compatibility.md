# Compatibility

OpenSale measures compatibility in two ways, and publishes both:

- **Coverage of the theme format**: which tags, filters, objects and properties the engine has, against the published reference for Liquid storefront themes. The report is [compat/COMPATIBILITY.md](../compat/COMPATIBILITY.md).
- **Real themes**: the free themes from the largest Liquid theme store, rendered page by page and checked for content. The report is [compat/themes.md](../compat/themes.md).

Neither claims that a page is identical, byte for byte, to the same page on another platform. They show what renders, what is on the page, and what is missing.

## Coverage of the theme format

`npm run compat` compares the engine with the published reference data, leaving out anything marked deprecated there, and records the commit of the reference it used, so the same code always gives the same report.

| Area | Implemented | Reference | Coverage |
|---|---|---|---|
| Tags | 31 | 32 | 97% |
| Filters | 148 | 148 | 100% |
| Objects | 86 | 137 | 63% |
| Properties on implemented objects | 636 | 646 | 98% |

The missing tag is `partial`. The report names every missing object; many belong to features OpenSale does not run, such as B2B companies, selling plans, store pickup, payment instructions and checkout. Objects are counted from one sample page of each, so an object the engine builds but that sample does not reach is listed as missing.

## How the real-theme sweep works

`npm run sweep:themes` renders every theme in a local theme cache against the sample store and writes [compat/themes.md](../compat/themes.md). The themes stay in the cache, outside the repository, and the report holds names and counts only.

For each theme it:

1. **Runs the theme check** and counts parse errors, unknown tags, unknown filters and objects the engine does not provide.
2. **Renders every template**, as a visitor and in design mode: each page type, each alternate template, the section-rendering endpoint for every section on those pages, every section preset, and Liquid assets. Any render that fails or prints a Liquid error is counted.
3. **Runs 10 content checks**, because a page can render without errors and still be the wrong page:
   1. the home page renders;
   2. the product page shows the product's title in a template section;
   3. the same section shows its price;
   4. the same section has a form that adds it to the cart;
   5. the product page renders without errors;
   6. the collection page links its products;
   7. the password page has its password form;
   8. the gift card page shows the card's code;
   9. the gift card page shows its balance;
   10. no page prints Liquid as text (a `{{` or `{%` outside scripts, styles, inert templates, code and comments; a money format's `{{amount}}` in an attribute is allowed).
4. **Loads seven pages in headless Chrome** (home, a product, a collection, the cart, a search, the password page and the gift card page) and counts uncaught exceptions and `console.error` calls. This runs when Chrome or Chromium is installed or `OPENSALE_CHROME` names one. Scripts a theme loads from other sites are fetched live, so this count can change without any change to OpenSale.

The check code is in `scripts/visual-check.ts` and `scripts/browser.ts`.

## Current results

The latest sweep, recorded in [compat/themes.md](../compat/themes.md), covered the 24 free themes from the largest Liquid theme store plus a local copy of one of them. They come from two families: 15 themes at versions 16.1 to 16.2 (the copy included) and 10 at version 4.5.1.

| Measure | Result |
|---|---|
| Themes | 25 |
| Templates rendered | every template of every theme, gift card and password pages included |
| Pages rendered as a visitor | 627 |
| Renders in all (both modes, sections, presets, assets) | 4,758 |
| Failing renders | 0 |
| Content checks passed | 10 of 10 in every theme |
| Parse errors, unknown tags, unknown filters, objects not provided | 0 in every theme |
| Console errors in the browser | 1 across all themes |

The one console error is on one theme's home page, which places two sections that each declare the same script variable at the top level. It is in the theme's own code.

The gift card page of each theme in the 16.x family loads `vendor/qrcode.js` and draws the card's QR code with it. OpenSale answers that address with a QR code encoder of its own ([themes.md](themes.md#what-is-and-is-not-supported)), so the code is drawn; until it did, those 15 pages each logged `QRCode is not defined`.

The sweep's `atelier` row is the store's free theme of that name. It is not a theme bundled with OpenSale; the bundled themes are Harbor, Maren and Maison.

## Known gaps

These are the gaps the repository records today. [themes.md](themes.md#what-is-and-is-not-supported) has the full detail.

**Not part of OpenSale:**

- Checkout, checkout extensions and accelerated wallet buttons. `/checkout` is a placeholder page listing the cart.
- Customer accounts with a customer system behind them. Account templates and their forms render, and sample customers from `store.json` can sign in with any password to preview them, but nothing stands behind the forms.
- Apps. App blocks and app embeds render nothing. `check` lists each one.
- Analytics and consent scripts a platform injects into pages.

**Not implemented yet:**

- Selling plans, 3D model media, article comments, and product video media (video settings do work).
- Markets, several currencies, per-country prices and translated URLs ([localisation.md](localisation.md#not-built)).
- Discounts: a discount code is remembered on the cart, but prices stay at list price.
- Image `crop: 'region'`, `quality` and focal points. A region crop is answered as if no crop were asked for.
- `shop.features`, `shop.checkout` and form field defaults, which read as empty.
- In search and filters: filters on variant custom fields, swatch images, and word forms for languages other than English ([themes.md](themes.md#search-and-filters)).

**Behaves differently:**

- **Settings accept more than the other platform does.** A setting value can refer to a dynamic source such as `{{ product.metafields.custom.care }}`. The other platform accepts only certain metafield types for each setting type and rejects any other Liquid; OpenSale reads any reference and runs filters in it. A theme that works here can still be refused there.
- **The order of `closest` sources** is OpenSale's own, since the reference lists the sources but not their order.
- **An object printed where an address is expected** gives `[object Object]`. OpenSale does not guess a URL.
- **Addresses with a port.** Some theme scripts rebuild addresses from the hostname alone and miss `:9292`. See [Troubleshooting](troubleshooting.md#running-behind-a-proxy).
- **Commercial theme licence checks** may switch features off. OpenSale does not interfere with them.

## Check your own theme

For one theme, `opensale check` is the quickest answer:

```sh
npx opensale check ./my-theme --json
```

Then preview it with `opensale dev` and click through each page type. [Getting started](getting-started.md#check-a-theme) explains the output.

The sweep tooling is not public yet. If a theme renders wrong, report it with the form above.

## Reporting a theme that breaks

Open a [Theme renders wrong](https://github.com/loperdev/opensale-docs/issues/new?template=theme-renders-wrong.yml) issue with the theme's name and version, the page, what you expected and what you saw, and the output of `npx opensale check ./my-theme --json`. [Troubleshooting](troubleshooting.md#what-to-report) lists what helps most. Please do not attach theme files unless the theme's licence lets you share them.
