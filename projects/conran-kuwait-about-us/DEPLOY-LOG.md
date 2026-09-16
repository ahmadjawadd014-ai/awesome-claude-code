# Deploy log

## 16 September 2026 — About Us redesign staged

**Status: staged on an unpublished theme, NOT live.**

### What happened

The Shopify connector blocks `themeFilesUpsert` against the live/MAIN theme, and blocks theme
publishing outright. Those are guardrails in the connector, not something to route around. So the
redesign was staged instead:

| Step | Detail |
|---|---|
| Backup | `templates/backup/page.about-us.PRE-DEPLOY-2026-09-16.json` — byte-for-byte copy of the live template, committed before anything was touched |
| Duplicated theme | `About Us redesign — Kuwait-first (2026-09-16)`, `gid://shopify/OnlineStoreTheme/195160113523`, role UNPUBLISHED |
| Source theme | `shopify-the-conran-shop-me/main`, `gid://shopify/OnlineStoreTheme/172098257267`, role MAIN |
| File written | `templates/page.about-us.json`, 11,858 bytes — matches the local payload byte for byte |
| Live theme | **Untouched.** |

### First attempt failed, and it was informative

The upsert was rejected:

> Setting 'title' is invalid. All top level nodes must be '<p>', '<ul>', '<ol>' or '<h1>'-'<h6>' tags

Titles had been written as bare strings. Shopify's `richtext` validator requires a block-level
wrapper, so they were wrapped in `<p>` — which is exactly what the original page did. See the
correction to finding A4 in `01-audit.md`: that invalid `<h1><p>…</p></h1>` nesting is forced by
the theme, not a mistake by whoever built the page.

### Verified after deploy

| Check | Result |
|---|---|
| Staged theme file size | 11,858 bytes — byte-for-byte match with the local payload |
| Live theme file size | 8,780 bytes — **unchanged** |
| `<h1>` count | 1 (was 4) |
| CTAs with a real link | 5 (was 0 that rendered) |
| Images | 4, all Kuwait store except the founder portrait |
| Section order | main, hero, opening, heritage-image, heritage, store, edit-image, edit, consultation, buying, founder-image, founder |

### Preview URL

```
https://www.theconranshop.com.kw/pages/about-us?preview_theme_id=195160113523
```

Open it while logged into Shopify admin.

### To go live

Preferred, minimal blast radius:

1. Shopify admin → Online Store → Themes → find **About Us redesign — Kuwait-first (2026-09-16)**
2. **Preview** it and check `/pages/about-us`
3. If it looks right, open the live theme's code editor and paste
   `templates/page.about-us.json` from this repo into the live theme

Publishing the duplicate theme instead would swap the **entire** live theme, not just this page,
and would discard any edits made to the live theme after 16 Sep 2026. Only do that if you are sure
nothing else has changed.

### To roll back

Upsert `templates/backup/page.about-us.PRE-DEPLOY-2026-09-16.json` over
`templates/page.about-us.json` on whichever theme is live.

### Still not done

- The page record is still titled "About Us" with no SEO title. See `03-copy-deck.md`.
- The design consultation CTA points at the contact page; there is no booking route.
- Arabic is untranslated. The `ar` locale is published and the content is missing.
- The theme-level `richtext` heading bug (A4) is unfixed and affects every page using
  `cms-text-block`.
