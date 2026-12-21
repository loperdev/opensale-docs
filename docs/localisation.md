# Languages, countries and currency

A store can be published in several languages, each at its own address prefix. It sells in **one currency**: prices are never converted. This page describes what exists in the code (`src/store/locale.ts`, `src/store/countries.ts`) and what does not.

## Languages

The shop's languages are two fields of `shop` in `store.json`:

```json
{ "shop": { "locale": "en", "locales": ["en", "fr", "pt-BR"] } }
```

`locale` is the primary language. `locales` lists every published language; the primary one is always among them, listed or not. Up to 20 languages.

### Addresses

- The primary language has no prefix: `/products/stoneware-mug`.
- Every other language lives under its code: `/fr/products/stoneware-mug`, `/pt-BR/cart`. The code matches in any letter case.
- The server strips the prefix once, so pages, the cart endpoints, and the JSON endpoints all answer under it.
- A prefix that is not a published language is an ordinary path and answers 404. So is the primary language used as a prefix, and so are `/fr/assets` and `/fr/files`: theme assets and uploaded files have no language.
- While a page in another language is answered, redirects to an address on the same site keep the prefix.

### What a theme sees

- `request.locale`, `localization.language`, `localization.available_languages` and `shop.published_locales` describe the language in use and the choices.
- Every address the engine builds carries the prefix: `routes.*`, product, collection, page, blog, article and policy URLs, menu links, link settings, filter and tag links, pagination, form actions, cart links, customer order and address links, `canonical_url` and `request.path`.
- `content_for_header` adds a `<link rel="alternate" hreflang="…">` for each language and `x-default` for the primary one.
- **A link written literally in a theme, such as `href="/cart"`, is not prefixed.** Themes that hard-code addresses will drop the shopper back into the primary language on those links. Use `routes.cart_url` and the like.

### Theme text

A theme's `locales/<code>.json` is laid over its default locale file key by key, so a missing key falls back to the default language. A region falls back to its language first: `pt-BR` reads `locales/pt-BR.json`, then `locales/pt.json`, then the default. Plural forms follow the language's own rules (`one`, `few`, `many`, `other`), and a plural entry is taken whole from one file.

### Your content

Product, collection, page, blog, article and menu text in other languages lives in `translations` in `store.json`, by language code:

```json
{
  "translations": {
    "fr": {
      "shop": { "name": "…", "description": "…" },
      "products": { "stoneware-mug": { "title": "Tasse en grès", "description": "<p>…</p>" } },
      "collections": { "kitchen": { "title": "Cuisine", "description": "…" } },
      "pages": { "about": { "title": "À propos", "content": "<p>…</p>" } },
      "blogs": { "journal": { "title": "Journal" } },
      "articles": { "journal/opening": { "title": "…", "content": "…", "excerpt": "…" } },
      "menus": { "main-menu": { "title": "Menu", "links": { "Shop": "Boutique", "About": "À propos" } } }
    }
  }
}
```

- Records are named by handle; articles by `blog-handle/article-handle`; menu links by their title in the primary language.
- Give only the fields you translate. A field left out is shown in the primary language; a region reads its language for what it lacks.
- Search runs on the text of the language being shown.

Translations are filed under a record's handle, and a menu link's under its title, so changing either in the primary language leaves the translation behind.

**Not translatable:** policies, product option names and values, variant titles, vendor, type, tags and metafields.

### Dates

Dates printed with the named styles of the `date` filter follow the active language. A shop whose language is not English also gets month and day names in that language in explicit patterns such as `%B`. One known flaw: some languages need a different form of the month name after a day number, and an explicit `%B` gives the dictionary form (Polish `4 marzec` where `4 marca` is right). The named styles are correct.

### What is not in the shopper's language

- **The checkout placeholder** answers under a language prefix but is written in English. Account pages that come from the theme's `templates/customers/*` follow the language.
- **The sitemap** lists primary-language addresses and no language alternates.

## Countries

`src/store/countries.ts` holds a built-in table of 247 countries and territories with each one's currency and continent, and a table of currency symbols. Country names are shown in the active language through the runtime's own `Intl` data.

- `localization.available_countries` lists one country: the shop's own (`shop.address.country_code`). A program that builds on the `Renderer` can pass its own list with the `countries` option.
- `localization.country` is the country the shopper chose with a localization form, remembered in the `_opensale_country` cookie for a year; otherwise the country of the shop's own address (`shop.address.country_code`), falling back to `US`.
- `localization.country.unit_system` is `imperial` for `US`, `LR` and `MM`, and `metric` elsewhere.

### The localization form

Themes switch language and country with a form posted to `/localization`:

| Field | Effect |
|---|---|
| `language_code` (or `locale_code`) | Redirects to the same page in that language. A language the shop is not published in changes nothing. |
| `country_code` | Sets the country cookie. |
| `return_to` | The page to come back to. Anything that is not a path on this site is replaced by `/`. |

It only sets the country cookie and redirects to a path on the site.

## Currency

**One currency per store.** `shop.currency` and the money formats in `store.json` apply to every price.

- `localization.country.currency` reports the *country's own* currency, as themes expect of that object, while every price stays in the shop's currency. A country selector that prints "France (EUR €)" next to prices in pounds will confuse shoppers: check how your theme's selector reads before publishing more than one country.
- There is no price conversion, no per-country price list, no rounding rules and no exchange-rate source.

## The shop's time zone

`shop.timezone` in `store.json` takes an IANA zone name such as `Europe/London` (default `UTC`). It does not change how dates are stored (always UTC) or how themes print them.

## Not built

Markets, per-country catalogues or prices, several currencies, automatic redirection by browser language or by IP address, right-to-left adjustments beyond what a theme does itself, and translated URLs (handles are the same in every language).
