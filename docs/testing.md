# Testing a theme

`opensale dev` is a server a browser test can run against: no account, no network, the same store every run. This page covers putting a browser into a known state in one request, and telling a placeholder picture from a real one. Everything here exists only in `opensale dev` (and a server started without an `extension`): a program that embeds the engine never answers these routes.

## Setting the session: `PUT /__opensale/session`

```http
PUT /__opensale/session
Content-Type: application/json

{ "customer": "robin@example.com", "cart": { "items": [{ "variant": "MUG-OAT", "quantity": 2 }] } }
```

Puts the browser that sends it into that state: signed in as the customer, with exactly those items in its cart. The browser is the one whose cookies come with the request, so each browser, or each test with its own browser context, has its own customer and cart, and tests can run side by side.

| Field | |
|---|---|
| `customer` | An email from the store's `customers` signs in as that customer. `null` signs out. Left out, the sign-in is not changed. |
| `cart.items` | Replaces what is in the cart (and its note and attributes). Each item has `variant`, a SKU or a variant id, and `quantity`, a whole number from 1 (default 1). An empty list empties the cart. Left out, the cart is not changed. |

The answer is the state that now holds:

```json
{ "customer": "robin@example.com", "cart": { "item_count": 2, "items": [ … ], "total_price": 3600, … } }
```

`cart` is what `/cart.js` returns. `GET /__opensale/session` returns the same without changing anything.

Nothing is changed unless all of it can be: an email the store does not have, a SKU or id no variant has, a variant that is sold out or not on sale, or a quantity below 1 is answered with 422 and a message naming it:

```json
{ "status": 422, "message": "No variant with the SKU or id \"NOPE-1\" is on sale (cart.items[1])." }
```

A body that is not JSON gets 400, and a request a browser sent from a page of another site gets 403. `customer` needs sample customers, which `opensale dev` always has on; a server started from code needs `sampleCustomers: true`.

## Signing in with a link: `/__opensale/login`

```
/__opensale/login?customer=robin@example.com&return_to=/cart
/__opensale/login?customer=none
```

Signs the browser in (or out, with `none`) and redirects to `return_to`, a path on the same site (default `/account`). Handy where a test can only follow links. An unknown email is answered with 422 and the emails the store has. `/__opensale/customers` is the page that lists them for a person to click.

## With Playwright

Start the preview from the test runner, and give every test its state before it opens a page. `page.request` sends the page's own cookies, so what it sets is what the page then sees.

```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test'

export default defineConfig({
  fullyParallel: true,
  use: { baseURL: 'http://127.0.0.1:9292' },
  webServer: {
    command: 'npx opensale dev . --port 9292 --no-live-reload',
    url: 'http://127.0.0.1:9292',
    reuseExistingServer: !process.env.CI,
  },
})
```

```ts
// tests/cart.spec.ts
import { expect, test } from '@playwright/test'

test('a signed-in shopper sees their cart', async ({ page }) => {
  const answer = await page.request.put('/__opensale/session', {
    data: { customer: 'robin@example.com', cart: { items: [{ variant: 'MUG-OAT', quantity: 2 }] } },
  })
  expect(answer.ok(), await answer.text()).toBe(true)

  await page.goto('/cart')
  await expect(page.getByText('Stoneware Mug')).toBeVisible()
})

test('a visitor who is not signed in is asked to sign in', async ({ page }) => {
  await page.request.put('/__opensale/session', { data: { customer: null, cart: { items: [] } } })
  await page.goto('/account')
  await expect(page.locator('form[action$="/account/login"]')).toBeVisible()
})

test('no picture on the product page is a placeholder', async ({ page }) => {
  const placeholders: string[] = []
  page.on('response', (response) => {
    if (response.headers()['x-opensale-placeholder'] === '1') placeholders.push(response.url())
  })
  await page.goto('/products/stoneware-mug')
  await page.waitForLoadState('networkidle')
  expect(placeholders).toEqual([])
})
```

Each test gets a browser context of its own, so the two first tests can run at the same time without seeing each other's cart or sign-in. The SKUs and emails are those of the bundled sample store; with your own store (`--store`, or `opensale init`) use yours. `opensale validate` is a quick first step in CI, so a broken `store.json` fails before any browser starts.

## Without a browser

The same requests work from any HTTP client that keeps cookies:

```sh
curl -c jar -b jar -X PUT http://127.0.0.1:9292/__opensale/session \
  -H 'content-type: application/json' \
  -d '{"customer":"robin@example.com","cart":{"items":[{"variant":"MUG-OAT","quantity":2}]}}'
curl -b jar http://127.0.0.1:9292/cart.js
```

## Placeholder pictures

A `/files/<name>` picture that the store does not have is answered with a placeholder SVG of the size asked for and the header `x-opensale-placeholder: 1` ([cli.md](cli.md#pictures-the-store-does-not-have)). A test can count them, as above, to find pictures missing from `files/`; `opensale validate` lists the ones named in `store.json` without starting anything.
