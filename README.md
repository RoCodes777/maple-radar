# Maple Radar

A static MVP prototype for a Canada-first local opportunity discovery workspace.

Maple Radar is the Canadian sibling of Bazaar Radar (India). It applies the same
"city arbitrage" thesis — spot a proven local business format and transfer it into
a comparable but under-served neighbourhood before it saturates — to Canadian cities,
demographics, immigration patterns, climate, and food culture.

## What Is Included

- Left-side filters for city, sector, budget (CAD), radius, risk, locality, and footfall.
- Center ranked opportunity cards loaded from local JSON (55 Canadian opportunities).
- Right-side business plan panel with Snapshot, Unit Economics, Projections, Marketing,
  and Risks tabs.
- Earlyness score with novelty / demand / timing / moat breakdown and evidence chips.
- Street Pulse 4-week validation timeline for each opportunity.
- Export studio: investor-ready Business Plan PDF and Pitch Deck PDF in English or French,
  across 10 design templates.
- Pitch Coach page with an English/French pitch scorer and audio judge.

## How The Canadian Dataset Was Built

The 55 opportunities are grounded in Canadian market research (see
`research/canada-market-research.md`). Each record reflects:

- **Real cities and neighbourhoods** across 10 provinces — from Toronto's Gerrard St East
  and Brampton's Gore Road to Calgary's Forest Lawn, Winnipeg's Osborne Village,
  Halifax's North End, and Quebec City's Saint-Roch.
- **Diaspora and demographic demand drivers** — Canada's top immigrant communities
  (Indian, Filipino, Chinese, East/North African, Arab, Eastern European, Francophone),
  international students, condo-dense professionals, fast-growing family suburbs, and
  active-retiree pockets.
- **Climate-specific demand** — long winters create demand for indoor play, winter
  storage and tuning, contrast therapy, light therapy, and warming comfort food.
- **Canadian economics** — startup costs, rents, tickets, and revenue projections are in
  CAD and sized to Canadian benchmarks for QSR, cafe, cloud kitchen, retail, and services.

All numbers are planning estimates, not guarantees. Validate with local vendor quotes,
customer interviews, and competitor counts before investing.

## Files

- `index.html` - app shell
- `styles.css` - responsive UI and print styles
- `app.js` - filtering, ranking, plan tabs, timeline, and PDF export (CAD, EN/FR)
- `data/opportunities.json` - seed opportunity data (55 Canadian opportunities)
- `data/opportunities.js` - same data exposed as `window.MAPLE_RADAR_DATA`
- `pitch-coach.html` - pitch practice and scoring page
- `research/canada-market-research.md` - the research basis for the dataset

## Local Development

This project is Next.js-compatible for Vercel deployment.

```sh
npm install
npm run dev      # local dev
npm run build    # production build (syncs static assets into public/ first)
```

The pure static version also runs by serving the folder root with any static server
and opening `index.html`.

## Deploy To Vercel

1. Push this folder to a GitHub repository.
2. Import the repository in Vercel.
3. Select `Next.js` as the framework preset.
4. Use `npm run build` as the build command; leave the output directory blank.
5. Deploy.
