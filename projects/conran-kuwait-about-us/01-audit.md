# Audit — theconranshop.com.kw/pages/about-us

**Audited:** 16 September 2026
**Source of truth:** Shopify Admin API on the live store (`www.theconranshop.com.kw`, Shopify Plus, KWD, Kuwait, TZ +03).
The public URL is unreachable from this environment, so every finding below was read from the
live theme and page records rather than from rendered HTML.

Files read:
- Page record `gid://shopify/Page/128888275227` (`about-us`)
- `templates/page.about-us.json` (theme `shopify-the-conran-shop-me/main`, role MAIN)
- `sections/cms-text-block.liquid` (to confirm render behaviour)
- `templates/page.our-stores.json`, page `ways-to-shop`, `shopLocales`, `locations`

---

## How the page is actually built

The page record's `body` is **empty**. All content comes from `templateSuffix: "about-us"`,
i.e. `templates/page.about-us.json`. Editing the page body in Shopify admin will do nothing;
the content lives in theme section settings.

Live section order (disabled blocks excluded):

| # | Section type | Content |
|---|---|---|
| 1 | `cms-single-image` | `230914_TCS_sloane_window_man_01.jpg` — the **London Sloane Square** window |
| 2 | `cms-text-block` | H1 "50 Years of The Conran Shop" + Fulham Road 1973 paragraph |
| 3 | `cms-single-image` | `231123_about_us_2000x1232_terence.jpg` — Sir Terence portrait |
| 4 | `cms-text-block` | H1 "Sir Terence Conran" |
| 5 | `cms-single-image` | `231122_about_us_2000x1232_cross_leg_blue.jpg` |
| 6 | `cms-text-block` | H1 "Our Product" |

---

## Findings

### A1 — Zero Kuwait content (severity: critical)
The word "Kuwait" does not appear anywhere on the page. Neither does The Avenues, Al-Rai, KWD,
the store phone number, or any local service. Every image is London. This is the UK page,
served unchanged on a `.com.kw` domain to a Kuwaiti audience.

### A2 — All three CTAs are dead, and would be unstyled even if fixed (severity: critical)
`sections/cms-text-block.liquid` renders the button only inside:

```liquid
{% if block.settings.cta_link != blank %}
```

All three live blocks have `"cta_link": ""`. **No call to action renders on this page at all.**
The page is a dead end — no route to the store page, a collection, or contact.

Compounding it: all three set `"button_style": "primary"`, which is **not a valid option** in the
section schema (`btn-primary`, `btn-secondary`, `btn-outline-light`, `btn-outline-dark`, `cta`).
The class is printed raw into `class="{{ block.settings.button_style }} inline-flex"`, so even
after adding a link the button would render unstyled. Two independent bugs stacked.

The orphaned CTA labels are also wrong and duplicated: "Discover Daniel Schofield's Designs"
appears on **both** the brand-story and Sir Terence blocks, and "Discover Huw Evans' Designs"
sits under "Our Product" — three designer CTAs on a page about the company.

### A3 — Four `<h1>` elements on one page (severity: high, SEO)
`title_type` is set to `"h1"` on every text block: "50 Years of The Conran Shop",
"Sir Terence Conran", "Our Product", and the disabled duplicate. Valid values are h1–h6;
only the first should be h1.

### A4 — Invalid HTML in every heading (severity: medium) — CORRECTED
`title` is a `richtext` field, so its stored value is `<p>Sir Terence Conran</p>`, and the section
wraps it: `<h1><p>Sir Terence Conran</p></h1>`. A block-level `<p>` inside a heading is invalid.

**Correction, 16 Sep 2026.** I originally read this as a content-entry mistake. It is not.
Shopify's `richtext` validator *rejects* a bare string — deploying a title without a wrapper fails
with:

> Setting 'title' is invalid. All top level nodes must be '&lt;p&gt;', '&lt;ul&gt;', '&lt;ol&gt;'
> or '&lt;h1&gt;'-'&lt;h6&gt;' tags

So whoever built this page had no choice. The invalid nesting is forced by the theme declaring
`title` as `richtext` while `cms-text-block.liquid` wraps the output in a heading tag. The
redesign reproduces it for the same reason.

**The real fix is a theme change, not a content change** — one of:
- change the `title` setting from `"type": "richtext"` to `"type": "text"` in
  `sections/cms-text-block.liquid`; or
- keep `richtext` and strip the wrapper on output: `{{ block.settings.title | strip_html }}`.

Either is a few minutes' work and fixes every page using this section, not just this one. It is
out of scope for a template swap and needs a developer.

### A5 — The headline expired three years ago (severity: high)
"50 Years of The Conran Shop" was the 2023 anniversary line (1973 + 50). It is 2026. The page
leads on a stale campaign headline presented as evergreen brand copy.

### A6 — Contradictory founding date in the file
The live block says **1973**; the disabled duplicate block directly above it says **1972**.
1973 is correct. The stale block should be deleted, not left disabled.

### A7 — Page title is "About Us"
No brand, no geography. For a market where the competitive set is searched by name,
this forfeits the query.

### A8 — Arabic is published but unused
`shopLocales` returns `ar` (published) and `en` (primary). The About page has no Arabic
consideration at all — no transcreated copy, and copy written with UK idiom
("reinventing neighbourhoods", "design conscious following") that translates poorly.

### A9 — The Kuwait photography already exists and is not being used (severity: high)
Three Kuwait store images sit in the store's own Files library, unused on this page:

| File | Size | Subject |
|---|---|---|
| `TCS_our_stores_pg_1048x800_kuwait.jpg` | 1048 x 800 | The Avenues storefront, oak front, bilingual sign |
| `TCS_hp_1920x1080_kuwait.jpg` | 1920 x 1080 | Interior, shelving against the blue wall |
| `TCS_our_stores_individuals_1920x1080_kuwait.jpg` | 1920 x 1080 | Interior, accessories and pegboard wall |

The first is already used on `/pages/our-stores` as the Kuwait card. The About page carries three
London images instead. This is not a missing-asset problem, it is an unused-asset problem, and it
costs nothing but the edit to fix.

The storefront image also settles two things: the physical store signs its name in **Arabic above
English**, and the window decal names **The Conran Shop, Knoll, Vitra, Glasitalia**. The bilingual
shopfront makes the untranslated About page harder to defend, not easier.

### A10 — No commercial or service content
No mention of delivery in Kuwait, the Mina Abd Allah warehouse, assembly, interior design
or trade service, or the +965 2259 7070 store line. An About page for a furniture retailer
with a considered-purchase basket is a sales asset; this one asks for nothing.

---

## Verified facts available for the rewrite

Pulled from the store itself, safe to publish:

| Fact | Value | Source |
|---|---|---|
| Store | The Conran Shop, Avenues Mall | `locations` |
| Address | The Avenues Mall, Phase 1, Al-Rai, Kuwait | `locations` + `page.our-stores.json` |
| Store phone | +965 2259 7070 | `locations` |
| Warehouse | Mina Abd Allah, Kuwait | `locations` |
| Currency | KWD | `shop` |
| Locales | en (primary), ar (published) | `shopLocales` |
| Support email | onlinesupport@theconranshop.me | page `ways-to-shop` |
| Support hours | Sunday–Thursday, 9:00–17:00 | page `ways-to-shop` |
| Kuwait store page | `shopify://pages/kuwait` | `page.our-stores.json` |
| Global network | London Sloane Sq; Seoul Gangnam, Dongtan; Tokyo Azabudai, Marunouchi, Daikanyama, Shinjuku, Isetan; Kobe; Fukuoka | `page.our-stores.json` |

From press (secondary, verify before publishing): opened 16 November 2023; 627 m² across two
halls; custom oak storefront; identity by Sascha Lobe / Pentagram; brands include Knoll, Vitra,
Artemide, Glas Italia; own designs include Iris Lounge Chair, Arbor Sofa, Flow Table Lamp.

**Confirmed by the client, 16 Sep 2026:** opening hours 10am–10pm (days assumed daily);
customer team answers in Arabic and English; in-store design consultation is offered; image slots
1–3 as supplied; Sir Terence's portrait restored at the end of the page.

**Still not verified — do not publish without confirmation:** the franchise operator's name, and
whether a separate trade / professional programme exists alongside the consumer consultation.

Artemide appeared in press coverage of the opening but is **not** on the shopfront decal, so the
rewrite names only Knoll, Vitra and Glas Italia.

---

## Bonus defects found next door

`templates/page.our-stores.json` carries four **lorem ipsum** text blocks and a block whose
`intro` is `<h1>Meet Our Designers</h1>` — wrong content on the stores page. All disabled, so
not rendering, but they are one accidental toggle from being live. Page `new-designers`
(unpublished) is entirely lorem ipsum.
