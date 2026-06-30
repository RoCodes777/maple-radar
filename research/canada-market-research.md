# Maple Radar — Canada Market Research Basis

This note documents the research and analysis behind the 55 Canadian opportunities in
`data/opportunities.json`. The goal is the same as the India version: find proven local
business formats and identify the Canadian neighbourhoods where that demand exists but the
exact format is still under-served ("city arbitrage").

> All figures are planning estimates for prototyping. Validate locally before investing.

## 1. Where the people are (market size)

Canada's population is highly concentrated in a handful of metros. Targeting follows the
demand. Largest census metropolitan areas (Statistics Canada, July 1 2025 estimates):

| Rank | Metro | Population | Note |
|------|-------|-----------|------|
| 1 | Toronto | ~7.11M | Flat 2024-25; hyper-diverse |
| 2 | Montreal | ~4.60M | Francophone; strong food culture |
| 3 | Vancouver | ~3.09M | East Asian + South Asian hubs |
| 4 | Calgary | ~1.84M | Fastest-growing (+19% since 2021) |
| 5 | Ottawa-Gatineau | ~1.70M | Bilingual; gov + tech |
| 6 | Edmonton | ~1.69M | +15% since 2021; South Asian growth |

Then: Quebec City, Winnipeg, Hamilton, Kitchener-Waterloo, London, Halifax (fastest-growing
Atlantic CMA), Victoria, Saskatoon, Regina, St. John's, Windsor — all represented in the
dataset, plus GTA municipalities treated as distinct cities (Brampton, Mississauga, Markham,
Vaughan) and Metro Vancouver cities (Surrey, Richmond, Burnaby).

## 2. Who is arriving (demand drivers from immigration)

Immigration is the primary engine of Canadian local demand. Top source countries of new
permanent residents (2024 full year and 2025 H1): **India, Philippines, China, Nigeria,
Cameroon, Eritrea, Pakistan, Ukraine, Afghanistan, France.** Implications used in the dataset:

- **South Asian (India/Pakistan):** chaat, Indo-Chinese, soya-chaap, vegetarian thali,
  mithai, tiffin subscriptions, alterations for the large wedding economy. Concentrated in
  Brampton, Surrey, Mississauga, Mill Woods (Edmonton), Scarborough.
- **Filipino:** one of the largest groups, heavily concentrated in the Prairies — silog,
  lechon, ube. Anchored in Winnipeg (Osborne Village) and Saskatoon.
- **Chinese:** regional Chinese, hotpot-for-one, HK congee and milk tea. Richmond and Markham.
- **East African (Somali/Eritrean/Ethiopian):** halal grill, sambusa. Calgary Forest Lawn.
- **North African / Maghrebi (Francophone):** Montreal's Little Maghreb grill and rotisserie.
- **Arab (Iraqi/Lebanese/Syrian):** Windsor grill and fresh bakery; Ottawa shawarma.
- **International students:** budget halal tiffin, study cafes, late-night snacks, groceries —
  near U of T, Dalhousie, Western, U Waterloo, U Alberta.

Immigrants are projected to be 29-34% of the population by 2041, and new Canadians are the
main driver of demand for global flavours.

## 3. What Canadians are eating (food trends)

- Butter chicken is the #1 delivered dish in Canada (two years running on Skip); garlic naan,
  Indo-Chinese, and global flavours rank high.
- 2025 menu momentum: value, hot sandwiches, global flavours, chicken-and-fries, digital-first
  ordering, plant-based, and ghost kitchens / food trucks / kiosks as low-capex entry formats.
- Strong appetite for "rebelling against the norm" — adventurous Indian and Asian cuisine,
  pop-ups, fusion, and food festivals.

## 4. Climate as a demand driver (Canada-specific wedge)

Long, cold winters create durable, weather-driven demand that India's dataset never needed:

- **Indoor family play** (Laval, Calgary-Seton) for months kids can't be outside.
- **Dual-season repair** — bike tuning in summer, ski/snowboard tuning in winter (Toronto,
  Calgary), and **e-bike/scooter winter storage + battery care** (Vaughan).
- **Contrast therapy / sauna** (Vancouver-Kitsilano) and **light therapy / winter wellness**
  (Edmonton, shortest winter daylight of the big metros).
- **Warming comfort food** — congee (Markham), late-night griddle/kothu (Scarborough).

## 5. Structural / service gaps

- **Condo density** (Toronto, Vancouver, Yaletown, Liberty Village): meal-prep subscriptions,
  wash-and-fold laundry, and parcel/cold-locker last-mile hubs.
- **Family-doctor shortage + newcomer language barriers:** multilingual clinics (Mississauga),
  walk-in physio (Kitchener), newcomer settlement and credential/trades services (Surrey, Regina).
- **High heating costs + complex rebates:** home heat-pump / energy retrofit advisory (Ottawa).
- **Bilingual content economy:** creator/podcast studio rental (Gatineau).
- **Tourism under-monetization:** culinary/heritage tours (St. John's), maker + winter
  experiences (Winnipeg's The Forks).

## 6. Canadian unit economics used

- Currency: **CAD**, formatted `en-CA`; budget filter tiers $75K / $150K / $250K / $400K.
- Startup costs sized to Canadian benchmarks: cloud kitchen / food truck / mobile services
  ~$65K-130K; QSR ~$90K-180K; cafe ~$150K-185K; full experience/clinic/play ~$190K-400K.
- Commercial rent is monthly CAD, reflecting ~$30/sq.ft national average retail (higher in
  downtown Toronto/Vancouver malls, lower in the Prairies and Atlantic).
- Radius in km (Canada is metric); footfall as a daily proxy; revenue projections monthly CAD.

## 7. Coverage summary

55 opportunities across 27 cities and 26 sectors (Food, Healthy Food, Cloud Kitchen,
Subscription Food, QSR, Cafe, Beverage, Retail, Mobility, Tourism, Wellness, Fitness, Beauty,
Pet Care, Education, Creator Tools, Healthcare, Healthcare Services, Services, Experiences,
Logistics, Laundry, Energy, Repair, Skills, Fashion Services).

## Sources

- Statistics Canada — Population estimates by census metropolitan area (2025).
- The Hub / StrategyCorp — Calgary & Edmonton leading metro growth (2026).
- immigration.ca — Top source countries of new permanent residents (2024; 2025 H1).
- Statistics Canada — Commercial rents in key Canadian economic markets (2025); CBRE Canada
  Retail Rent Survey H1 2025.
- Square / Toast / FoodShip — Canadian restaurant & cafe startup cost benchmarks (2025).
- EDC, TFI Food Equipment Solutions, CCentral — Canadian food & menu trends (2025).
- The Canadian Encyclopedia — Immigrant diasporas in Canada.
