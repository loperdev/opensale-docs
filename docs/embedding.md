# Embedding the engine in a host

`opensale dev` is one program built on the engine. Another program, called the host here, can be built on it too: it starts the same server, chooses the theme and the store data for each request, answers routes of its own, and takes over the few things the dev server keeps in memory or on the local disk. The host's own concerns stay in the host; the engine knows only the interfaces on this page.

Every hook is optional. A server started without an `extension` behaves exactly as `opensale dev` does, and each hook left out falls back to that behaviour.

## What to import

The package names its entry points; anything else in `dist/` is private and may change.

| Import | Holds |
|---|---|
| `opensale` | `startServer`, `Renderer`, `Theme`, `CachedTheme`, `Store`, `Cart`, `createEngine`, `checkTheme`, `importProductsCsv`, `watchReads`, and the types of the hooks below |
| `opensale/server` | the server, `ServerExtension`, `PagePlan`, `KeptPage`, `CartShelf`, `RequestInfo`, `Refusal`, limits and request helpers |
| `opensale/render` | `Renderer` and `RendererOptions` |
| `opensale/theme`, `opensale/cache` | theme files, and the cached theme with read tracking |
| `opensale/store/*` | store data, catalogue, cart, customers, search, locale, countries, metafields |
| `opensale/liquid/*` | the Liquid engine, filters and tags |
| `opensale/images`, `opensale/image-size`, `opensale/disk-store` | resized pictures, `ImageStore`, and the store on disk |
| `opensale/check`, `opensale/import`, `opensale/commands` | the theme check, the CSV import, and the developer commands |
| `opensale/cookies`, `opensale/util` | cookie names and small helpers |

## Starting a server with an extension

```ts
import { CachedTheme, Renderer, Store, startServer } from 'opensale'

const renderer = new Renderer(new CachedTheme('/srv/theme'), new Store('/srv/store'), { liveReload: false, samples: false, hideErrors: true })

const server = await startServer({
  theme: '/srv/theme',
  port: 8080,
  extension: {
    renderer: () => renderer,
    handle: async (req, res, info) => false,
  },
})
```

`renderer` and `handle` are required. `renderer(req, url)` returns the renderer for a request, which is how a host serves more than one theme or store from one server. `handle(req, res, info)` runs before the engine's own routes and returns true when it answered.

Behind a proxy that serves HTTPS, pass `trustProxy: true` and have the proxy send `X-Forwarded-Proto`. Without it the server removes that header from every request before `prepare` or anything else sees it, so `overHttps(req)` from `opensale/cookies` is false, cookies are not `Secure` and full addresses in pages start with `http://`. The `head` hook is told the `protocol` too.

With an extension the server stops behaving like a preview: files are sent with long cache lifetimes, a visitor who only looks is given no cart cookie, a language or country change posted from another site is refused, error pages do not show details, and the theme folder is not watched.

## The hooks

All are members of `ServerExtension` (`src/server.ts`).

| Hook | Called | Default without it |
|---|---|---|
| `prepare(req, url)` | first, and awaited, before anything else looks at the request | nothing |
| `refuses(req, url)` | after `prepare`; true answers 404 | nothing is refused |
| `clientKey(req)` | for the rate limit | the address of the connection |
| `renderer(req, url)` | once per request | required |
| `handle(req, res, info)` | before the engine's routes | required |
| `customerId(req)` | when a page is rendered | no one is signed in |
| `carts(req)` | when a cart is read or started | carts are held in the server's memory |
| `pages(req, info, country)` | before a page is rendered for a visitor with no cart and no sign-in | every page is rendered for its visitor |
| `images(req)` | when a picture is asked for at another size | the folder in the image settings |
| `passwordOnly(req)` | when a file is sent | files may be kept by shared caches |
| `staticPath(pathname)` | for the rate limit and the frame policy | only `/assets/`, `/files/` and `/__opensale/` are files |
| `uncompressed(req, pathname)` | before an answer is compressed | only account, checkout and order pages are sent as they are |
| `missing(req, res, info)` | when a page is about to be answered with 404 | the theme's 404 page |
| `settle(req, used)` | when an answer is complete, before it is sent | the answer is sent at once |
| `shutdown()` | by `close()`, after the last request finished | nothing |

### Carts: `CartShelf`

```ts
interface CartShelf {
  cart(token: string): Cart | undefined
  addCart(token: string, cart: Cart): void
}
```

The token is the value of the visitor's cart cookie. `carts(req)` returns the shelf for a request, so a host with several stores keeps their carts apart. Both methods are synchronous: a host that keeps carts somewhere slow loads what a request needs in `prepare` and stores what changed in `settle`.

### Storing what a request changed: `settle` and `shutdown`

`settle(req, used)` is given the cart the request used, if it used one, and returns a promise or null. The end of the answer is held back until the promise resolves, so the visitor's next request finds what this one changed wherever it lands. If the promise rejects, the connection is closed instead of sending an answer that claims the change was made.

`shutdown()` runs at the end of `close()`, once requests in flight have finished, for anything still held in memory.

### Pages shared between visitors: `PagePlan`

The engine has no page cache of its own; `pages` lets a host supply one. It is asked only for a visitor who is not signed in, has nothing in their cart and is being sent no cookie. It returns:

- `'off'`: no pages are kept. Nothing is added to the answer.
- `null`: this page is rendered for this visitor. The answer carries `X-OpenSale-Cache: bypass`.
- a `PagePlan`: the page may be shared.

```ts
interface PagePlan {
  query: URLSearchParams
  sharedSeconds: number | null
  get(): KeptPage | undefined
  once<T>(work: () => Promise<T>): Promise<T>
  put(page: { body: string; type: string }, files: FilesRead): KeptPage
  addEncoded(page: KeptPage, encoding: 'br' | 'gzip', bytes: Buffer): void
}

interface KeptPage {
  body: Buffer
  type: string
  etag: string
  encoded: Partial<Record<'br' | 'gzip', Buffer>>
}
```

A plan is the host's cache seen from one request: the host decides the key, the lifetime and the size. The server calls `get()`; a kept page is sent with `X-OpenSale-Cache: hit`. Otherwise it renders inside `once`, so visitors who ask at the same moment share one render, with an empty cart and with `query` in place of the address's own parameters (a host leaves out those that change nothing on the page, such as campaign tags). A page that rendered whole, with status 200 and no warnings, is given to `put` and sent with `X-OpenSale-Cache: miss`; any other is sent to this visitor alone as a bypass.

`sharedSeconds` says whether a cache in front of the server may keep the page: a number sends `Cache-Control: public, max-age=0, s-maxage=<n>, stale-while-revalidate=<n>` and `Vary: Cookie`; null sends `private, no-cache`. Either way the browser asks again each time and is answered 304 when the page has not changed.

### Knowing when a kept page is stale: read tracking

`put` is given the files the render read, from `opensale/cache`:

```ts
const { value, files } = await watchReads(() => renderer.page(request))
unchanged(files) // false once any of them was edited, added or removed
```

`files` maps each path to a stamp of the file as it was read, or null for one that was missing. `CachedTheme` notes every theme file it reads. A host that reads files of its own while rendering (store data, settings) calls `noteRead(file, fileStamp(file))` for each, and they are tracked the same way. A typical `get()` drops a kept page when `unchanged(files)` is false.

### Resized pictures: `ImageStore`

```ts
interface ImageStore {
  get(key: string): Promise<Buffer | null>
  put(key: string, bytes: Buffer): Promise<void>
  delete(key: string): Promise<void>
  list(prefix: string): Promise<{ key: string; size: number; modified: number }[]>
}
```

Pictures made at other sizes are kept under keys starting `cache/images/`. `images(req)` returns the store for a request; null, or no hook, uses the `DiskStore` on the folder in the image settings. The engine holds each store to a number of variants for one original and to a size in all, deleting the oldest, so return the same object for the same place each time: the bookkeeping is kept per store object.

### Paths and compression

`staticPath(pathname)` names paths of the host's own that serve files: they are not counted against the rate limit and get no frame policy. `uncompressed(req, pathname)` names answers that carry a secret beside text the requester can choose, where the size of a compressed answer could give the secret away; the engine already leaves account, checkout and order pages uncompressed. Both are called before `prepare`, with the request as it arrived.

`passwordOnly(req)` is true while the site is closed to visitors without a password. Files are then sent as `private, no-cache`, so no shared cache keeps them.

## Renderer options for a host

`RendererOptions` (`src/render.ts`) is where a host supplies what templates read: `customers`, `cartPricing`, `policies`, `countries`, `backInStock`, `head`, `themeInfo`, `designMode` and `bodyEnd`. Two change what a preview does for a site with real visitors:

- `hideErrors: true`: a part of a page that fails prints nothing instead of an error. The warning is still reported through `onWarning`.
- `samples: false`: no sample data is shown where the store has none of its own. Without it, `/gift_cards/sample` shows a made-up gift card so the page can be previewed.

`new CachedTheme(root, overlay)` takes a map of theme-relative path to contents that wins over the files on disk, for showing changes that are not saved yet.

## The developer commands in a host's own program

A host with a command-line program of its own can offer `dev`, `check` and `import` without copying them:

```ts
import { COMMAND_OPTIONS, COMMAND_USAGE, runCommand } from 'opensale/commands'

await runCommand(process.argv.slice(2), myHelpText)
```

`runCommand` runs the command the arguments name and prints the help text for one it does not know. `COMMAND_USAGE` and `COMMAND_OPTIONS` are the engine's own help for the three commands, for a host to put in its help.

## What a host must not expect

- The engine keeps no orders, payments or accounts. Routes for them belong in `handle`.
- The sample customers in `store.json` are for previewing account pages in `opensale dev`, which turns them on with `sampleCustomers`. A server started with an `extension` ignores that option: `/account/login` takes no posts, no sample-customer cookie is read or written, and `RendererOptions.customers` stays whatever the host passes. A host's visitors are signed in only by its own `customerId` hook.
- The preview helpers of `opensale dev` are off: an account page with no template is the 404 page rather than a list of sample customers, a missing `/files/` picture is a 404 rather than a placeholder, and `/__opensale/customers`, `/__opensale/login` and `/__opensale/session` are not answered.
- The `app` option, which `opensale dev --app` sets to serve an Admin API, installs, webhooks, the app's Functions and a local checkout for developing an app ([apps.md](apps.md)), is ignored with an `extension`: `/admin/…` and `/checkout` are answered as they are without it.
- `POST /password` on the engine lets anyone in and `/checkout` shows a placeholder: a host that has a password or a checkout answers those paths in `handle`, which runs first.
- Hooks are called for every request, several of them before `prepare`. They should be cheap and must not throw for an unknown request.
