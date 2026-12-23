# Developing an app

`opensale dev --app <dir>` serves, beside the storefront, the parts of a commerce platform an app's backend talks to: a GraphQL Admin API over the store, installs and access tokens, signed webhooks, and the page an embedded app is framed in. It also runs the app's [Functions](#functions) on every cart and shows its [checkout UI extensions](#checkout-ui-extensions) on a [local checkout page](#the-local-checkout). It works with apps built for Shopify's Admin API (version `2026-10`), with no account and no network.

It is for developing and testing an app on your own machine. It is not a place to run an app for real merchants: nothing is saved between runs, and the only check on who is asking is the tokens it hands out itself.

## Quick start

```sh
# 1. The app, running as it usually does, with a secret of your choosing
SHOPIFY_API_SECRET=local-secret npm run dev          # say it listens on http://localhost:3000

# 2. The store, the Admin API and the webhooks
SHOPIFY_API_SECRET=local-secret opensale dev ./my-theme --app ./my-app --app-url http://localhost:3000
```

```
  OpenSale  http://127.0.0.1:9292
  theme     /work/my-theme
  store     /work/my-theme/store
  app       Stock Sync at http://localhost:3000 (/work/my-app/shopify.app.toml)
  admin API http://127.0.0.1:9292/admin/api/2026-10/graphql.json
  access token  <the access token printed at start-up>
  scopes    write_inventory, write_products
  embedded  http://127.0.0.1:9292/admin/apps/stock-sync
  webhooks  orders/create, products/update
```

The printed token works at once, before the app has an install flow:

```sh
curl http://127.0.0.1:9292/admin/api/2026-10/graphql.json \
  -H 'X-Shopify-Access-Token: <the access token printed at start-up>' \
  -H 'Content-Type: application/json' \
  -d '{"query":"{ shop { name } products(first: 3) { nodes { id title totalInventory } } }"}'
```

What a mutation changes shows on the storefront on the next page load, and is told to the app by webhook. Changes live in memory: they are gone when the server stops, and catalogue changes are also gone when `store.json` is edited and read again. Orders placed at the local checkout, webhook subscriptions and tokens outlast a reload of the store.

## What the app is read from

`--app <dir>` names the folder holding the app's `shopify.app.toml`. These are read from it, and each can be given on the command line instead:

| From the file | Option | |
|---|---|---|
| `client_id` | `--api-key <id>` | Also `SHOPIFY_API_KEY`, from the environment or a `.env` in the app folder. |
| | `--api-secret <secret>` | The client secret is never in the file. Also `SHOPIFY_API_SECRET`, from the environment or a `.env` in the app folder. Any text will do, as long as the app is started with the same one. |
| `application_url` | `--app-url <url>` | Where the app runs. Webhooks with a path for an address go under it. |
| `[access_scopes] scopes` | `--scopes <list>` | What the app may do. |
| `[auth] redirect_urls` | | Where an install may send the merchant back. With none, anywhere under the app's address. |
| `[[webhooks.subscriptions]]` (`topics`, `uri`) | | Webhooks sent from the start. |
| `name`, `handle` | | Shown on the install page; `handle` is the address of the embedded page. |

`--access-token <token>` sets the token that works from the start (one is made up otherwise), and `--shop-domain <name>` what the shop is called in tokens and webhook headers (the address the server is reached at otherwise). The server refuses to start, with a line on what to add, when there is no client id, secret or app address.

## The Admin API

`POST /admin/api/2026-10/graphql.json` with the header `X-Shopify-Access-Token`. Any version in the address is answered, always as `2026-10`, which the `X-Shopify-API-Version` response header says. A missing or unknown token is a 401.

IDs are global IDs (`gid://shopify/Product/123`). Lists are connections with `first`, `after`, `last`, `before`, `reverse`, `sortKey`, `edges`, `nodes` and `pageInfo`, 250 at most a page. Mutations answer with `userErrors` (`field`, `message`, and `code` where the real API has one). Money is read from the store's whole minor units.

| | Queries | Mutations |
|---|---|---|
| Products | `product`, `productByHandle`, `productByIdentifier`, `products`, `productsCount`, `productVariant`, `productVariants`, `productVariantsCount` with options, variants, media, price ranges, collections, metafields | `productCreate`, `productUpdate`, `productDelete`, `productOptionsCreate`, `productVariantsBulkCreate`, `productVariantsBulkUpdate`, `productVariantsBulkDelete`, `productCreateMedia`, `productDeleteMedia`, `tagsAdd`, `tagsRemove` |
| Collections | `collection`, `collectionByHandle`, `collectionByIdentifier`, `collections`, `collectionsCount` | `collectionCreate`, `collectionUpdate`, `collectionDelete`, `collectionAddProducts`, `collectionRemoveProducts` |
| Customers | `customer`, `customerByIdentifier`, `customers`, `customersCount` with addresses, orders, metafields | `customerCreate`, `customerUpdate`, `customerDelete`, `tagsAdd`, `tagsRemove` |
| Orders | `order`, `orders`, `ordersCount` with line items, totals, addresses, customer, fulfillments | `orderUpdate` (note, tags, email, custom attributes), `orderMarkAsPaid`, `tagsAdd`, `tagsRemove` |
| Inventory | `inventoryItem`, `inventoryItems`, `inventoryLevel`, `location`, `locations`, `locationsCount` | `inventoryAdjustQuantities`, `inventorySetQuantities`, `inventoryItemUpdate` |
| Metafields | `metafield` and `metafields` on products, variants, collections, customers, orders and the shop | `metafieldsSet`, `metafieldsDelete` |
| Shop and app | `shop`, `app`, `currentAppInstallation` (with `accessScopes`), `publicApiVersions`, `node`, `nodes` | |
| Webhooks | `webhookSubscription`, `webhookSubscriptions`, `webhookSubscriptionsCount` | `webhookSubscriptionCreate`, `webhookSubscriptionUpdate`, `webhookSubscriptionDelete` |

Not there: `productSet`, bulk operations, collections made by rules, product publishing to channels, metafield and metaobject definitions, creating, cancelling, fulfilling or refunding orders, draft orders, discounts, files, more than one location, markets, and the REST Admin API. A field or mutation that is not there is answered as an unknown field, as a GraphQL server answers one, so a client fails loudly rather than quietly.

### Searching

The `query:` argument of a list takes the search syntax: `title:mug`, `sku:"MUG-OAT"`, `tag:sale AND price:>=20`, `-status:draft`, `vendor:Northfold OR vendor:Mill*`, `(a OR b) c`, comparisons on numbers and dates (`updated_at:>2026-01-01`, `inventory_total:<=5`), and bare words, which look in names. A field the list does not know is ignored and named in `extensions.search`, as the real API does.

- products: `id`, `title`, `handle`, `vendor`, `product_type`, `tag`, `status`, `sku`, `barcode`, `price`, `inventory_total`, `gift_card`, `collection_id`, `created_at`, `updated_at`, `published_at`, `published_status`
- variants: `id`, `sku`, `barcode`, `title`, `product_id`, `product_status`, `vendor`, `product_type`, `tag`, `inventory_quantity`
- collections: `id`, `title`, `handle`, `collection_type`, `updated_at`, `product_id`
- customers: `id`, `email`, `first_name`, `last_name`, `phone`, `tag`, `state`, `country`, `accepts_marketing`, `orders_count`, `total_spent`, `created_at`, `updated_at`
- orders: `id`, `name`, `email`, `tag`, `status`, `financial_status`, `fulfillment_status`, `customer_id`, `sku`, `test`, `created_at`, `processed_at`, `updated_at`, `total_price`

### Inventory

The store has one location. An inventory item has the ID number of its variant. `inventoryAdjustQuantities` and `inventorySetQuantities` want what version `2026-10` wants: the `@idempotent(key: "…")` directive on the mutation, and for setting, `changeFromQuantity` (the quantity you believe is there, or `null` to set it regardless). A stale `changeFromQuantity` is the user error `CHANGE_FROM_QUANTITY_STALE`. A repeated key answers what the first call answered and changes nothing.

```graphql
mutation ($input: InventorySetQuantitiesInput!) {
  inventorySetQuantities(input: $input) @idempotent(key: "restock-2026-12-23-a") {
    inventoryAdjustmentGroup { changes { name delta } }
    userErrors { field message code }
  }
}
```

### Cost and throttling

Every answer carries `extensions.cost` with `requestedQueryCost`, `actualQueryCost` and `throttleStatus` (`maximumAvailable`, `currentlyAvailable`, `restoreRate`). An object costs 1, a connection 2 plus its page size times what one item costs, a mutation 10. One query may ask for 1,000 points at most (`MAX_COST_EXCEEDED`). Each token has a bucket of 2,000 points that gets 100 back a second; a query the bucket cannot pay for is answered with status 200 and the error `THROTTLED`, so the back-off code of an app can be tried. The numbers follow the documented rules; they will not match the real API's point for point on every query.

### Scopes

A field asks for the scope the real API asks for: `read_products` for products, variants and collections, `read_customers`, `read_orders`, `read_inventory`, `read_locations`, and the `write_` scope for changing them (which also reads). Tags and metafields need the scope of the record they are on, and a webhook topic the scope of what it tells of. Without it the answer is the `ACCESS_DENIED` error, with `data` null for that field:

```json
{ "message": "Access denied for customers field. Required access: `read_customers` access scope.",
  "extensions": { "code": "ACCESS_DENIED", "documentation": "https://shopify.dev/api/usage/access-scopes" } }
```

The token printed at the start has every scope the app declares.

## Installing and tokens

The flows are those an app already has.

**Authorization code.** Send the merchant to `/admin/oauth/authorize?client_id=…&scope=…&redirect_uri=…&state=…` (add `grant_options[]=per-user` for an online token). A page shows what the app asks for; on yes, the browser goes to `redirect_uri` with `code`, `hmac`, `host`, `shop`, `state` and `timestamp`. `hmac` is HMAC-SHA256, in hex, with the client secret, over the other parameters sorted and written as a query string. When the app is installed with those scopes already, the page is skipped. Then:

```sh
curl -X POST http://127.0.0.1:9292/admin/oauth/access_token \
  -H 'Content-Type: application/json' \
  -d '{"client_id":"…","client_secret":"local-secret","code":"…"}'
# {"access_token":"shpat_…","scope":"write_products"}
```

A code works once, for ten minutes. A scope the app does not declare, a `redirect_uri` that is not the app's and another app's `client_id` are refused with a 400 that says which.

**Token exchange**, for embedded apps: post `grant_type=urn:ietf:params:oauth:grant-type:token-exchange`, `subject_token` (a session token), `subject_token_type=urn:ietf:params:oauth:token-type:id_token` and `requested_token_type` (`urn:shopify:params:oauth:token-type:offline-access-token` or `…:online-access-token`) with the client id and secret to the same address. `expiring=1` gives an offline token that runs out in an hour with a `refresh_token`, which `grant_type=refresh_token` renews. A session token that is not this app's is the 400 `invalid_subject_token`. `grant_type=client_credentials` is answered too.

**Session tokens** are JWTs signed HS256 with the client secret, good for a minute, with the claims `iss`, `dest`, `aud` (the client id), `sub`, `exp`, `nbf`, `iat`, `jti` and `sid`. The embedded page hands them to the app; a test gets one from `GET /__opensale/app/session-token`.

Offline tokens start `shpat_` and online ones `shpua_`. `POST /__opensale/app/uninstall` uninstalls: the app is sent `app/uninstalled`, every issued token stops working and API-made webhook subscriptions go. The token printed at the start keeps working.

## Webhooks

Sent as a POST with a JSON body to every address subscribed to the topic, in `shopify.app.toml` or with `webhookSubscriptionCreate`:

| Topic | Sent when |
|---|---|
| `products/create`, `products/update`, `products/delete` | a product, its variants, options, media or tags change through the API |
| `collections/create`, `collections/update`, `collections/delete` | a collection or what is in it changes |
| `customers/create`, `customers/update`, `customers/delete` | a customer changes |
| `orders/create`, `orders/paid` | an order is placed at the local checkout |
| `orders/updated` | `orderUpdate`, `orderMarkAsPaid`, or tags on an order |
| `inventory_levels/update` | stock changes, through the API or an order |
| `app/uninstalled` | the app is uninstalled |

Headers: `X-Shopify-Topic`, `X-Shopify-Hmac-Sha256` (HMAC-SHA256 of the raw body with the client secret, base64), `X-Shopify-Shop-Domain`, `X-Shopify-API-Version`, `X-Shopify-Webhook-Id` (the same on every try of one delivery), `X-Shopify-Event-Id` (shared by the deliveries one action caused) and `X-Shopify-Triggered-At`. Bodies have the fields webhooks carry (`id`, `admin_graphql_api_id`, `title`, `variants`, `line_items`, …), not every field of the real ones.

An answer that is not a 2xx within five seconds is tried again: eight more times, after 1, 2, 4, 8, 15, 30, 60 and 120 seconds. The real platform spreads its tries over hours; the count is the same. Each try is a line in the terminal, and `GET /__opensale/app/webhooks` lists the subscriptions and the last 200 deliveries with their status and number of tries.

To send one on demand, with a record of the store as its body and no server running:

```sh
$ SHOPIFY_API_SECRET=local-secret opensale app webhook trigger --topic orders/create --app ./my-app
orders/create sent to http://localhost:3000/webhooks: 200 (2168 bytes, X-Shopify-Webhook-Id 3303eb7b-…)
```

It goes where the app's configuration subscribes the topic, else to `/webhooks` under the app's address, or to `--address <url>`. It is tried once and exits 1 when the app does not take it. `--store <dir>` picks the store the record comes from.

## The local checkout

With `--app`, `/checkout` is a checkout page for the cart: contact, delivery address, delivery method, payment method, a discount code box and an order summary. It is where the app's [Functions](#functions) act and where its [checkout UI extensions](#checkout-ui-extensions) are shown. It takes no payment.

Paying places the order: it is recorded as paid with the delivery, the discounts and the address the checkout worked out, its units are taken out of stock, the cart is emptied, and `orders/create`, `orders/paid` and `inventory_levels/update` are sent. The order is then in `orders`, and under its customer when the browser is signed in as a sample customer. Paying is refused, with the messages shown, while a validation Function reports an error, the cart is empty or there is no email.

What the shop offers at checkout is in `checkout.json` in the store folder. Without the file there are two delivery options (Standard at 4.95 and Express at 12.95) and three payment methods (Credit card, Cash on Delivery (COD), Bank transfer).

```json
{
  "delivery_options": [
    { "handle": "standard", "title": "Standard", "price": 495 },
    { "handle": "express", "title": "Express", "price": 1295, "description": "Next working day", "countries": ["GB", "IE"] }
  ],
  "payment_methods": [{ "name": "Credit card" }, { "name": "Cash on Delivery (COD)" }, { "name": "Bank transfer" }]
}
```

Prices are in the currency's smallest unit. An option with `countries` is offered only to those. A payment method's id is `gid://shopify/PaymentCustomizationPaymentMethod/<n>`, counted from 1 in the order of the file, unless it has an `id`.

The panel under the page lists every Function run for the cart on screen, with its input, output and logs. `GET /__opensale/app/checkout.json` is the same checkout as JSON, for tests.

Not worked out: taxes, duties, gift cards, pickup points, several delivery groups (there is one), and which discounts may combine (all that apply are added). An order's lines are the cart's lines at their catalogue prices: what a cart transform Function merged or expanded shows on the checkout page, not in the order.

## Functions

An app's Functions are read from `extensions/*/shopify.extension.toml` (and the folders `extension_directories` names in `shopify.app.toml`): each extension of `type = "function"`, with its `[[extensions.targeting]]` entries (`target`, `input_query`, `export`) and `[extensions.build]` (`path`, `command`). With `dev --app` they run on every cart: the storefront's cart shows the discounts, and the local checkout shows everything.

For each run, the Function's own input query is run against the cart, the buyer and the shop, the result is given to the module, and the output is checked against the documented shape for the target and applied. A run that fails (no module, a trap, output of the wrong shape, more than 5 seconds) changes nothing and is reported in the terminal and in the checkout's panel.

| Function API | Targets | What the output does here |
|---|---|---|
| Product discount | `purchase.product-discount.run` | Takes percentages and fixed amounts off the lines or variants it targets. `FIRST`, `MAXIMUM` and `ALL` are honoured. |
| Order discount | `purchase.order-discount.run` | Takes them off the order subtotal, shared over the lines. |
| Shipping discount | `purchase.shipping-discount.run` | Takes them off delivery options. |
| Discount | `cart.lines.discounts.generate.run`, `cart.delivery-options.discounts.generate.run` | `productDiscountsAdd`, `orderDiscountsAdd` and `deliveryDiscountsAdd`, as above. `enteredDiscountCodesAccept` is read and not acted on. |
| Delivery customization | `purchase.delivery-customization.run`, `cart.delivery-options.transform.run` | Hides, renames and moves delivery options. |
| Payment customization | `purchase.payment-customization.run`, `cart.payment-methods.transform.run` | Hides, renames and moves payment methods. `paymentTermsSet` is accepted and not shown. |
| Cart transform | `purchase.cart-transform.run`, `cart.transform.run` | Merges lines into a bundle, expands a line into parts, and updates a line's title, picture and price. |
| Cart and checkout validation | `purchase.validation.run`, `cart.validations.generate.run` | Shows each error, at the address field its target names or above the form, and blocks paying. |

They run in that order: cart transforms, then discounts on lines and the order, then delivery customizations, delivery discounts, payment customizations and validations.

Not run: every other target, among them the `fetch` targets (which ask for a network call first), pickup point and local pickup generators, fulfillment constraints, order routing and location rules. `opensale app info` says which targets of an app run. A Function with such a target is listed as not run; nothing fails because of it.

### The module

OpenSale runs a built WebAssembly module; it does not compile one. If `[extensions.build] command` is set and there is no module at `path` (default `dist/function.wasm`, then `dist/index.wasm`), the command is run in the extension folder first; `--build` on the `app` commands runs it every time. A Function written in JavaScript therefore needs its own toolchain to have produced the module, or a build command that does.

Both ways a module can be written are served:

- **Standard input and output** (WASI preview 1): the input is written to standard input as JSON, the output is read from standard output, and standard error is the log. The export named by the target is called, or `_start` when the module has only that.
- **The in-memory API** (imports from `shopify_function_v2`): values are read from the input and the output is built with host calls.

A module that imports from anything else is refused with the name of what it asked for. A run is stopped after 5 seconds of wall time (`timeout_ms` changes it); instructions are not counted, so a Function within the limit here may still be over the platform's instruction limit. Memory, input size and output size are reported, not limited.

### The input

The input query is run against a graph built from the store: `cart` (lines with `merchandise`, `cost`, `attribute`, `buyerIdentity` with the customer, `deliveryGroups` with the address and options, `deliverableLines`), `discountNode` / `discount`, `deliveryCustomization`, `paymentCustomization`, `cartTransform`, `validation` (each with `metafield`), `paymentMethods`, `enteredDiscountCodes`, `triggeringDiscountCode`, `localization`, `presentmentCurrencyRate`, `shop` and `buyerJourney`. Arguments such as `hasAnyTag(tags:)`, `inAnyCollection(ids:)`, `metafield(namespace:, key:)` and `attribute(key:)` are answered from the store. Variables come from the metafield `[extensions.input.variables]` names.

There is no schema behind it: a field the graph does not have is answered with `null` and listed under the run ("Not in the local input graph"), so a query is never refused for a field that is missing here. Ids are `gid://shopify/CartLine/<index>`, `gid://shopify/ProductVariant/<id>` and so on.

### What a merchant would have set up

On a real shop, a merchant creates a discount or a customization from the Function and gives it metafields. Here that is `opensale.app.json` in the app folder:

```json
{
  "functions": {
    "vip-discount": {
      "title": "VIP",
      "metafields": { "$app:vip": { "config": { "percent": 10, "tags": ["VIP"] } } }
    },
    "order-code": { "code": "SAVE5", "discount_classes": ["ORDER", "SHIPPING"] },
    "order-rules": { "block_on_failure": true },
    "old-experiment": { "enabled": false }
  },
  "extensions": { "rewards": { "settings": { "banner_title": "Kettle rewards" } } }
}
```

| Key | Default | |
|---|---|---|
| `enabled` | `true` | `false` leaves the Function out. |
| `title` | the extension's name | What the discount is called when a candidate has no `message`. |
| `code` | none: the discount is automatic | The discount runs only when the buyer entered this code. |
| `discount_classes` | `["PRODUCT", "ORDER", "SHIPPING"]` | What `discount.discountClasses` answers. |
| `metafields` | none | By namespace, then key. A value that is not text is given as JSON. |
| `codec` | `"json"` | `"messagepack"` gives the input in that form. |
| `timeout_ms` | `5000` | |
| `block_on_failure` | `false` | For a validation: a run that fails blocks checkout, as "allow all buyers to complete checkout" turned off does. |

### Scenarios

A scenario is a JSON file with a cart, a buyer and what to expect. `opensale app check` runs every scenario in `<app>/scenarios` and exits 1 when one fails, so it can run in CI ([cli.md](cli.md#app-check)).

```json
{
  "name": "VIP in France",
  "cart": { "lines": [{ "variant": "MUG", "quantity": 2 }], "attributes": { "gift": "yes" }, "discount_codes": ["SAVE5"] },
  "buyer": { "customer": "vip@example.com" },
  "country": "FR",
  "address": { "zip": "69001" },
  "step": "checkout",
  "expect": {
    "discounts": [{ "title": "VIP 10%", "amount": 360 }, "£5 off your order"],
    "delivery_options": ["Colissimo"],
    "payment_methods": ["Bank transfer", "Credit card"],
    "errors": [],
    "blocked": false,
    "total": 3235
  }
}
```

A line's `variant` is a SKU or a variant id. `buyer.customer` is the email of a customer in the store. `step` is `cart`, `checkout` (the default) or `completion`. Also taken: `delivery` and `payment` (the buyer's choice), `now` (the time Functions are told), `checkout` (in place of `checkout.json`), `functions` (in place of the same key of `opensale.app.json`) and `only` (the handles to run).

`expect` may name any of `subtotal`, `discount_total`, `shipping`, `shipping_discount`, `total`, `lines`, `discounts`, `rejected_codes`, `delivery_options`, `delivery`, `payment_methods`, `payment`, `errors`, `blocked` and `functions`. Only what is named is compared, and of an object only the keys given; a list must have the same length. Where an object is expected, text stands for its title, name, message or handle. A Function that fails to run fails the scenario unless `expect.functions` says so.

## Checkout UI extensions

Extensions of `type = "ui_extension"` are shown on the local checkout page at the targets they declare. Each runs its built script (`dist/<handle>.js` in the extension folder, else the only `.js` file in `dist`, else `dist/main.js`; OpenSale does not bundle it) in its own frame, sandboxed with no origin: it cannot read the page, the shop's cookies or another extension. The frame is given the checkout, and draws the extension's components as plain HTML.

Shown, for an extension on API version `2025-07` or earlier:

| Target | Where |
|---|---|
| `purchase.checkout.block.render` | above the pay button |
| `purchase.checkout.header.render-after`, `purchase.checkout.footer.render-after` | top and bottom of the form |
| `purchase.checkout.contact.render-after` | after the email |
| `purchase.checkout.delivery-address.render-before`, `…render-after` | around the address |
| `purchase.checkout.shipping-option-list.render-before`, `…render-after` | around the delivery methods |
| `purchase.checkout.payment-method-list.render-before`, `…render-after` | around the payment methods |
| `purchase.checkout.cart-line-list.render-after`, `purchase.checkout.cart-line-item.render-after` | after the lines, and after each line (with `target`, the line) |
| `purchase.checkout.reductions.render-before`, `…render-after` | around the discount code box |
| `purchase.checkout.actions.render-before` | before the pay button |

The API an extension is given: `lines`, `cost`, `attributes`, `note`, `discountCodes`, `discountAllocations`, `metafields`, `appMetafields`, `buyerIdentity`, `shippingAddress`, `billingAddress`, `deliveryGroups`, `availablePaymentOptions`, `selectedPaymentOptions`, `localization`, `shop`, `settings` (from `opensale.app.json`), `extension`, `i18n` (with the extension's `locales/en.default.json`), `storage`, `buyerJourney.intercept` (only with `block_progress`), `ui.toast`, and the changes `applyAttributeChange`, `applyDiscountCodeChange`, `applyMetafieldChange`, `applyNoteChange`, `applyCartLinesChange` and `applyShippingAddressChange`. Each is live: a change made by one extension, or by the buyer, reaches every subscriber, and the Functions run again.

Components drawn: `BlockStack`, `InlineStack`, `View`, `Grid`, `GridItem`, `BlockLayout`, `InlineLayout`, `ScrollView`, `BlockSpacer`, `InlineSpacer`, `Divider`, `Text`, `TextBlock`, `Heading`, `HeadingGroup`, `Badge`, `Tag`, `Icon` (as its name), `Image`, `ProductThumbnail`, `List`, `ListItem`, `Banner`, `Button`, `ToggleButton`, `Pressable`, `Link`, `Disclosure`, `Form`, `TextField`, `PhoneField`, `DateField`, `Stepper`, `Select`, `Checkbox`, `Switch`, `Choice`, `ChoiceList`, `Spinner`, `SkeletonText`, `SkeletonImage`. They look like a plain checkout, not like the platform's; any other component is drawn as a plain box holding its children, with a warning in the console.

Not supported:

- **API version `2025-10` and later**, where extensions are written with web components instead of the component protocol above. Such an extension is not shown, and the checkout's panel and `opensale app info` say why.
- Targets outside `purchase.checkout.*` listed above: the thank-you and order status pages, pickup and delivery option items, customer account and admin targets.
- `Modal`, `Popover`, `Tooltip` and `Sheet`, which open over the page: not shown. `Map`, `PaymentIcon`, `QRCode`, `ConsentCheckbox` and the rest: plain boxes.
- `sessionToken.get()` rejects (use `/__opensale/app/session-token` from the app's own page), `query()` answers with an error (there is no Storefront API here), `applyGiftCardChange` answers with an error, and `analytics` does nothing.
- Network calls are allowed only with `network_access = true`, and go straight from the frame.
- Style props are followed loosely: spacing, alignment, emphasis and appearance; not the full set, and not responsive values.

## The embedded page

`/admin/apps/<handle>` shows the app in a frame, as an admin does, loading the app's address with `embedded=1`, `shop`, `host`, `id_token`, `locale`, `session`, `timestamp` and `hmac`. A path after the handle is passed on.

The app talks to its host through the script it already loads. Point that script tag at `/admin/app-bridge.js` on the OpenSale server while developing locally:

```html
<meta name="shopify-api-key" content="…">
<script src="http://127.0.0.1:9292/admin/app-bridge.js"></script>
```

It is a small stand-in, written for this project, that gives the page a `shopify` object with:

| | |
|---|---|
| `shopify.config` | `apiKey`, `shop`, `host`, `locale` |
| `shopify.idToken()` | a promise of a fresh session token |
| `shopify.toast.show(message, { duration, isError })` | a toast in the host page |
| `shopify.loading(true \| false)` | the loading bar |
| requests to the app's own origin | get `Authorization: Bearer <session token>` when they have none |
| the page title and menu | the `title` of `<ui-title-bar>` or the document, and the links in `<ui-nav-menu>`, shown in the host; the host's menu moves the app |

Modals, the resource picker, save bars, the web components and everything else of the real script are not there.

An app that sends a `Content-Security-Policy: frame-ancestors` header naming only `https://<shop>` will be refused by the browser inside this page, which is served over plain `http`: allow the local address in that header while developing, or put the server behind an HTTPS proxy with `--trust-proxy`.

## The official client library

`@shopify/shopify-api` (tried with 15.2.0) works against the local endpoint with two things said to it, because it always asks `https://<shop>` and only trusts shops named like the platform's own:

```js
import '@shopify/shopify-api/adapters/node'
import { shopifyApi, ApiVersion } from '@shopify/shopify-api'
import { setAbstractFetchFunc } from '@shopify/shopify-api/runtime'

// opensale dev ./theme --app ./my-app --shop-domain my-dev-shop.myshopify.com
const local = 'http://127.0.0.1:9292'
const shop = 'my-dev-shop.myshopify.com'
setAbstractFetchFunc((input, init) => fetch(String(input).replace(`https://${shop}`, local), init))

const shopify = shopifyApi({ apiKey, apiSecretKey, apiVersion: ApiVersion.October26, hostName: 'localhost:3000', hostScheme: 'http', isEmbeddedApp: true, scopes })
```

With that, its GraphQL client, `auth.tokenExchange`, `session.decodeSessionToken`, `utils.validateHmac` and `webhooks.validate` all take what the local server sends; the project's tests run them. Without `--shop-domain`, the GraphQL client and `webhooks.validate` still work with the server's own `127.0.0.1:<port>` as the shop.

## Only in `dev`

None of this exists unless the server is given an app: `opensale dev` without `--app` answers `/admin/…` as it always did. A program that embeds the engine with an `extension` never gets it, whatever options it passes ([embedding.md](embedding.md#what-a-host-must-not-expect)). From code, `startServer({ theme, store, app: { dir, url, apiSecret, … } })` is what `--app` does; `server.app.accessToken` is the token.
