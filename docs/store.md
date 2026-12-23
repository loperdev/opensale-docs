# The store folder

`opensale dev --store <dir>` reads a folder holding `store.json` (the catalogue) and `files/` (pictures and other files, served at `/files/<name>`). `opensale init <theme-dir>` writes an editable copy of the sample store into `<theme-dir>/store/`, which `dev` then finds by itself; `opensale import` writes `store.json` from a product export CSV. The server reloads the store when anything in the folder changes.

`opensale validate --store <dir>` checks `store.json` against this page and explains each mistake by its JSON path, with the field name you probably meant for one it does not know ([cli.md](cli.md#validate)). `dev` prints the same when it starts.

The bundled sample store in `examples/store` uses AI-generated product photographs; they were generated with Higgsfield and show no real products, brands or people.

## `store.json`

Its shape is `StoreInput` in `src/store/store.ts`. Every top-level key is optional.

```jsonc
{
  "shop": {
    "name": "Tidewater Supply",
    "currency": "GBP",
    "money_format": "£{{amount}}"
  },
  "products": [
    {
      "title": "Stoneware Mug",
      "vendor": "Tidewater Studio",
      "type": "Ceramics",
      "tags": ["kitchen"],
      "description": "<p>Thrown by hand.</p>",
      "options": ["Colour"],
      "images": ["mug-oat.svg", { "src": "mug-slate.svg", "alt": "Mug in slate" }],
      "variants": [
        { "options": ["Oat"], "price": 1800, "sku": "MUG-OAT", "inventory_quantity": 24, "image": 0 },
        { "options": ["Slate"], "price": 1800, "compare_at_price": 2200, "inventory_quantity": 0, "image": 1 }
      ]
    }
  ],
  "collections": [{ "title": "Kitchen", "products": ["stoneware-mug"] }],
  "pages": [{ "title": "About", "content": "<p>…</p>" }],
  "blogs": [{ "title": "Journal", "articles": [{ "title": "Hello", "content": "<p>…</p>" }] }],
  "menus": { "main-menu": { "title": "Main menu", "links": [{ "title": "Shop", "url": "/collections/all" }] } },
  "translations": { "fr": { "products": { "stoneware-mug": { "title": "Tasse en grès" } } } }
}
```

`examples/store/store.json` is a complete example.

Rules that apply throughout:

- **Money is an integer in the currency's smallest unit.** `1800` is £18.00.
- **Handles** are the URL names (`/products/<handle>`). When left out they are made from the title.
- **Ids** are generated from the handle when left out, so they stay the same between runs.
- **Images** are either a file name inside `files/`, an absolute `http(s)` address, or a path starting with `/`. Each can be a plain string or `{ "src", "alt", "width", "height" }`. Width and height are read from the file unless given, and are 1000 for a file whose size cannot be read. A file name that is not in `files/` shows a placeholder picture in `opensale dev` ([cli.md](cli.md#pictures-the-store-does-not-have)), so a catalogue can be written before its pictures exist.

## `shop`

| Field | Default | Notes |
|---|---|---|
| `name` | `My Store` | |
| `description` | empty | |
| `email` | `hello@example.com` | |
| `domain` | `localhost` | The public hostname, without `https://`. Used for sitemap and canonical addresses. |
| `currency` | `USD` | Three-letter code. |
| `money_format` | `${{amount}}` | Must contain an amount placeholder such as `{{amount}}`. |
| `money_with_currency_format` | `${{amount}} <currency>` | |
| `locale` | `en` | The primary language, such as `en` or `pt-BR`. |
| `locales` | only the primary | Every language the shop is published in. See [localisation.md](localisation.md). |
| `timezone` | `UTC` | An IANA zone name such as `Europe/London`. |
| `weight_unit` | `kg` | `kg`, `g`, `lb` or `oz`. |
| `address` | `{}` | Text fields: `address1`, `address2`, `city`, `province`, `province_code`, `zip`, `country`, `country_code`, `phone`, `company`. `country_code` is the default country themes are shown. |
| `policies` | `{}` | Policy text as HTML or a web address, by name: `refund`, `privacy`, `terms`, `shipping`, `subscription`. |
| `password_message` | empty | What `shop.password_message` reads on the password page (`/password`). |
| `metafields` | `{}` | See [metafields](#metafields). |

## `products[]`

| Field | Default | Notes |
|---|---|---|
| `title` | required | |
| `handle`, `id` | generated | |
| `description` | empty | HTML. |
| `vendor`, `type` | empty | |
| `tax_category` | `standard` | `standard`, `reduced`, `reduced_low`, `zero` or `exempt`. |
| `tags` | `[]` | List of strings. |
| `options` | `["Title"]` | Option names, such as `["Colour", "Size"]`. |
| `price`, `compare_at_price` | `0`, none | Used by variants that do not set their own. |
| `images` | `[]` | |
| `variants` | one default variant | See below. |
| `status` | `active` | `active`, `unlisted` (opens and sells for anyone with the address, and is shown nowhere), `draft` or `archived`. |
| `gift_card` | `false` | `true` for a product sold as a gift card: `product.gift_card?` is true. |
| `created_at`, `published_at` | a fixed date | ISO 8601 text. A product whose `published_at` is still to come is not on the storefront until then. |
| `template_suffix` | none | Renders `templates/product.<suffix>.json` in place of the default. |
| `metafields` | `{}` | |

## `products[].variants[]`

| Field | Default | Notes |
|---|---|---|
| `options` | `["Default Title"]` | One value per product option, in order. |
| `title` | the option values joined with ` / ` | |
| `price`, `compare_at_price` | the product's | |
| `sku`, `barcode` | empty | |
| `inventory_quantity` | not counted | The stock on hand. With a number, stock is counted. Left out, the variant never runs out. |
| `inventory_reserved` | `0` | Units held by orders not yet fulfilled; subtracted from what themes see as left to sell. |
| `inventory_incoming` | `0` | Stock you are expecting. A note only. |
| `inventory_policy` | `deny` | `continue` keeps selling when none is left. In a file from before this field, `available: true` at zero stock is read as `continue`. |
| `available` | `true` | `false` takes the variant off sale whatever its stock. |
| `image` | none | Position in the product's `images`, counting from 0. |
| `weight` | `0` | Grams. |
| `id` | generated | |
| `metafields` | `{}` | |

## `collections[]`

`title` (required), `handle`, `id`, `description`, `image`, `template_suffix`, `metafields`, and `products`: a list of product handles, in display order. `/collections/all` always exists and holds every product.

## `pages[]`

`title` (required), `handle`, `id`, `content` (HTML), `template_suffix`, `metafields`, and `published`: set it to `false` to keep the page off the storefront.

## `blogs[]`

`title` (required), `handle`, `id`, `template_suffix`, `metafields`, and `articles`, each with `title` (required), `handle`, `id`, `content`, `excerpt`, `author`, `tags`, `image`, `published_at`, `template_suffix` and `metafields`. Articles are shown newest first.

## `menus`

An object keyed by menu handle. Each menu has a `title` and `links`; each link has `title`, `url` and optionally nested `links`. Themes usually look for `main-menu` and `footer`.

## `filters`

Optional list of the filters offered on collection and search pages, in the order shoppers see them. Left out, the usual ones are offered: availability, price, brand, product type and every option.

An entry is a plain name, `availability`, `price`, `vendor`, `product_type`, `tag`, `options` (every option not listed on its own) or `option:<name>`, or an object:

```json
"filters": [
  "availability",
  { "kind": "vendor", "label": "Maker" },
  "price",
  { "kind": "option", "name": "Colour", "groups": [{ "label": "Blue", "values": ["Navy", "Midnight"], "color": "#1f3a93" }] },
  { "kind": "tag", "name": "material_", "label": "Material" },
  { "kind": "field", "name": "custom.fit", "label": "Fit" }
]
```

- `kind` is one of `availability`, `price`, `vendor`, `product_type`, `tag`, `option`, `field`.
- `name` is the option's name (empty for every option not listed on its own), a product custom field as `namespace.key`, or for `tag` the start that gathers tags into one filter, such as `material_` for `material_wool` and `material_linen`, shown as Wool and Linen. A `tag` entry without a name holds every tag no other tag entry gathers.
- `label` is what shoppers see. Empty, the usual name is used.
- `groups` show several values as one, such as Navy and Midnight as Blue, and give a value a swatch with `color` (`#rgb` or `#rrggbb`). A group with no `values` names one value, for its swatch. Not for availability or price.

Up to 30 filters, 100 groups each.

## `search`

Optional storefront search settings.

```json
"search": {
  "synonyms": [["sofa", "couch", "settee"], ["tea towel", "dish cloth"]],
  "rules": [{ "query": "gift for her", "boost": ["hand-poured-candle"], "hide": ["olive-wood-board"] }],
  "fields": ["custom.material"]
}
```

- `synonyms`: groups of words or phrases that mean the same. A search for any of them also finds the others. Up to 500 groups of 20.
- `rules`: for a search of exactly `query` (ignoring capital letters, accents and punctuation), `boost` lists product handles shown first in that order, and `hide` lists handles left out. Up to 500 rules of 50 handles each.
- `fields`: product custom fields searched besides the title, variant titles, SKUs, vendor, type, tags and description, as `namespace.key`. Up to 20.

## `translations`

Product, collection, page, blog, article, menu and shop text in the shop's other languages, by language code and then by handle. The shape and the fallback rules are in [localisation.md](localisation.md#your-content).

## Metafields

Custom data on the shop, products, variants, collections, pages, blogs and articles, grouped by namespace and then key.:

```json
{ "metafields": { "custom": { "care": "Dishwasher safe.", "capacity_ml": 350 } } }
```

Themes read them as `product.metafields.custom.care`.

A value's type comes from its definition in `metafield_definitions`:

```json
{ "metafield_definitions": [
  { "owner": "product", "namespace": "custom", "key": "capacity_ml", "name": "Capacity", "type": "number_integer", "min": 50, "max": 2000 },
  { "owner": "product", "namespace": "custom", "key": "pairs_with", "name": "Pairs with", "type": "list.product_reference" }
] }
```

`owner` is `product`, `variant`, `collection`, `page`, `article`, `customer`, `order` or `shop`. Optional: `description`, `required`, `min`, `max`, `choices`, and `metaobject_type` for a `metaobject_reference`. How each type reaches a theme is in [themes.md](themes.md#metafields-and-metaobjects). Without a definition, a value's type is guessed from its shape, or read from `{ "type": "…", "value": … }`. Values are not checked against their definition.

## `gift_cards[]`

Issued gift cards. Each is shown by the theme's `templates/gift_card.liquid` at `/gift_cards/<code>`, where spaces, dashes and case in the code are ignored (`/gift_cards/tide7k2m9qxr4f8b` finds `TIDE 7K2M 9QXR 4F8B`). A store that lists none has one sample card at `/gift_cards/sample`, worth 50.00 in the shop's currency.

| Field | Default | Notes |
|---|---|---|
| `code` | required | As printed, such as `TIDE 7K2M 9QXR 4F8B`. |
| `balance` | `0` | Smallest currency unit. |
| `initial_value` | the balance | |
| `currency` | the shop's | |
| `enabled` | `true` | |
| `expires_on` | none | `YYYY-MM-DD`. `gift_card.expired` is true once the date has passed (by the server's UTC date). |
| `message`, `send_on` | none | |
| `recipient` | none | `{ "name", "email", "nickname" }`. |
| `product` | none | Handle of the product the card was sold as; `gift_card.variant` is its first available variant. |
| `template_suffix` | none | Renders `templates/gift_card.<suffix>.liquid`. |
| `properties` | none | Text by name. |

`gift_card.pass_url` and `gift_card.customer` are always nil: there are no wallet passes or customers behind a card. `gift_card.url` is the card's page on this server.

## `customers`

Sample customers, so the account pages (`/account`, `/account/orders/<id>`, `/account/addresses`) can be previewed signed in. `opensale dev` lets them sign in with any password, lists them to pick from at `/__opensale/customers`, and lets a test choose one with `PUT /__opensale/session` ([cli.md](cli.md#previewing-account-pages), [testing.md](testing.md)). They are not accounts: nothing a form posts is kept.

```jsonc
"customers": [
  {
    "email": "robin@example.com",
    "first_name": "Robin",
    "last_name": "Hale",
    "addresses": [{ "address1": "14 Quay Street", "city": "Bristol", "zip": "BS1 4DB", "country_code": "GB" }],
    "orders": [
      {
        "created_at": "2026-05-04T10:12:00Z",
        "lines": [{ "product": "stoneware-mug", "variant": "MUG-OAT", "quantity": 2 }],
        "discounts": [{ "title": "Welcome offer", "code": "WELCOME10", "type": "percentage", "value": 10 }],
        "shipping": { "title": "Standard delivery", "price": 395 },
        "tax": { "title": "VAT", "rate_percent": 20, "included": true },
        "fulfillments": [{ "created_at": "2026-05-05T15:30:00Z", "tracking_number": "TW100234", "tracking_url": "https://…" }]
      }
    ]
  }
]
```

| Customer field | Default | Notes |
|---|---|---|
| `email` | required | Customers without one are left out; a second customer with the same email is too. |
| `first_name`, `last_name` | empty | |
| `id` | generated from the email | |
| `accepts_marketing`, `tax_exempt` | `false` | A tax-exempt customer's orders carry no tax. |
| `tags` | `[]` | |
| `addresses` | `[]` | Each with `address1`, `city`, `zip` and optionally `first_name`, `last_name` (the customer's when left out), `company`, `address2`, `province`, `country` (a name) or `country_code`, `phone`. |
| `default_address` | `0` | Position in `addresses`. |
| `orders` | `[]` | Shown newest first. |
| `metafields` | `{}` | `customer.metafields`. |

| Order field | Default | Notes |
|---|---|---|
| `created_at` | required | ISO 8601. |
| `lines` | required | Each with `product` (a handle), `variant` (a SKU, a variant title such as `Fig / Large`, or a position from 0; the first when left out), `quantity` (1), `price` (the variant's), `properties`. A line whose product is not in the store is kept when it has a `title`. |
| `number`, `name` | numbered from 1001 in the order customers and orders are listed; `#<number>` | |
| `id` | generated | `/account/orders/<id>` is the order's page; its number works too. |
| `financial_status` | `paid` | `pending`, `authorized`, `paid`, `partially_paid`, `partially_refunded`, `refunded` or `voided`. |
| `fulfillment_status` | worked out | `unfulfilled`, `partial` or `fulfilled`, from `fulfillments`; units refunded before they were sent are not counted as owed. |
| `discounts` | `[]` | Each `{ title, code, type, value }`: `type` is `percentage` (of the items), `fixed_amount` or `free_shipping`. `amount` sets what it took off instead. |
| `shipping` | none | `{ title, price }`. |
| `tax` | none | `{ title, rate_percent, included }`: one rate on the whole order, `included` when prices hold it (VAT). |
| `shipping_address`, `billing_address` | the default address | An address, or a position in `addresses`. |
| `payment_method` | empty | Its name, such as `Card`. |
| `fulfillments` | `[]` | Shipments: `created_at`, `status` (`success` or `cancelled`), `tracking_company`, `tracking_number`, `tracking_url`, and `lines` as `[{ "line": 0, "quantity": 1 }]` naming lines by position (every unit of every line when left out). |
| `refunds` | `[]` | `created_at`, `reason`, `lines` as above, and `amount` (what the refunded units cost, after discounts, when left out; on an order marked `refunded`, the last refund without an amount gives back what is left of the total). |
| `cancelled_at`, `cancel_reason` | none | `cancel_reason` is `customer`, `declined`, `fraud`, `inventory`, `staff` or `other`. |
| `note` | empty | |

Totals are worked out: subtotal from the lines, discounts, shipping, then tax added or taken from inside the total. [themes.md](themes.md#customer-account-pages) lists what is approximated.

## Custom content

`metaobject_definitions` holds the types and `metaobjects` their entries, by type:

```json
{
  "metaobject_definitions": [
    { "type": "testimonial", "name": "Testimonial", "fields": [
      { "key": "author", "name": "Author", "type": "single_line_text_field", "required": true },
      { "key": "stars", "name": "Stars", "type": "rating", "min": 1, "max": 5 }
    ] }
  ],
  "metaobjects": {
    "testimonial": [ { "handle": "ada", "fields": { "author": "Ada", "stars": { "value": "5", "scale_min": "1", "scale_max": "5" } } } ]
  }
}
```

Themes read an entry as `metaobjects.testimonial.ada.author`.
