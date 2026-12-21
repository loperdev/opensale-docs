# Command line

```
opensale dev [theme-dir] [options]             Serve a theme with live reload
opensale check [theme-dir] [--json]            Report tags, filters and files the engine can't run
opensale import <products.csv> --out <dir>     Turn a product export CSV into store data
opensale demo --out <dir> [options]            Write a large generated store for testing themes
opensale --version, -v                         Print the version
```

`opensale` with no command, or with `--help`, prints the usage text, headed by the version. `opensale --version` (or `-v`) prints the version alone, such as `0.1.0`. An unknown command prints it and exits with status 1. Errors go to standard error and the exit status is 1. Options are written `--name value`; a flag with no value is a switch.

From a clone, `node dist/cli.js …` (after `npm run build`) and `npx tsx src/cli.ts …` are the same program.

## `dev`

```sh
opensale dev [theme-dir] [--store <dir>] [--port <n>] [--host <address>] [--no-live-reload] [--frame-ancestors <sources>] [--customer <email>] [--trust-proxy]
```

Serves one theme folder with a sample or real catalogue. No checkout and no real accounts: the store's sample customers can sign in to preview the account pages.

| Option | Default | |
|---|---|---|
| `theme-dir` | the current folder | The theme to serve. |
| `--store <dir>` | `./store` if it holds a `store.json`, otherwise the sample store that ships with the package (`examples/store`) | A folder with `store.json` and `files/`. See [store.md](store.md). The store in use is printed when the server starts. |
| `--port <n>` | `9292` | |
| `--host <address>` | `127.0.0.1` | |
| `--no-live-reload` | reload is on | Do not refresh the browser when files change. |
| `--frame-ancestors <sources>` | `'self'` | Who may show the pages in a frame: the sources of the `Content-Security-Policy: frame-ancestors` header pages are sent with. An editor that previews the theme in a webview allows itself with `--frame-ancestors "'self' vscode-webview: vscode-file://vscode-app"` (VS Code desktop checks every frame up to its own window, so both sources are needed). Sources are separated by spaces; a value holding `;`, `,` or a line break is refused, so it cannot add another directive, policy or header. |
| `--customer <email>` | no one is signed in | Show every page signed in as this customer from the store's `customers`, without signing in. The server refuses to start when the store has no such customer. |
| `--trust-proxy` | off | Believe the `X-Forwarded-Proto` header of the proxy in front. When it says `https`, full addresses in pages (the canonical link, `shop.url`, language alternates, gift card links) start with `https://` and the cart cookie is `Secure`. Without it the header is ignored, from anyone. Use it only when every request comes through that proxy. See [Running behind a proxy](troubleshooting.md#running-behind-a-proxy). |

```
$ opensale dev examples/themes/atelier --store examples/store

  OpenSale  http://127.0.0.1:9292
  theme     /path/to/examples/themes/atelier
  store     /path/to/examples/store
```

Each request is logged, with any Liquid errors beneath it. Stop with Ctrl+C.

### Previewing account pages

When the store lists `customers` ([store.md](store.md#customers)), they can sign in at `/account/login` with their email and any password; `/account/logout` signs out. The bundled sample store has `robin@example.com` with two addresses and four orders (fulfilled, partly refunded, cancelled, and awaiting payment); a store from `opensale demo` has `alex@example.com`. Forms that would change an account (addresses, registering, password recovery) go back to their page and change nothing. This is only in `opensale dev`: a program that embeds the engine never gets it ([embedding.md](embedding.md#what-a-host-must-not-expect)).

```sh
opensale dev ./my-theme --customer robin@example.com     # every page signed in, no form needed
```

## `check`

```sh
opensale check [theme-dir] [--json]
```

Parses every Liquid file, schema and JSON template in a theme and lists what the engine cannot run: unknown tags and filters, syntax errors, JSON that does not parse, sections, section groups and snippets that are used but missing, a missing `layout/theme.liquid`, top-level objects the engine does not provide, and app blocks and app embeds. Each issue is followed by a `what to do:` line. Exits with status 0 when there are no issues and 1 when there are. It reports the first parse problem in each file. [themes.md](themes.md#theme-check) has the details and the limits.

```
$ opensale check examples/themes/atelier

119 files checked, 0 issues
```

With `--json` it prints one JSON document instead, for editors and CI. The exit status is the same.

```json
{
  "files": 3,
  "issues": [
    {
      "file": "layout/theme.liquid",
      "line": 3,
      "column": 1,
      "kind": "error",
      "severity": "error",
      "message": "undefined filter: nope, file:/path/to/theme/layout/theme.liquid, line:3, col:1",
      "fix": "Fix or remove the line it names. Until then that part of the page shows an error in place of its output."
    }
  ]
}
```

| Field | |
|---|---|
| `file` | Path inside the theme. |
| `line`, `column` | Where the problem is in the file, counted from 1. `null` when it has no place (a missing layout, an app embed) or the parser gave none; a schema whose JSON does not parse gives the line of `{% schema %}`. |
| `kind` | `error`, `missing-layout`, `missing-section`, `missing-snippet`, `translation`, `object`, `app-block` or `app-embed`. |
| `severity` | `error` when the page breaks or shows nothing in its place (`error` and `missing-*`), `warning` when it renders with something empty (the rest). |
| `message`, `fix` | The two lines the text report prints. |

## `import`

```sh
opensale import <products.csv> --out <dir> [--limit <n>] [--name <text>] [--currency <code>] [--include-inactive] [--force]
```

Turns a product export CSV (one row per variant, with columns such as `Handle`, `Title`, `Option1 Name`, `Option1 Value`, `Variant Price`, `Variant SKU`, `Image Src`) into `<dir>/store.json`, ready for `opensale dev --store <dir>`.

| Option | |
|---|---|
| `--out <dir>` | Required. Folder to write `store.json` into; created if missing. |
| `--limit <n>` | Import at most this many products. |
| `--name <text>` | Shop name. Default `My Store`. |
| `--currency <code>` | Currency code. Default `USD`. |
| `--include-inactive` | Include draft and archived products. |
| `--force` | Replace an existing `store.json`. |

```
$ opensale import products.csv --out my-store --name "Spoon Shop" --currency GBP
1 products and 1 collections written to /path/to/my-store/store.json (2 products in the file, 1 skipped as inactive or empty)
```

Image addresses in the file are kept as links; nothing is downloaded. Collections are made from the vendors, types and tags that products share, and a main menu is made from the largest of them.

## `demo`

```sh
opensale demo --out <dir> [--products <n>] [--collections <n>] [--seed <text>] [--currency <code>] [--force]
```

Writes `<dir>/store.json` and `<dir>/files/`: a generated store big enough to test collection pages with pagination, filters and sorting, and every other template. Nothing is downloaded.

| Option | |
|---|---|
| `--out <dir>` | Required. Created if missing. |
| `--products <n>` | Default `120`, at most `5000`. |
| `--collections <n>` | Default `12`, at most `40`. Collections with no products are left out. |
| `--seed <text>` | Default `opensale`. The same seed, counts and currency write the same store, byte for byte. |
| `--currency <code>` | Default `USD`. Sets the money format, the shop's country, and the tax on the sample orders (VAT included in Europe, sales tax added in the US). Prices in a currency without minor units are a hundred times larger. |
| `--force` | Replace an existing `store.json`. |

```
$ opensale demo --out demo-store --products 300 --currency GBP
300 products (2291 variants), 12 collections, 5 pages, 11 articles and 301 pictures written to /path/to/demo-store
Sample customer: alex@example.com with 4 orders. Sign in at /account/login with any password, or pass --customer alex@example.com to dev.
```

What it holds:

- **Products** across ten departments and about forty product types, each with a vendor, tags and a publish date in the two years before 30 November 2026, so sorting by newest differs from the default. Each has 0 to 3 options (size, colour, material) and up to 30 variants, with SKUs and some barcodes. About a fifth are on sale (some variants only); stock runs from sold out through low (1 to 3) to plenty, with a few products sold out, a few selling on backorder and a few not counting stock. About one in twenty has a long title, one in ten a long description with headings and a list, and a few none. One to three gift card products (`product.gift_card?` is true) sell fixed values.
- **Pictures**: small SVG placeholders, a shape for the product type in the product's colour, shared between products so the folder stays small (about 200 KB for 300 products). Colour variants point at the picture in their colour. About one product in twelve has none, many have several. SVGs are sent as they are when a theme asks for another size.
- **Collections**: New Arrivals, Sale, one per department, then Best Sellers, Gift Ideas, Low Prices, Made with Care and one per product type, up to `--collections`.
- **Filters**: availability, price, vendor, product type, colour with swatches, the other options, and tags.
- **Pages** (about, contact, questions, shipping and returns, a size guide), shop policies, a journal and a news blog with eleven articles, a main menu and a footer menu, one issued gift card, and one sample customer with two addresses and four orders.

The text is plain, generic shop copy. Vendor names are made up.

## Scripts for working on OpenSale itself

| Command | |
|---|---|
| `npm run dev` | `dev` with the Atelier theme and the sample store, straight from the TypeScript source. |
| `npm run build` | Compile `src/` to `dist/`. |
| `npm test` | Run the test suite. |
| `npm run typecheck` | Type-check without writing files. |
| `npm run compat` | Regenerate `compat/COMPATIBILITY.md` against the reference commit it records. The reference data is downloaded into `reference/<commit>/` the first time. `-- --latest` moves the report to the newest reference commit; `-- --check` writes nothing and exits 1 when the report is stale or coverage fell. |
| `npm run sweep -- --store <store-dir> <theme-dir>...` | Check and render several themes on every page type, as a visitor and in design mode, and list what fails. Account pages are rendered signed in as the store's first sample customer, with one order page per order. `--locale <code>` also renders each page in that language. |
| `npm run themes:fetch` | Download the free themes their maker publishes on GitHub into the theme cache (see [themes.md](themes.md#sweeping-real-themes)). `-- --from <dir> --as <name>` copies a theme folder already on your machine into the cache. |
| `npm run sweep:themes` | Render every template of every theme in the theme cache against the sample store and write `compat/themes.md`, with a count of the account pages that rendered signed in. `-- <name>...` sweeps only those themes and replaces only their rows and details in `compat/themes.md`, keeping the other themes' rows and adding a line that names the rows a partial sweep updated; a full run writes the whole report again and drops that line. |
| `npm run notices` | Write `THIRD_PARTY_NOTICES.md` from `package-lock.json` and the installed packages. `-- --check` fails when the file is stale. |
