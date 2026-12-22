# Troubleshooting

Each section names a symptom, what causes it, and what to do. If none fits, [open an issue](#reporting-a-problem).

## "No theme found"

`opensale dev` needs a theme folder: one with `layout/theme.liquid` in it. Run it with the folder's path, for example `npx opensale dev ./my-theme`. If the folder you named holds theme folders, the message lists them. To try OpenSale without a theme of your own, run it on the bundled sample theme it suggests.

## My theme looks wrong

Start with the two places OpenSale reports problems:

1. **The theme check.** Run `npx opensale check ./my-theme` and clear what it lists. An unknown filter or a missing snippet often explains a gap on the page.
2. **The terminal.** Each request is logged, with every Liquid error beneath it on a line starting with `!`:

   ```
   GET / 200 12ms
     ! layout/theme.liquid:1: tag "unknowntag" not found
   ```

Then open the browser's developer tools and look at the console and the network tab for failed requests.

If nothing is reported, the difference usually comes from one of these:

| Cause | What to do |
|---|---|
| **Different content.** The sample store has 9 homewares products. A theme set up for a real shop expects its own products, collections, menus and metafields. | Import your products with `opensale import` ([Getting started](getting-started.md#use-your-own-products)). Add menus, pages and metafields to `store.json` ([store.md](store.md)). |
| **Different settings.** The theme editor saves its choices in `config/settings_data.json` and in the JSON files under `templates/` and `sections/`. A theme folder without the latest copies shows the defaults. | Download the theme again with its current settings and templates, and preview that folder. |
| **An app block or app embed.** Apps are not part of OpenSale; their blocks render nothing. | `check` lists each one as `app-block` or `app-embed`. Nothing to fix in the engine: test those parts where the app runs. |
| **A feature outside the theme.** Checkout, wallet buttons, customer accounts and analytics scripts are not here. | Test them where the theme will run. [compatibility.md](compatibility.md#known-gaps) lists the gaps. |
| **A script that drops the port.** Some theme scripts rebuild addresses from the hostname alone, so in-page requests to `127.0.0.1` miss `:9292`. | Serve the preview on a standard port behind a [proxy](#running-behind-a-proxy). |
| **A licence check.** Some commercial themes check a licence with their vendor and switch features off elsewhere. | OpenSale does not interfere with that. Ask the theme's vendor. |

### How to compare

Put the two side by side with the same content and settings: the theme on the store it was built for, and OpenSale with your products imported and the theme's current `settings_data.json`. Compare one page type at a time (home, product, collection, cart, search). Note the first thing that differs, not every difference: one missing snippet can shift a whole page.

### What to report

Open a [Theme renders wrong](https://github.com/loperdev/opensale-docs/issues/new?template=theme-renders-wrong.yml) issue with:

- the theme's name and version (most themes record them in `config/settings_schema.json`, under `theme_info`);
- the page's path, such as `/products/stoneware-mug`;
- what you expected and what you saw, with a screenshot of each if you can;
- the output of `npx opensale check ./my-theme --json`;
- any `!` lines from the terminal and errors from the browser console;
- the OpenSale version: `npx opensale --version`.

Do not attach the theme's files unless its licence lets you share them. Its name and version are usually enough.

## A page shows the 404 page

The terminal says why. Look at the lines under the request:

```
GET /pages/about 404 1ms
  ! No template for "page" (templates/page.json or .liquid)
```

| Cause | What to do |
|---|---|
| **No template for that page type.** The theme lacks `templates/page.json` (or `.liquid`), as above. | Add the template, or test a page type the theme has. |
| **No record with that handle.** `/products/<handle>`, `/collections/<handle>`, `/pages/<handle>` and `/blogs/<blog>/<article>` must name something in the store. A handle left out of `store.json` is made from the title: "Linen Apron" becomes `linen-apron`. | Check the handle in `store.json`. The sample store's product handles include `stoneware-mug`. |
| **An app's address.** Paths such as `/apps/…` are served by apps on a real shop. | Nothing to fix here; OpenSale has no apps. |
| **Customer account pages.** `/account/…` renders the theme's `customers/*` templates. A theme without them shows the 404 page there, signed in or not. | Expected for themes that leave accounts to the platform. A theme that has them shows the sign-in page until you sign in as a sample customer: see [Preview account pages](getting-started.md#preview-account-pages). |
| **A language prefix.** `/fr/…` works only when that language is in `shop.locales` in `store.json`. | See [localisation.md](localisation.md). |

[themes.md](themes.md#how-a-page-is-rendered) lists every address OpenSale answers. A theme with no `layout/theme.liquid` gets an error page on every address: "Layout not found: layout/theme.liquid". Point `dev` at the folder that holds `layout/`.

## An object or filter is not supported

`check` reports both without rendering anything:

```
layout/theme.liquid
  undefined filter: shout, file:/path/to/my-theme/layout/theme.liquid, line:5, col:1
  what to do: Fix or remove the line it names. Until then that part of the page shows an error in place of its output.
templates/page.liquid
  line 2 reads "checkout", an object the engine does not provide
  what to do: It reads as empty here. Remove it, or show the same thing with a theme setting or a custom field.
```

With `--json`, an unknown tag or filter has `"kind": "error"` and `"severity": "error"`, and an object the engine lacks has `"kind": "object"` and `"severity": "warning"`. What happens on the page:

- **An unknown tag** shows an error in place of that part of the page. The rest renders.
- **An unknown filter** passes its input through unchanged while rendering. Only `check` tells you.
- **An unknown object** reads as empty.

[compat/COMPATIBILITY.md](../compat/COMPATIBILITY.md) lists every tag, filter, object and property the engine has against the published reference for the theme format, and names the ones it lacks. If a theme needs one of them, [open an issue](#reporting-a-problem) naming it and the theme.

`check` reads objects by their top-level name only, so a missing property such as `shop.features` is not reported. It reads as empty.

## Images are not resized

Pictures are resized by the optional package `sharp`. When it cannot load, OpenSale sends every picture at its original size and says so once in the terminal, on the first picture asked for:

```
Pictures are sent at their original size: the sharp package could not be loaded (Cannot find package 'sharp' imported from …).
```

| Cause | What to do |
|---|---|
| Optional packages were left out (`npm install --omit=optional`, or `optional=false` in `.npmrc`). | Run `npm install sharp` in the same project. |
| `sharp` has no prebuilt build for the machine. It ships builds for macOS (Apple silicon and Intel), Linux on glibc and on musl (x64 and arm64, plus other architectures on glibc) and Windows (x64, x86 and arm64). | Use one of those, or accept original sizes: pages still render. |
| The package was installed on another operating system, for example on a Mac and then copied into a Linux container. | Run `npm install` again inside the system that runs OpenSale. |
| `OPENSALE_IMAGES=off` is set. The terminal says "resizing is switched off". | Unset it. |

Some pictures are never resized, by design: SVG, moving GIF and WebP, files over 25 MB or 50 million pixels, and pictures at another site (an absolute `http(s)` address in the catalogue, as `import` writes). Imported products keep their image links, so their pictures load at whatever size the other site sends. To resize them, download the pictures into `my-store/files/` and name them in `store.json`.

## The port is in use

```
listen EADDRINUSE: address already in use 127.0.0.1:9292
```

Another program, often an OpenSale started earlier, holds the port. Either stop it, or pick another port:

```sh
npx opensale dev ./my-theme --port 9293
npx opensale dev ./my-theme --port 0      # any free port; the address is printed
```

To see what holds the port: `lsof -iTCP:9292 -sTCP:LISTEN` on macOS and Linux, `netstat -ano | findstr :9292` on Windows.

## Live reload is not working

The browser reloads through a small script OpenSale adds to `{{ content_for_header }}`. It listens at `/__opensale/events`.

| Cause | What to do |
|---|---|
| The layout does not print `{{ content_for_header }}`. | Add it inside `<head>` in `layout/theme.liquid`. Every storefront layout should have it. |
| The server was started with `--no-live-reload`. | Start it without. |
| The server was restarted while the page was open. | The page reconnects on its own and reloads on the next change. Reload once by hand to see the current state. |
| The files are on a network drive, in a container's mounted folder, or on Windows reached from WSL (`/mnt/c/…`). File change events may not arrive there. | Keep the theme on a local disk of the system that runs OpenSale. |
| A proxy holds back the event stream. | See [Running behind a proxy](#running-behind-a-proxy). |

Changes to the store folder reload the page too. If `store.json` no longer parses, the error is printed with a `!` and the previous catalogue stays in use until the file is fixed.

## Running behind a proxy

OpenSale listens on `127.0.0.1` by default. A proxy on the same machine can reach it as it is. A proxy elsewhere, such as in another container, needs `--host 0.0.0.0`.

- **Pass the `Host` header through.** Full addresses OpenSale writes into pages, such as the canonical link, are built from it. A host name must be letters, digits, dots and hyphens; one with an underscore is refused with `400 Bad Host header.`
- **When the proxy serves HTTPS, start OpenSale with `--trust-proxy` and have the proxy send `X-Forwarded-Proto: https`.** Full addresses OpenSale writes into pages (the canonical link, `shop.url`, language alternates, gift card links) then start with `https://`, and the cart cookie is marked `Secure`. Without `--trust-proxy` the header is ignored, whoever sends it, and full addresses start with `http://`. Most links within the site are paths without a host, and are not affected either way. If several proxies append to the header, the last entry, from the proxy nearest OpenSale, counts. A program embedding the server passes `trustProxy: true` to `startServer` instead.
- **Do not buffer the event stream.** Live reload uses server-sent events at `/__opensale/events`. A proxy that buffers responses (nginx does by default) delays them; switch buffering off for that path.
- **Framing.** Pages may be shown in a frame on the same site only. To show them inside another page, such as an editor's webview, pass the sources with `--frame-ancestors`, as in `--frame-ancestors "'self' vscode-webview: vscode-file://vscode-app"`.

## Windows

These notes come from the code. Windows is not yet part of the test runs, so reports from Windows users are welcome.

- OpenSale needs Node.js 22.2 or newer there too. Keep the theme on a local disk so live reload sees changes.
- `sharp` has Windows builds for x64, x86 and arm64.
- In PowerShell, quote `--frame-ancestors` values as shown above: double quotes outside, single quotes inside.

## Reporting a problem

- A theme renders differently from where it was built: the [Theme renders wrong](https://github.com/loperdev/opensale-docs/issues/new?template=theme-renders-wrong.yml) template.
- Anything else that is broken: the [Bug](https://github.com/loperdev/opensale-docs/issues/new?template=bug.yml) template.
- Questions: [GitHub Discussions](https://github.com/loperdev/opensale-docs/discussions).
