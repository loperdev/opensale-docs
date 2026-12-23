# Compatibility

OpenSale measures compatibility in three ways, and publishes all of them:

- **Coverage of the theme format**: which tags, filters, objects and properties the engine has, against the published reference for Liquid storefront themes. The report is [compat/COMPATIBILITY.md](../compat/COMPATIBILITY.md).
- **Real themes**: the free themes from the largest Liquid theme store, rendered page by page and checked for content. The report is [compat/themes.md](../compat/themes.md).
- **The Liquid language itself**: the public test suite for the language, and a case-by-case comparison with its reference implementation. The reports are [compat/liquid-conformance.md](../compat/liquid-conformance.md) and [compat/liquid-oracle.md](../compat/liquid-oracle.md); see [The Liquid language](#the-liquid-language).

None of them claims that a page is identical, byte for byte, to the same page on another platform. They show what renders, what is on the page, and what is missing.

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

## The Liquid language

Two checks measure the language underneath the theme format: tags such as `for` and `case`, the standard filters, how values are compared and turned into text, whitespace control, and what is printed when something goes wrong. Neither keeps anything of what it tests against in this repository: both fetch it into a cache outside the repository when they run, at a pinned version, and commit only counts and case ids.

### The public test suite

`npm run spec` downloads the public test suite for the Liquid language at the commit pinned in `scripts/spec-source.ts`, and runs every case that applies through the engine the way a theme file is rendered: the case's partials become snippets of a throwaway theme, its variables stand where a page's objects stand, the source is prepared and parsed leniently as a theme file is, and errors are printed where they happen. A case passes when the output is the expected output; where a case expects an error, the place the message names is not compared.

| Measure | Cases |
|---|---|
| In the suite | 7,703 |
| Not applicable | 2,917 |
| Applicable | 4,786 |
| Passed | 4,408 |
| **Score** | **92.1%** of the applicable cases |

Before the work recorded here the same run passed 4,137 (86.4%).

A case is not applicable when it cannot be asked of a theme engine at all:

| Reason | Cases |
|---|---|
| It names a strict parse mode. Themes are parsed leniently; `opensale check` reports what a strict parser refuses ([strict-liquid.md](strict-liquid.md)). | 2,114 |
| It needs values that exist only in the Ruby implementation: its objects, symbols, binary strings or hooks. | 764 |
| It needs the suite's own stand-in storefront filters, tags or objects rather than a real shop. | 32 |
| It counts the Ruby implementation's render score; the engine has limits of its own. | 5 |
| It is built from Ruby expressions when the suite is loaded. | 2 |

### The reference implementation

`npm run oracle` renders the 3,779 templates in `scripts/oracle-corpus.ts` through the reference implementation of the language and through the engine, with the same data, and compares the two outputs character for character. The templates were written for this project: every tag, every standard filter against a table of inputs, every pair of sixteen kinds of value under every comparison, whitespace control, and malformed input. The reference is the `liquid` gem at the version pinned in `scripts/oracle.ts`, parsing leniently, installed into a cache outside the repository on first run. It needs Ruby; `OPENSALE_RUBY` names the interpreter.

| Measure | Cases |
|---|---|
| In the corpus | 3,779 |
| Same output | 3,664 |
| Same but for the wording of an error message | 24 |
| Different | 91 |
| **Score** | **97.0%** the same |

Before the work recorded here 3,241 were the same (85.8%).

The reference has no storefront: `image_url`, `money`, sections and the rest are checked by the theme sweep above. It also has no option for trimming whitespace beyond the `{%-` and `-%}` markers, so that is all the corpus tests.

### What still differs

The failing ids are in `compat/liquid-conformance.json` and `compat/liquid-oracle.json` in the repository. Most fall into these groups:

- **Whole numbers too large for a float.** Past 2^53 the engine loses digits where the language keeps every one.
- **Lists, hashes and ranges printed as text.** `{{ (1..4) }}` prints `1234` rather than `1..4`, and a hash prints as `[object Object]`. Themes print neither.
- **Text treated as a list.** `text[0]` gives the first letter where the language gives nothing; `text.first` and `hash.first` give nothing where the language gives a value.
- **Errors the engine does not raise.** A filter given a float or text where a whole number belongs (`truncate: 'x'`), too many arguments to a filter, `map` or `sum` over things without properties, `concat` with something that is not a list, and `include` inside a rendered snippet all go ahead quietly.
- **Leniency of the parser.** `{{ | upcase }}`, `{{ a || upcase }}`, a filter in an `if`, a second `else`, and a word after a condition are refused, or read differently, where the reference parser makes something of them. `{{ a or b }}` in an output is worked out as a condition where the language takes `a`.
- **Wording of parse errors.** An unclosed tag is reported on the right line, in other words.
- **`round` with decimal places always gives a float**, so `{{ 7 | round: 2 }}` prints `7.0` rather than `7`: a whole number in the store's data is most often a ratio that happens to be whole.
- **Whitespace that is not ASCII.** `{%-` and `-%}` also trim a non-breaking space, which the language leaves.
- **`self`**, **`cycle`** with a missing value among literals, a range from a missing or non-numeric bound, and **date formats** the engine adds (`%q`).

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
