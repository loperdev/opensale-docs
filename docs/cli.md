# Command line

```
opensale dev [theme-dir] [options]             Serve a theme with live reload
opensale check [theme-dir] [options]           Report what the engine can't run and what a strict parser refuses
opensale profile <path> [options]              Time every section, block and snippet of one page
opensale import <products.csv> --out <dir>     Turn a product export CSV into store data
opensale demo --out <dir> [options]            Write a large generated store for testing themes
opensale init [theme-dir] [--force]            Write an editable sample store into the theme's store/ folder
opensale validate [--store <dir>]              Check store.json against the store format
opensale app webhook trigger --topic <topic>   Send the app one signed sample webhook
opensale app info --app <dir>                  List an app's Functions and checkout UI extensions, and what runs here
opensale app function run [options]            Run one Function and print its input, output and logs
opensale app check --app <dir>                 Run every scenario of an app; exits 1 when one fails
opensale --version, -v                         Print the version
```

`opensale` with no command, or with `--help`, prints the usage text, headed by the version. `opensale --version` (or `-v`) prints the version alone, such as `0.1.0`. An unknown command prints it and exits with status 1. Errors go to standard error and the exit status is 1. Options are written `--name value`; a flag with no value is a switch.

From a clone, `node dist/cli.js …` (after `npm run build`) and `npx tsx src/cli.ts …` are the same program.

## `dev`

```sh
opensale dev [theme-dir] [--store <dir>] [--port <n>] [--host <address>] [--no-live-reload] [--frame-ancestors <sources>] [--customer <email|default|none>] [--trust-proxy]
```

Serves one theme folder with a sample or real catalogue. No checkout and no real accounts: the store's sample customers can sign in to preview the account pages.

| Option | Default | |
|---|---|---|
| `theme-dir` | the current folder | The theme to serve. |
| `--store <dir>` | `./store` if it holds a `store.json`, then `<theme-dir>/store` (where `opensale init` writes one), otherwise the sample store that ships with the package (`examples/store`) | A folder with `store.json` and `files/`. See [store.md](store.md). The store in use is printed when the server starts, after any mistakes `validate` would report in its `store.json`, printed as warnings: the server starts anyway. |
| `--port <n>` | `9292` | |
| `--host <address>` | `127.0.0.1` | |
| `--no-live-reload` | reload is on | Do not refresh the browser when files change. |
| `--frame-ancestors <sources>` | `'self'` | Who may show the pages in a frame: the sources of the `Content-Security-Policy: frame-ancestors` header pages are sent with. An editor that previews the theme in a webview allows itself with `--frame-ancestors "'self' vscode-webview: vscode-file://vscode-app"` (VS Code desktop checks every frame up to its own window, so both sources are needed). Sources are separated by spaces; a value holding `;`, `,` or a line break is refused, so it cannot add another directive, policy or header. |
| `--customer <email>` | no one is signed in | Sign every browser in as this customer from the store's `customers`, until that browser signs out or picks someone else. `default` is the store's first customer and `none` is no one. The server refuses to start when the store has no such customer. |
| `--trust-proxy` | off | Believe the `X-Forwarded-Proto` header of the proxy in front. When it says `https`, full addresses in pages (the canonical link, `shop.url`, language alternates, gift card links) start with `https://` and the cart cookie is `Secure`. Without it the header is ignored, from anyone. Use it only when every request comes through that proxy. See [Running behind a proxy](troubleshooting.md#running-behind-a-proxy). |

```
$ opensale dev examples/themes/maren --store examples/store

  OpenSale  http://127.0.0.1:9292
  theme     /path/to/examples/themes/maren
  store     /path/to/examples/store
```

Each request is logged, with any Liquid errors beneath it. Stop with Ctrl+C.

### Previewing account pages

When the store lists `customers` ([store.md](store.md#customers)), they can sign in at `/account/login` with their email and any password; `/account/logout` signs out. The bundled sample store has `robin@example.com` with two addresses and four orders (fulfilled, partly refunded, cancelled, and awaiting payment); a store from `opensale demo` has `alex@example.com`. Forms that would change an account (addresses, registering, password recovery) go back to their page and change nothing.

Account pages the theme has no template for (`/account`, `/account/login`, `/account/register` and the rest, as in themes built for platform-run customer accounts) show a page listing the store's customers instead of the 404 page: one click signs the browser in as one of them, or as nobody. The same page is always at `/__opensale/customers`. Where the theme has its own `templates/customers/*`, those render as before.

A link signs a browser in without any page, which suits tests:

```
/__opensale/login?customer=robin@example.com&return_to=/cart
/__opensale/login?customer=none
```

`return_to` is a path on the same site (default `/account`). An email the store does not have is answered with 422 and the emails it does have. To set the cart in the same step, use `PUT /__opensale/session` ([testing.md](testing.md)).

```sh
opensale dev ./my-theme --customer robin@example.com     # every browser signed in, no form needed
opensale dev ./my-theme --customer default               # the store's first customer
```

Each browser's choice is a cookie, so two browsers, or two tests, can be different customers at once. A browser that signs out or picks someone else leaves the customer named with `--customer`.

### Pictures the store does not have

A picture named in `store.json` but missing from `files/`, or any `/files/<name>` address ending in a picture extension that names no file, is answered with a placeholder at the size the address asks for (`width`, `height`; one side alone gives a square, none gives 1000 by 1000), instead of a broken image. It is an SVG on a warm grey ground with a small picture mark and the size, sent with the header `x-opensale-placeholder: 1` so a test can tell it from a real file. A store with `files_fallback` sends such addresses there first, as before.

### Developing an app

```sh
opensale dev [theme-dir] --app <dir> [--app-url <url>] [--api-key <id>] [--api-secret <secret>] [--scopes <list>] [--access-token <token>] [--shop-domain <name>]
```

With `--app`, the server also answers a GraphQL Admin API over the store (`/admin/api/2026-10/graphql.json`), the install and token addresses (`/admin/oauth/authorize`, `/admin/oauth/access_token`), a local checkout at `/checkout` and the page an embedded app is framed in (`/admin/apps/<handle>`), and sends the app signed webhooks. It runs the app's Functions on every cart, and the checkout shows its checkout UI extensions. It works with apps built for Shopify's Admin API. [apps.md](apps.md) is the guide.

| Option | Default | |
|---|---|---|
| `--app <dir>` | off; `--app` alone is the current folder | The folder holding the app's `shopify.app.toml`. |
| `--app-url <url>` | `application_url` in that file | Where the app runs: what the embedded page loads and where webhooks with a path for an address go. |
| `--api-key <id>` | `client_id` in that file, then `SHOPIFY_API_KEY` | The app's client id. |
| `--api-secret <secret>` | `SHOPIFY_API_SECRET` from the environment, then from a `.env` in the app folder | The app's client secret, which signs webhooks, session tokens and install redirects. Any text will do, as long as the app has the same one. |
| `--scopes <list>` | `[access_scopes] scopes` in that file | Comma-separated access scopes. A field the app has no scope for is answered with an access-denied error. |
| `--access-token <token>` | one is made up and printed | A token that works from the start and survives an uninstall. |
| `--shop-domain <name>` | the address the server is reached at, such as `127.0.0.1:9292` | What the shop is called in session tokens, install redirects and webhook headers. |

The server refuses to start when the app has no client id, no secret or no address, and says what to add. The lines it prints at the start include the API address and the token:

```
  app       Stock Sync at http://localhost:3000 (/work/my-app/shopify.app.toml)
  admin API http://127.0.0.1:9292/admin/api/2026-10/graphql.json
  access token  <the access token printed at start-up>
  scopes    write_inventory, write_products
  embedded  http://127.0.0.1:9292/admin/apps/stock-sync
  webhooks  orders/create, products/update
  checkout  http://127.0.0.1:9292/checkout  (runs 3 Functions, shows 1 checkout UI extension)
```

`/__opensale/app/session-token` (a fresh session token), `/__opensale/app/webhooks` (subscriptions and the delivery log) and `POST /__opensale/app/uninstall` are there for tests, as is `/__opensale/app/checkout.json` (the local checkout as JSON). What is wrong with the app's extensions (a Function with no built module, an extension that cannot be shown) is printed when the server starts, and a Function that fails on a cart is printed when it does.

### Routes only `dev` has

Everything under `/__opensale/` that is listed here (the customer picker, `/__opensale/login`, `/__opensale/session`, `/__opensale/app/…`), the placeholder pictures and everything `--app` adds exist only in `opensale dev` and in a server started without an `extension`. A program that embeds the engine never gets them ([embedding.md](embedding.md#what-a-host-must-not-expect)).

## `app webhook trigger`

```sh
opensale app webhook trigger --topic <topic> [--app <dir>] [--address <url>] [--store <dir>] [--app-url <url>] [--api-key <id>] [--api-secret <secret>] [--shop-domain <name>]
```

Sends the app one webhook, signed with its secret as a real one is, with a record of the store as its body. No server needs to be running. It is tried once.

| Option | Default | |
|---|---|---|
| `--topic <topic>` | required | `products/create`, `products/update`, `products/delete`, `collections/create`, `collections/update`, `collections/delete`, `orders/create`, `orders/updated`, `orders/paid`, `customers/create`, `customers/update`, `customers/delete`, `inventory_levels/update` or `app/uninstalled`. |
| `--app <dir>` | the current folder | The folder holding the app's `shopify.app.toml`. |
| `--address <url>` | where that file subscribes the topic, else `/webhooks` under the app's address | Where to send it. |
| `--store <dir>` | the given folder, then `./store` if it holds a `store.json`, then the sample store | The store the record is taken from: its first product, collection, customer or order. |
| the others | as for `dev --app` | |

```
$ opensale app webhook trigger --topic orders/create --app ./my-app
orders/create sent to http://localhost:3000/webhooks: 200 (2168 bytes, X-Shopify-Webhook-Id 3303eb7b-45af-4550-9b3d-0e9153ba9080)
```

Exits with status 0 when the app answers with a 2xx. Exits 1, with the reason on standard error, when it does not, when the topic is unknown (the known ones are listed) or when the store has no record to send.

## `app info`

```sh
opensale app info [--app <dir>]
```

Lists every Function and checkout UI extension of the app in `--app` (default: the current folder), one row per target: whether it runs or is shown here, and the built file it is read from or the reason it is not. Then the targets OpenSale runs and shows. Exits 0.

```
$ opensale app info --app ./my-app
Kettle rewards  /work/my-app

vip-discount  purchase.product-discount.run        runs   extensions/vip-discount/dist/function.wasm
order-rules   cart.validations.generate.run        runs   extensions/order-rules/dist/function.wasm
pickup        purchase.pickup-point-delivery-option-generator.run  not run  no module at extensions/pickup/dist/function.wasm
rewards       purchase.checkout.block.render       shown  extensions/rewards/dist/rewards.js
```

## `app function run`

```sh
opensale app function run --extension <handle> [--app <dir>] [--target <target>] [--scenario <file> | --input <file>] [--store <dir>] [--build] [--json]
```

Runs one Function once and prints its input, its output, its logs and, when it failed, why: the module's own error or each place the output does not fit the documented shape. Exits 1 when a run failed.

| Option | Default | |
|---|---|---|
| `--extension <handle>` | required | The Function's handle. |
| `--app <dir>` | the current folder | The app folder. |
| `--target <target>` | every target of the Function | Which target to run. |
| `--scenario <file>` | a cart holding one of the first thing the store sells | A [scenario file](apps.md#scenarios) whose cart and buyer the input is built from. |
| `--input <file>` | what the input query builds | A JSON file given to the Function as its input, as it is. |
| `--store <dir>` | the given folder, then `./store`, then `<app>/store`, then the sample store | The store the cart is priced from. |
| `--build` | off | Run the Function's build command first, even when a module is there. |
| `--json` | off | Print the runs as JSON. |

```
$ opensale app function run --app ./my-app --extension vip-discount --scenario ./my-app/scenarios/vip.json
vip-discount  purchase.product-discount.run  (standard input and output, 0.4 ms, input 312 bytes, output 164 bytes)

Input
  { "cart": { "lines": [ … ], "buyerIdentity": { "customer": { "isVip": true } } } }

Output
  { "discounts": [ … ], "discountApplicationStrategy": "FIRST" }

Logs
  vip-discount ran
```

## `app check`

```sh
opensale app check [--app <dir>] [--scenarios <path>] [--store <dir>] [--build] [--json]
```

Loads every Function of the app (its module must be there, import only what OpenSale provides and export what its targets name; its input queries must exist), then runs every [scenario](apps.md#scenarios) in `<app>/scenarios`, or the file or folder `--scenarios` names, and compares each with what it expects.

```
$ opensale app check --app ./my-app
ok    VIP gets ten percent
FAIL  Nobody pays this  (scenarios/wrong.json)
      total: expected 1, found 4095

2 scenarios, 1 passed, 1 failed
```

Exits 0 when every Function loads and every scenario passes, and 1 otherwise, so it can be a CI step. A target OpenSale does not run is a `note`, not a failure. `--json` prints `{ app, store, problems, notRun, scenarios: [{ file, name, passed, failures }] }`.

## `check`

```sh
opensale check [theme-dir] [--fix] [--format text|json|github] [--json] [--no-strict]
```

Parses every Liquid file, schema and JSON template in a theme and lists what the engine cannot run: unknown tags and filters, syntax errors, JSON that does not parse, sections, section groups and snippets that are used but missing, a missing `layout/theme.liquid`, top-level objects the engine does not provide, and app blocks and app embeds. It also lists what a strict Liquid parser refuses, though it runs here: see [strict-liquid.md](strict-liquid.md). Each issue is followed by a `what to do:` line.

| Option | |
|---|---|
| `--fix` | Rewrite what a strict parser refuses, where the line has one certain meaning, and print each line as it was and is now and whether the page can change. Everything else is left as it is. |
| `--format <name>` | `text` (the default), `json`, or `github` for annotations on a pull request's files. |
| `--json` | The same as `--format json`. |
| `--no-strict` | Leave out what a strict parser refuses. |
 Exits with status 0 when there are no issues and 1 when there are. It reports the first parse problem in each file. [themes.md](themes.md#theme-check) has the details and the limits.

```
$ opensale check examples/themes/maren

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
| `kind` | `error`, `missing-layout`, `missing-section`, `missing-snippet`, `translation`, `object`, `app-block`, `app-embed` or `strict`. |
| `severity` | `error` when the page breaks or shows nothing in its place (`error` and `missing-*`), `warning` when it renders with something empty (the rest). |
| `message`, `fix` | The two lines the text report prints. |
| `source`, `rewrite`, `outputChanges` | Only on `strict` issues: the tag as written, as `--fix` would write it (or `null`), and whether the page can change. See [strict-liquid.md](strict-liquid.md#in-ci). |

## `profile`

```sh
opensale profile <path> [--theme <dir>] [--store <dir>] [--json]
```

Renders one page and prints the time of every section, block and snippet under what placed it, slowest first at every level, then totals. No server is started.

| Option | Default | |
|---|---|---|
| `path` | required | A page of the shop, such as `/`, `/products/linen-shirt` or `/search?q=shirt`. |
| `--theme <dir>` | the current folder | |
| `--store <dir>` | as for `dev` | |
| `--json` | | One JSON document: `path`, `status`, `ms`, `firstMs`, `warnings`, `tree` (nodes with `kind`, `file`, `ms`, `self`, `calls`, `children`), `totals` and `slowest`. |

```
$ opensale profile /collections/all --theme examples/themes/maren
/collections/all  status 200  12.7 ms  (first render, parsing every file: 66.5 ms)

      ms    self  calls
     6.8     0.9      1  sections/main-collection.liquid
     4.4     1.3      9    snippets/product-card.liquid
     1.0     1.0      8      snippets/icon.liquid
     0.8     0.8     11      snippets/swatch-color.liquid
     ...

Totals, by the time spent in each kind of file alone
     0.9  layouts, rendered 1 time
     2.0  sections, rendered 7 times
     6.6  snippets, rendered 109 times
     3.1  outside any file (routing, objects, settings)
    12.7  the page

Slowest files, by the time spent in them alone
     2.0  snippets/icon.liquid  (40 calls)
     1.3  snippets/product-card.liquid  (9 calls)
```

`ms` is the time in a file with everything it placed, `self` the time in the file alone, and `calls` how often it was rendered at that place. A snippet placed with `render ... for` counts once for the whole list.

The page is rendered twice and the second render is the one timed, as a running `dev` server holds every file parsed; the first is shown in brackets. Times differ a little from run to run. The page is rendered signed out, with an empty cart.

Timing is added to the one engine `profile` makes. `dev`, `check` and a program that embeds the engine run none of it. From code: `profilePage({ theme, store, path })` and `profileText(result)` in `opensale/profile`.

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

## `init`

```sh
opensale init [theme-dir] [--force]
```

Writes an editable copy of the sample store into `<theme-dir>/store/` (default: the current folder): `store.json` and the pictures in `files/`. `opensale dev <theme-dir>` then uses it without `--store`, from any folder. Edit `store.json` to make the catalogue, pages and customers your own ([store.md](store.md)). The pictures are the sample store's AI-generated photographs (made with Higgsfield, showing no real products, brands or people); replace them with your own.

| Option | |
|---|---|
| `--force` | Replace a `store.json` and sample pictures already there. Other files in `store/` are left alone. |

Without `--force` it refuses, with status 1, when `store/store.json` exists. It also refuses a theme folder that does not exist.

```
$ opensale init ./my-theme
Sample store written to /path/to/my-theme/store: store.json and 18 pictures in files/.
opensale dev my-theme uses it from now on. Edit store.json to make the products, pages and customers your own,
then check it with: opensale validate --store my-theme/store
```

Theme upload tools usually only take the theme's own folders (`layout/`, `templates/`, `sections/` and the rest); if yours takes everything, leave `store/` out of what it uploads.

## `validate`

```sh
opensale validate [--store <dir>]
```

Checks `<dir>/store.json` (default `./store`) against the format in [store.md](store.md) and explains each mistake with the file and the JSON path. Exits with status 1 when there are errors and 0 otherwise. `dev` runs the same check when it starts and prints what it finds as warnings.

```
$ opensale validate --store my-store
error    products[0].pric
         Unknown field "pric". Did you mean "price"?
error    products[0].variants[0].price
         Should be a whole number in the currency's smallest unit, such as 1800 for 18.00. Found the text "18.00".
warning  products[0].images[1]
         files/mug-back.jpg does not exist. opensale dev shows a placeholder in its place.

/path/to/my-store/store.json: 2 errors, 1 warning
```

**Errors** are what the engine reads wrongly or not at all: a field the format does not have (with the nearest field name when one is close), a value of the wrong kind, a missing required field, a choice that is not one of its values (`status`, `inventory_policy`, `weight_unit` and the like), a currency that is not a three-letter code, a money format without an amount, and JSON that does not parse. **Warnings** load but are probably not what was meant: a picture missing from `files/` (not checked when the shop has `files_fallback`), a collection listing a product handle no product has, a variant pointing at a picture the product does not have, and an order line whose product is gone and has no `title`, so it is left out.

## Scripts for working on OpenSale itself

| Command | |
|---|---|
| `npm run dev` | `dev` with the Maren theme and the sample store, straight from the TypeScript source. |
| `npm run build` | Compile `src/` to `dist/`. |
| `npm test` | Run the test suite. |
| `npm run typecheck` | Type-check without writing files. |
| `npm run compat` | Regenerate `compat/COMPATIBILITY.md` against the reference commit it records. The reference data is downloaded into `reference/<commit>/` the first time. `-- --latest` moves the report to the newest reference commit; `-- --check` writes nothing and exits 1 when the report is stale or coverage fell. |
| `npm run sweep -- --store <store-dir> <theme-dir>...` | Check and render several themes on every page type, as a visitor and in design mode, and list what fails. Account pages are rendered signed in as the store's first sample customer, with one order page per order. `--locale <code>` also renders each page in that language. |
| `npm run themes:fetch` | Download the free themes their maker publishes on GitHub into the theme cache (see [themes.md](themes.md#sweeping-real-themes)). `-- --from <dir> --as <name>` copies a theme folder already on your machine into the cache. |
| `npm run sweep:themes` | Render every template of every theme in the theme cache against the sample store and write `compat/themes.md`, with a count of the account pages that rendered signed in. `-- <name>...` sweeps only those themes and replaces only their rows and details in `compat/themes.md`, keeping the other themes' rows and adding a line that names the rows a partial sweep updated; a full run writes the whole report again and drops that line. |
| `npm run notices` | Write `THIRD_PARTY_NOTICES.md` from `package-lock.json` and the installed packages. `-- --check` fails when the file is stale. |
