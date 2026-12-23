# Getting started

This guide takes you from nothing to a theme running on your machine with your own products. It takes about five minutes.

## Install

You need [Node.js](https://nodejs.org) 22.2 or newer. Check with:

```sh
node --version
```

There are two ways to run OpenSale.

**Without installing**, through `npx`, which downloads it the first time:

```sh
npx opensale dev ./my-theme
```

**In a project**, so everyone working on the theme uses the same version:

```sh
npm install --save-dev opensale
npx opensale dev ./my-theme
```

The rest of this guide writes `npx opensale`. Inside an npm script, plain `opensale` works too.

Image resizing uses the optional package `sharp`, which npm installs with OpenSale on most machines. If it is missing, everything still works and pictures are sent at their original size. See [Troubleshooting](troubleshooting.md#images-are-not-resized).

## Your first preview

Point `dev` at a theme folder: one that holds `layout/theme.liquid`, usually beside `templates/`, `sections/`, `snippets/`, `config/`, `locales/` and `assets/`.

```sh
npx opensale dev ./my-theme
```

```
  OpenSale  http://127.0.0.1:9292
  theme     /path/to/my-theme
  store     /path/to/node_modules/opensale/examples/store (the sample store; pass --store <dir> for your own)
```

Open http://127.0.0.1:9292. Then try the other page types:

| Page | Address |
|---|---|
| Home | `/` |
| A product | `/products/stoneware-mug` |
| A collection | `/collections/all` |
| Search | `/search?q=mug` |
| Cart | `/cart` |
| A page | `/pages/about` |
| Gift card | `/gift_cards/TIDE7K2M9QXR4F8B` |
| Password page | `/password` |
| Not found | any other address |

The handles above belong to the sample store. With your own products, use your own handles.

Every request is logged in the terminal. A Liquid error is printed beneath its request with a `!`, and shown in place on the page while the rest of the page renders:

```
GET / 200 12ms
  ! layout/theme.liquid:1: tag "unknowntag" not found
```

Save any file in the theme and the browser reloads. Stop the server with Ctrl+C.

### Try a bundled theme

OpenSale ships three themes written for it. After `npm install --save-dev opensale`:

```sh
npx opensale dev node_modules/opensale/examples/themes/maren
```

- `examples/themes/maren`: a full theme with filters, quick view, a cart drawer, a wishlist and over forty sections.
- `examples/themes/maison`: the same sections in a lighter look.
- `examples/theme` (Harbor): a small theme that shows the basics.

## Use your own products

Most product exports from storefront admin tools are CSV files with one row per variant and columns such as `Handle`, `Title`, `Body (HTML)`, `Vendor`, `Type`, `Tags`, `Status`, `Option1 Name`, `Option1 Value`, `Variant SKU`, `Variant Price`, `Variant Compare At Price`, `Variant Inventory Qty` and `Image Src`. `import` turns one into a store folder:

```sh
npx opensale import products.csv --out ./my-store --name "Fold Studio" --currency GBP
```

```
2 products and 2 collections written to /path/to/my-store/store.json (3 products in the file, 1 skipped as inactive or empty)
```

Then preview your theme with it:

```sh
npx opensale dev ./my-theme --store ./my-store
```

What to know:

- Draft and archived products are skipped. `--include-inactive` keeps them.
- Prices are read in whole units (`32.00`) and stored in the smallest unit (`3200`).
- Image addresses are kept as links and nothing is downloaded, so pictures load from wherever the CSV points. To use local pictures, put them in `my-store/files/` and name them in `store.json`.
- Collections are made from the vendors, types and tags products share, and a main menu from the largest of them.
- `import` will not replace an existing `store.json`. Pass `--force` to do that.
- `--limit <n>` imports only the first `n` products, which is handy for a very large catalogue.

To write or extend a store by hand (pages, blogs, menus, filters, metafields, translations), see [store.md](store.md).

If a folder named `store` with a `store.json` sits in the folder you run `dev` from, it is used without `--store`.

## Check a theme

`check` reads every Liquid file, schema and JSON template without rendering anything, and lists what the engine cannot run.

```sh
npx opensale check ./my-theme
```

A clean theme:

```
119 files checked, 0 issues
```

A theme with problems:

```
layout/theme.liquid
  undefined filter: shout, file:/path/to/my-theme/layout/theme.liquid, line:5, col:1
  what to do: Fix or remove the line it names. Until then that part of the page shows an error in place of its output.
templates/index.json
  section "hero" uses type "hero", which has no sections/hero.liquid
  what to do: Add sections/hero.liquid, or remove it from this file. Shoppers see nothing in its place.
templates/page.liquid
  line 2 reads "checkout", an object the engine does not provide
  what to do: It reads as empty here. Remove it, or show the same thing with a theme setting or a custom field.

3 files checked, 3 issues
```

It exits with status 1 when there are issues and 0 when there are none, so it can fail a CI job. For editors and scripts, `--json` prints the same findings with a file, line, column, kind and severity for each:

```sh
npx opensale check ./my-theme --json
```

```json
{
  "files": 3,
  "issues": [
    {
      "file": "layout/theme.liquid",
      "line": 5,
      "column": 1,
      "kind": "error",
      "severity": "error",
      "message": "undefined filter: shout, file:/path/to/my-theme/layout/theme.liquid, line:5, col:1",
      "fix": "Fix or remove the line it names. Until then that part of the page shows an error in place of its output."
    }
  ]
}
```

The check stops at the first parse problem in each file, so fix it and run the check again. [cli.md](cli.md#check) describes every field and [themes.md](themes.md#theme-check) what the check can and cannot see.

## Test with a big catalogue

The sample store has 9 products, too few to see a collection page paginate or a filter narrow anything down. `demo` writes a generated store as large as you like:

```sh
npx opensale demo --out ./demo-store --products 300 --currency GBP
npx opensale dev ./my-theme --store ./demo-store
```

```
300 products (2291 variants), 12 collections, 5 pages, 11 articles and 301 pictures written to /path/to/demo-store
Sample customer: alex@example.com with 4 orders. Sign in at /account/login with any password, or pass --customer alex@example.com to dev.
```

Products have 0 to 3 options (size, colour, material) and up to 30 variants, sale prices, stock from sold out through low to plenty, vendors, types, tags and publish dates, so the filters have values and "newest" sorts differently from the default. Some have long titles and descriptions, some several pictures and some none, and a few are gift cards. Collections, pages, two blogs, menus and an issued gift card give every template content. Pictures are small SVG placeholders in the product's colour.

- `--products <n>`: 120 by default, up to 5000. `--collections <n>`: 12 by default.
- `--seed <text>`: the same seed writes the same store, so a bug you find can be found again.
- `demo` will not replace an existing `store.json`. Pass `--force` to do that.

## Preview account pages

The account, order and address templates (`templates/customers/*`) need someone signed in. The sample store has a sample customer, `robin@example.com`, with two addresses and four orders: one delivered with tracking, one partly refunded, one cancelled and one awaiting payment. A demo store has `alex@example.com`.

Open `/account/login`, enter the customer's email and any password, and you are signed in: `/account` lists the orders, each order has its page, and `/account/addresses` shows the addresses. `/account/logout` signs out. `/__opensale/customers` lists the store's customers to sign in as with one click, or as nobody. To skip the form and see every page signed in:

```sh
npx opensale dev ./my-theme --customer robin@example.com
npx opensale dev ./my-theme --customer default            # the store's first customer
```

The forms that would change an account (addresses, registering, password recovery) go back to their page and save nothing. To give your own store customers and orders, see [store.md](store.md#customers). A theme with no `templates/customers/` files, as themes built for platform-run customer accounts are, shows the list of customers to pick from at those addresses. For browser tests that need a customer and a cart, see [testing.md](testing.md).

## Common flags

| Flag | Command | What it does |
|---|---|---|
| `--store <dir>` | `dev` | Use the store in this folder instead of `./store` or the sample store. |
| `--port <n>` | `dev` | Listen on another port. The default is 9292. `--port 0` picks a free one and prints it. |
| `--host <address>` | `dev` | Listen on another address. `--host 0.0.0.0` lets other devices on your network open the preview, for example a phone. |
| `--no-live-reload` | `dev` | Stop refreshing the browser when files change. |
| `--frame-ancestors <sources>` | `dev` | Let another page show the preview in a frame, such as an editor's webview. |
| `--customer <email>` | `dev` | Sign every browser in as this sample customer. `default` is the store's first, `none` no one. |
| `--json` | `check` | Print findings as JSON. |
| `--out <dir>` | `import` | Required. The folder to write `store.json` into. |
| `--currency <code>`, `--name <text>` | `import` | The shop's currency and name. The defaults are `USD` and `My Store`. |
| `--force` | `import`, `demo`, `init` | Replace an existing `store.json`. |
| `--store <dir>` | `validate` | The store to check. The default is `./store`. |
| `--out <dir>`, `--products <n>`, `--collections <n>`, `--seed <text>`, `--currency <code>` | `demo` | Where to write the generated store, how big, and which one. |

`npx opensale --help` prints them all. [cli.md](cli.md) has the full reference.

## Where files go

| What | Where |
|---|---|
| Your theme | Wherever you keep it. `dev` and `check` only read it. |
| Your store | The folder you pass to `--store`, or `./store`, or `store/` inside the theme. `import` writes `store.json` there and nothing else; `demo` writes `store.json` and pictures in `files/`; `init` writes both into the theme's `store/`. `dev` and `validate` only read it. |
| The sample store and bundled themes | Inside the installed package, under `examples/`. |
| Resized pictures | `opensale-images` in your system's temporary folder, reused between runs and capped at 512 MB (`OPENSALE_IMAGE_CACHE_MB` changes the cap). Safe to delete. |
| Carts | In memory while the server runs. They are gone when it stops. |
| Sample sign-in | A cookie in your browser naming the sample customer. Nothing is kept on the server. |

Nothing is sent over the network, except requests your theme itself makes to other sites, such as fonts or scripts it loads from elsewhere.

## Next steps

- [Troubleshooting](troubleshooting.md) if something looks wrong
- [Compatibility](compatibility.md) for what is and is not supported
- [Themes](themes.md) for how pages are rendered, search, filters and images
