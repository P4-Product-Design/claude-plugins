---
block: Browsing Tool
section: Templates
node: "6501:5606"
depth: deep
aliases: [browse tool, mattress database, Shop All Mattresses]
status: current
replacement: ""
researched: 2026-12-14
---

# Browsing Tool

**What it is:** A "Shop All Mattresses" product browser. It opens with an affiliate disclosure, an H1 and promoted "Filter by" tiles (Best Sellers, Top-Rated, Mattress in a Box, On-Sale; a swipe row on mobile). Then comes a "Browse Products (219)" count with View Favorites and Sort By (default "Recommended"). A filter sidebar holds applied-filter chips, "Clear all filters" and collapsible groups for Size, Firmness, Sleep Position, Personal Factors, Features, Special Offers, Categories, Material and Brand (Show/Hide Filters on mobile). Cards run 3-up on desktop and tablet, 1-up on mobile, each with a tag, title, rating, promo, "Check Price" and "Quick View".
**Its job:** Let shoppers narrow a large set of mattresses to a few that fit them, then click through to a retailer.

## Findings

| # | Finding | Fit | Type | Evidence | Source | Year |
|---|---|---|---|---|---|---|
| F1 | Users need to see and remove applied filters at a glance. 20% of sites don't show an applied-filter overview, so users can't confirm what's on. | Desktop and mobile · e-commerce | Benchmark | Baymard benchmark, 170+ sites, 21,000+ scored parameters | [Baymard: Product list and filtering, current state](https://baymard.com/blog/current-state-product-list-and-filtering) | 2025 |
| F2 | Users expect to sort by price, user rating, best selling and newest. 69% of sites miss at least one. | Desktop and mobile · e-commerce | Benchmark | Baymard benchmark (same) | [Baymard: Product list and filtering, current state](https://baymard.com/blog/current-state-product-list-and-filtering) | 2025 |
| F3 | When users can't pick several values in one filter, they repeat apply-and-reset cycles. 14% of sites force this. | Desktop and mobile · e-commerce | Benchmark | Baymard benchmark (same) | [Baymard: Product list and filtering, current state](https://baymard.com/blog/current-state-product-list-and-filtering) | 2025 |
| F4 | Most users' first move on a product list is looking for filters. Promoting a few key filters at the top helps, especially on mobile. | Desktop and mobile · e-commerce | Benchmark | Baymard usability testing; 61% of benchmarked sites don't promote filters | [Baymard: Promoting important filters](https://baymard.com/research-articles/promoting-product-filters) | 2023 |
| F5 | Promoted filter tiles should filter the current list, not open a siloed subcategory, show how many products match, and also appear in the sidebar. | Desktop and mobile · e-commerce | Benchmark | Baymard usability testing (same article) | [Baymard: Promoting important filters](https://baymard.com/research-articles/promoting-product-filters) | 2023 |
| F6 | Live filtering suits exploring users only if results update within about a second. Otherwise an Apply button works better, especially on slow mobile connections. | Desktop and mobile · all traffic | Guidance | NN/g design guidance | [NN/g: Applying filters](https://www.nngroup.com/articles/applying-filters/) | 2016 |
| F7 | On mobile, filters on a separate screen hide the results. A tray over the results with a pinned count lets users see each filter's effect. | Mobile · all traffic | Guidance | NN/g design guidance; older, but still the reference for the tray pattern | [NN/g: Mobile faceted search with a tray](https://www.nngroup.com/articles/mobile-faceted-search/) | 2015 |
| F8 | Sorting by average rating alone pushes single-review products to the top. Users distrust them: 62% picked 4.5 stars (57 ratings) over 5 stars (4 ratings). | All devices · e-commerce | Benchmark | Survey of 670 people plus usability testing; 64% of sites don't weight rating count | [Baymard: Sort by customer ratings](https://baymard.com/blog/sort-by-customer-ratings) | 2024 |
| F9 | Users struggle to rank averages between 4 and 4.5 stars. Showing the rating count beside the stars raises trust in the rating and the site. | All devices · e-commerce | Benchmark | 5 surveys, 5,170+ respondents, plus testing | [Baymard: User perception of product ratings](https://baymard.com/research-articles/user-perception-of-product-ratings) | 2023 |
| F10 | Quick views help with visually driven products but add friction for spec-driven ones. Mobile users mistook them for the full product page. | Desktop and mobile · e-commerce | Benchmark | Baymard usability testing (2022 retest) | [Baymard: Quick views on mobile and desktop](https://baymard.com/blog/mobile-desktop-quick-views) | 2022 |
| F11 | With "Load more", users browsed more than with pagination and read items more closely than with infinite scroll. Show 15–30 items first on mobile. | Desktop and mobile · e-commerce | Benchmark | Baymard usability testing of 50+ sites; older (2016) | [Baymard via Smashing: Pagination vs. infinite scroll vs. Load more](https://www.smashingmagazine.com/2016/03/pagination-infinite-scrolling-load-more-buttons/) | 2016 |
| F12 | Sending users back to the top after a product visit made them re-scan and caused abandonment, worse on mobile. 13% of sites do it. | Desktop and mobile · e-commerce | Benchmark | Baymard usability testing and benchmark | [Baymard: Return users to the same place](https://baymard.com/research-articles/return-same-place) | 2020 |
| F13 | A sortable side-by-side comparison shrank shoppers' shortlists while raising their quality. | Desktop (simulated store) · lab | Study | Controlled experiment; older, but still the standard reference on decision aids | [Häubl & Trifts: Interactive decision aids](https://ideas.repec.org/a/inm/ormksc/v19y2000i1p4-21.html) | 2000 |
| F14 | Large assortments cause more deferral and regret when the choice is complex or shoppers are unsure what they want. | Lab and field · not device-specific | Study | Meta-analysis, 99 observations, N = 7,202 | [Chernev et al.: Choice overload](https://www.kellogg.northwestern.edu/academics-research/research/detail/2015/when-product-assortment-leads-to-choice-overload-a-conceptual/) | 2015 |
| F15 | A supposedly neutral comparison tool that ranks companies by what they pay is a deceptive pattern. | All devices · all traffic | Platform doc | FTC staff report on dark patterns | [FTC: Bringing Dark Patterns to Light](https://www.ftc.gov/reports/bringing-dark-patterns-light) | 2022 |
| F16 | Filter URLs can create endless crawlable pages. Block the ones Search doesn't need, or use consistent parameters and return 404 for empty combinations. | All devices · organic | Platform doc | Google crawling documentation | [Google: Managing crawling of faceted navigation](https://developers.google.com/crawling/docs/faceted-navigation) | 2025 |
| F17 | Result counts and "no results" messages that update without a reload must be announced to screen readers (WCAG AA). | All devices · all traffic | Platform doc | WCAG 2.2 SC 4.1.3 Status Messages | [W3C: Understanding Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html) | 2026 |

## What to check in a design

- Applied filters show as removable chips with "Clear all", visible on mobile without opening the panel (F1, F7).
- Sort offers price, rating, best selling and newest, and the default sort is named and explained (F2, F15).
- Each filter group allows several values at once (F3).
- Promoted tiles filter the current list, show match counts, and also appear in the sidebar (F4, F5).
- Mobile filters are collapsed by default. Opening them doesn't push the products a screen down, and the result count stays visible while filtering (F6, F7).
- Results update within about a second of each filter change, or the panel has an Apply button (F6).
- Rating sort weights the number of ratings, and cards show the count, not just stars (F8, F9).
- Cards carry the key mattress specs themselves (type, firmness, price), and Quick View doesn't stand in for them (F10).
- Mobile shows 15–30 cards before "Load more", and Back returns users to the card they left (F11, F12).
- Favorites lead to a side-by-side comparison of the shortlist (F13).
- The page helps unsure shoppers narrow down, e.g. a quiz link or promoted filters near the top (F4, F14).
- "Recommended" ordering is editorial and disclosed, not driven by commission (F15).
- Empty filter combinations show a no-results state with a reset, and filter URLs are handled for crawling (F16, F17).
- Count changes are announced to screen readers (F17).

## Where sources disagree

- **Live vs. Apply filtering:** NN/g leans toward an Apply button, especially on mobile (F6). Baymard's promoted-filter and applied-filter guidance assumes the list updates as users filter (F1, F4). Speed decides: under about a second, live works.
- **Quick views:** Baymard found them useful for visually driven products and a hindrance for spec-driven ones (F10). Mattresses sit closer to spec-driven, so lean on rich cards.

## Gaps

- How affiliate shoppers, who click out rather than add to cart, use Favorites and Quick View.
- Whether "Check Price" on every card brings more or better clicks than routing through a review page first.
- The best default sort for an affiliate product list.
- How paid traffic behaves on a browse tool compared with organic.
- Whether a large count ("219 products") reassures shoppers or overwhelms them.
