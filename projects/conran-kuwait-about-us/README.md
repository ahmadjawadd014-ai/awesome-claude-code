# The Conran Shop Kuwait — About Us redesign

Redesign of `https://www.theconranshop.com.kw/pages/about-us`, rewritten Kuwait-first and
benchmarked against Arcadia and Tanagra.

> **Note on where this lives.** This sits inside a fork of `awesome-claude-code`, a curated
> markdown list of Claude Code resources. That repo has no website code, no Shopify theme and no
> HTML — it could not contribute anything to this work, and it is an odd long-term home for brand
> assets. It is here because it is the repo attached to the session. Consider moving this folder
> to the theme repo or a marketing repo.

## Contents

| File | What it is |
|---|---|
| `01-audit.md` | What is wrong with the live page, read from the Shopify Admin API |
| `02-benchmark.md` | Conran KW vs. Arcadia and Tanagra, and the strategic position |
| `03-copy-deck.md` | New copy, EN final and AR draft, with unverified claims flagged |
| `templates/page.about-us.json` | Drop-in Shopify template, schema-validated |
| `preview/index.html` | Visual redesign, published as an artifact |

Page order: Kuwait storefront → the store → what we carry → design consultation → buying here →
Sir Terence. It opens in Kuwait and closes in London, which is the whole positioning in one
sentence.

The preview references the store photography on `cdn.shopify.com`. Opened locally or served from
the theme it shows the real images; inside the published artifact the CDN is blocked by the
sandbox's content policy, so each slot falls back to a labelled frame naming the asset that goes
there.

## Where the content actually lives

The page record `about-us` has an **empty body**. Content comes from `templateSuffix: "about-us"`,
i.e. `templates/page.about-us.json` in theme `shopify-the-conran-shop-me/main`. Editing the page
body in Shopify admin does nothing.

## Deploying the template

Nothing here has been pushed to the live store. To deploy:

1. Duplicate the live theme. Do not edit the published one.
2. Replace `templates/page.about-us.json` on the duplicate with the file here.
3. Set the page title to `About The Conran Shop Kuwait` and the SEO fields from `03-copy-deck.md`.
   Keep the `about-us` handle — the URL has three years of equity.
4. Preview, resolve the one `[OPEN]` item in the copy deck — the design consultation still has
   no booking destination — then publish.

The template was checked against `sections/cms-text-block.liquid`: one `h1`, four CTAs that
render, and every `button_style`, `width` and `title_type` a valid schema option.

## The two headline findings

**Commercial.** Every call to action on the live page has an empty `cta_link`. The section only
renders a button `{% if block.settings.cta_link != blank %}`, so **no CTA renders at all** — the
page is a dead end. `button_style` is also set to `primary`, which is not a valid option, so the
buttons would render unstyled even once linked.

**Assets.** Three Kuwait store photographs were already in the Shopify Files library, two at
1920 x 1080, and the About page used none of them — it ran three London images instead. The
template now points at all three. No shoot needed.

**Positioning.** The page is the UK page, unchanged, on a `.com.kw` domain. Kuwait is not
mentioned once. Tanagra was founded in Kuwait in 1980 and Arcadia has traded here since 1999 —
neither can be out-localised. What neither can copy is that Conran designs its own furniture and
is the only Conran Shop in the Middle East. The position is **London authorship, Kuwait address**.
