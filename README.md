# Next.js 15 kit catalog

20 Next.js 15 + Tailwind CSS v4 starter projects that share one layout: landing, pricing, blog (index and post) and a dashboard. What differs from kit to kit is the theme, set by each kit's `DESIGN.md`: colours, corner radius, font and spacing.

The kit files are the paid product. This public repository holds only this README.

**Buy and download:** https://vedovino.gumroad.com/l/swqnne?utm_source=github&utm_medium=readme&utm_campaign=nextjs-kit-catalog

## Install (after you download the zip)

```bash
cd kits/harbor        # any of the 20 kit folders
npm install
npm run build         # passes for each kit
npm run dev
```

## File tree

```
kits/
  harbor/             # one kit = one folder
    DESIGN.md         # style tokens: brand, ink, surface, radius, font, density
    app/
      layout.tsx
      globals.css     # @theme block generated from DESIGN.md
      page.tsx        # landing
      pricing/page.tsx
      blog/page.tsx
      blog/[slug]/page.tsx
      dashboard/page.tsx
    components/       # sidebar, stats cards, records table, add-record form
    lib/              # placeholder data and placeholder posts
  meridian/
  ...                 # 20 kits in total
build-results.json    # build result for each kit
```

The 20 kits: harbor, meridian, copper, fernwood, slate-mono, rosewater, dune, glacier, ember, lavender, graphite, sage, cobalt-grid, sandstone, indigo-night, tidewater, crimson-press, citrus, marble, neon-ledger.

## Notes

- All copy, prices, articles and records are placeholders. Replace them before you launch.
- Not included: authentication, a database, payments, real content, analytics.
- Market proxy, not a sales figure for this catalog: a comparable Next.js SaaS template on ThemeForest shows "Cart 953 sales" (item page read 2026-12-11). That is one competitor's sales count for one template, used only as a category proxy.
