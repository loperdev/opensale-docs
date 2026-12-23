# OpenSale

> This repository holds the documentation for the `opensale` package and its issue tracker. Report a theme that renders wrong or a bug under [Issues](https://github.com/loperdev/opensale-docs/issues), and ask questions in [Discussions](https://github.com/loperdev/opensale-docs/discussions). The package's source code is not public yet.

Preview a Liquid storefront theme on your own machine with one command, against a sample store or your own products.

![Demo, about 30 seconds: a theme's templates/index.json open in VS Code with the OpenSale preview beside it showing the storefront from the sample store; the hero heading setting is changed to "Handmade for slow mornings", and on save the preview reloads with the new heading; a typo in a section type is saved, the Problems panel lists it on line 23, and fixing it clears the problem](https://raw.githubusercontent.com/loperdev/opensale-docs/main/media/demo.gif)

## Quick start

1. Install [Node.js](https://nodejs.org) 22.2 or newer.
2. In a terminal, run:

   ```sh
   npx opensale dev ./my-theme
   ```

3. Open http://127.0.0.1:9292. Edit any file in the theme and the browser reloads.

No account, no network and no build step. `./my-theme` is any folder in the common Liquid theme layout (`layout/`, `templates/`, `sections/`, `snippets/`, `blocks/`, `config/`, `locales/`, `assets/`). Without a theme of your own, try one of the bundled ones: see [Getting started](docs/getting-started.md#try-a-bundled-theme).

## What you get

- **Live reload.** Save a theme file or a store file and the page refreshes.
- **A sample store.** A small homewares shop with 9 products, 3 collections, pages, a blog, a gift card and a sample customer with four orders, used when you name no store. Every page type renders: home, product, collection, search, cart, pages, blog, article, gift card, password and 404.
- **A big test catalogue.** `opensale demo` writes a generated store of any size up to 5,000 products, with options, up to 30 variants, sale prices, stock from sold out to plenty, vendors, types, tags and dates, so pagination, filters and sorting have something to work on. The same seed writes the same store.
- **Account pages, signed in.** Sample customers sign in at `/account/login` with any password, or `--customer <email>` shows every page signed in, so the account, order and address templates render with real-looking orders.
- **Your own products.** `opensale import` turns a product export CSV into a store folder.
- **Theme check.** `opensale check` lists what the engine cannot run, file by file, with one line on what to do. `--json` gives the same for editors and CI.
- **Image resizing.** `image_url` and the other image filters get real resized pictures, in WebP or AVIF where the browser takes them.
- **The endpoints theme scripts call.** Cart, product JSON, predictive search, recommendations and section rendering all answer.
- **Finished-looking previews.** A picture the store data names but does not have shows as a placeholder of the right size, and `/__opensale/customers` signs you in as any sample customer in one click. `opensale init` writes an editable sample store into your theme; `opensale validate` explains mistakes in `store.json`, with "did you mean" hints.
- **Ready for the strict Liquid parser.** `opensale check` also lists what a strict Liquid parser refuses, and `check --fix` rewrites what it can without changing the page. `--format github` annotates pull requests.
- **Profiling.** `opensale profile /collections/all` times every section, block and snippet of a page.
- **End-to-end tests.** `PUT /__opensale/session` puts a browser in the state a test needs (a customer, a cart) in one request; each browser keeps its own.
- **Apps.** `opensale dev --app ./my-app` serves a local GraphQL Admin API with installs and signed webhooks, runs the app's Functions on a local checkout, and shows its checkout UI extensions.

```sh
npx opensale dev ./my-theme --store ./my-store    # your theme, your products
npx opensale check ./my-theme                     # what the engine cannot run
npx opensale import products.csv --out ./my-store --currency GBP
npx opensale demo --out ./demo-store --products 300 # a big generated store to test with
npx opensale dev ./my-theme --customer robin@example.com   # every page signed in as the sample customer
npx opensale check ./my-theme --fix               # rewrite what a strict Liquid parser refuses
npx opensale profile / --theme ./my-theme         # where a page spends its time
npx opensale dev ./my-theme --app ./my-app        # your app's Admin API, webhooks, Functions and checkout
```

## Compatibility

OpenSale was tested against the 24 free themes from the largest Liquid theme store, plus a local copy of one of them. Every template of all 25 rendered: 627 pages and 4,758 renders with 0 Liquid errors. Every theme passed all 10 content checks, which ask whether a page shows what it is for (the product page shows the product with a form that buys it, the collection page lists its products, no page prints Liquid as text, and so on).

The Liquid language itself is measured two ways: 92.1% of the applicable cases of the public Liquid language test suite pass, and on 3,779 templates written for the purpose, 97.0% render the same as the open-source reference implementation ([details](docs/compatibility.md)).

What is not there: real payments (the local checkout charges nothing) and customer accounts with a real customer system behind them (sample customers are for previewing). Some theme features rely on these. [docs/compatibility.md](docs/compatibility.md) has the method, the results and the known gaps. The raw results are in [compat/themes.md](compat/themes.md) and coverage of the theme format in [compat/COMPATIBILITY.md](compat/COMPATIBILITY.md).

## Documentation

- [Getting started](docs/getting-started.md): install, first preview, your own products, checking a theme
- [Troubleshooting](docs/troubleshooting.md): a theme looks wrong, a page 404s, images, ports, live reload, proxies
- [Compatibility](docs/compatibility.md): how it is measured, results and known gaps
- [Command line](docs/cli.md): every command and option
- [Themes](docs/themes.md): how pages are rendered, search and filters, images, the theme check and limits
- [The store folder](docs/store.md): the `store.json` format
- [Languages, countries and currency](docs/localisation.md)
- [Embedding the engine](docs/embedding.md): building another program on OpenSale
- [Testing](docs/testing.md): end-to-end tests against the preview, with a Playwright example
- [Strict Liquid](docs/strict-liquid.md): what a strict parser refuses and what `check --fix` rewrites
- [Apps](docs/apps.md): the local Admin API, installs, webhooks, Functions and checkout UI extensions

The [VS Code extension](https://marketplace.visualstudio.com/items?itemName=opensale.opensale) previews the theme beside your code and shows theme problems in the Problems panel: search for "OpenSale" in VS Code's Extensions view.

## Your themes

OpenSale downloads no theme. You bring your theme, and you are responsible for having the right to use it this way: read the licence that came with it. Some commercial themes check a licence and switch features off elsewhere; OpenSale does nothing to defeat that.

## Use it as a library

```ts
import { startServer, checkTheme } from 'opensale'

const dev = await startServer({ theme: './my-theme', store: './my-store', port: 0, quiet: true })
const html = await (await fetch(dev.url + '/products/stoneware-mug')).text()
await dev.close()

const { issues } = checkTheme('./my-theme')
```

See [docs/embedding.md](docs/embedding.md) for the server's hooks and the other entry points.

## Licence

OpenSale is released under the [Functional Source License, Version 1.1, MIT Future License](LICENSE) (FSL-1.1-MIT). Copyright Fyltre Ltd. In plain words:

- You may use it, change it, and use it in paid work for your clients, for free.
- You may not use it to build a product or service that competes with OpenSale.
- Each release becomes available under the MIT licence two years after it is published.

The bundled sample themes (Maren and Maison) are different: they are MIT licensed, so you can use them freely as a starting point for your own or your clients' themes. Each has its own LICENSE file. The [LICENSE](LICENSE) file is the binding text. Third-party packages keep their own licences: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The optional image resizer, sharp, installs libvips under the LGPL-3.0; its licence texts are in [licenses/](licenses).

