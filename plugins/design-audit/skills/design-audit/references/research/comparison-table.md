---
block: Comparison Table
section: Product Block Library
node: "160:6714"
depth: deep
aliases: [CT, comparison table]
status: current
replacement: ""
researched: 2026-12-14
---

# Comparison Table

**What it is:** A side-by-side table with one column per product (image, linked product name, star rating, then rows such as firmness, material, a cooling check mark and "best for"), a Check Price button in each column and fixed row labels on the left. It scrolls sideways when products overflow. The Review Page version adds a highlighted navy first column, a "Read Review" link, a bulleted product list above, and a "Swipe to view more" hint on mobile.
**Its job:** Readers compare the picks on a few key attributes, then click out to the retailer for the one that fits.

## Findings

| # | Finding | Fit | Type | Evidence | Source | Year |
|---|---|---|---|---|---|---|
| F1 | Static comparison tables work best with fewer than 5 products. On mobile, about 2 fit side by side before reading suffers. | All devices · all traffic | Guidance | Expert article built on site examples; no new study | [NN/g: Comparison tables for products, services, and features](https://www.nngroup.com/articles/comparison-tables/) | 2024 |
| F2 | People scan tables row by row in a "lawn mower" path. On long tables they forget which column is which and scroll back up. | All devices · all traffic | Study | Eyetracking observations, most often on comparison tables; total sample not stated | [NN/g: The lawn-mower eyetracking pattern](https://www.nngroup.com/articles/lawn-mower-pattern/) | 2020 |
| F3 | Shoppers scan faster when product names, images and prices stay pinned while they scroll, and when rows that are identical across products are hidden. | All devices · all traffic | Benchmark | Large-scale usability testing on retailer compare tools (Best Buy, B&H, Newegg and others) | [Baymard: 4 ways to optimize comparison for scanning](https://baymard.com/research-articles/user-friendly-comparison-tools) | 2022 |
| F4 | Cells that only make sense with their row label break people's scan. Repeated values make them reread, and jargon makes their eyes jump between cells. | All devices · all traffic | Study | Same eyetracking work as F2; NN/g advises grouping yes/no rows and moving empty rows to the end | [NN/g: The lawn-mower eyetracking pattern](https://www.nngroup.com/articles/lawn-mower-pattern/) | 2020 |
| F5 | Check marks can't stand alone. People need visible row lines, shading or spacing to trace a symbol back to its attribute. | All devices · all traffic | Guidance | Expert article; Baymard's 2022 testing (F3) also found row lines or zebra shading help users keep their place | [NN/g: Comparison tables for products, services, and features](https://www.nngroup.com/articles/comparison-tables/) | 2024 |
| F6 | On phones, sideways scrolling works only if people see more columns exist: a cut-off column or arrows inside the table, labels locked. | Mobile · all traffic | Guidance | Review of mobile tables on retail, finance and sports sites; dots were easy to miss | [NN/g: Mobile tables](https://www.nngroup.com/articles/mobile-tables/) | 2017 |
| F7 | Inline scroll areas caused many problems on desktop. On mobile, some people never noticed a row scrolled and assumed nothing more was there. | Desktop and mobile · all traffic | Benchmark | Large-scale usability testing of horizontal scroll areas in product lists | [Baymard: Mobile interactive color swatches](https://baymard.com/research-articles/mobile-interactive-color-swatches) | 2023 |
| F8 | 67% of desktop testers on spec-heavy sites used comparison features. On mobile, only 3 of 38 people did. | Desktop vs mobile · all traffic | Benchmark | Usability testing; mobile sample was 38 people on two sites with compare tools (user-built tools, not static tables) | [Baymard: Provide comparison features for spec-driven industries](https://baymard.com/research-articles/provide-comparison-features) | 2022 |
| F9 | A product-by-attribute comparison grid led shoppers to shortlist fewer products, and better ones. | Desktop (lab) · all traffic | Study | Controlled experiment in a simulated online store; *Marketing Science*. Older than 10 years, still the standard reference on comparison matrices | [Häubl & Trifts: Effects of interactive decision aids](https://ideas.repec.org/a/inm/ormksc/v19y2000i1p4-21.html) | 2000 |
| F10 | More options overwhelm people most when products are complex, their preferences are unclear, or they want a quick decision. | All devices · all traffic | Study | Meta-analysis of 99 observations, 7,202 people; *Journal of Consumer Psychology* | [Chernev, Böckenholt & Goodman: Choice overload meta-analysis](https://www.kellogg.northwestern.edu/faculty/research/detail/2015/when-product-assortment-leads-to-choice-overload-a-conceptual) | 2015 |
| F11 | Shoppers trust a rating more when they see how many gave it. Between 4 and 4.5, stars alone don't let them rank products. | All devices · all traffic | Benchmark | Five surveys, 5,170+ respondents; nearly twice as many chose 4.5 stars from 57 ratings over 5 stars from 4 | [Baymard: Users' perception of product ratings](https://baymard.com/research-articles/user-perception-of-product-ratings) | 2023 |
| F12 | People read a star rating as higher than the same rating written as a number, and will pay more for it. | Not stated · all traffic | Study | Experiments; *Journal of Marketing Research* (sample not given in the release read) | [UBC: Stars beat stats when it comes to shopping decisions](https://news.ubc.ca/2025/04/stars-beat-stats-when-it-comes-to-shopping-decisions/) | 2025 |
| F13 | A highlighted "recommended" column drew people's first look sooner in one layout, and people picked it more often. | Desktop · not stated | Guidance | Industry eyetracking test of a SaaS pricing table plus a stated-choice question; sample not given in the text; hypothetical purchase | [CXL Institute: Highlighting a recommended pricing plan](https://speero.com/post/the-effects-of-highlighting-a-recommended-pricing-plan-original-research) | 2016 |
| F14 | People who can't tell colors apart miss a column that is marked by color alone. It needs a label, border or icon too. | All devices · all traffic | Platform doc | WCAG 2.2 SC 1.4.1 Use of Color, level A | [W3C: Understanding use of color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) | 2023 |
| F15 | Screen-reader users hear which product and attribute a cell belongs to only if names and labels are marked as headers, with a caption. | All devices · all traffic | Platform doc | W3C WAI tables tutorial: `th` with `scope="col"` and `scope="row"`, plus `caption` | [W3C: Tables with two headers](https://www.w3.org/WAI/tutorials/tables/two-headers/) | 2019 |
| F16 | Screen-reader users get nothing from a check mark or star image unless it has a text alternative ("Cooling: yes", "4.5 out of 5"). | All devices · all traffic | Platform doc | WCAG 2.2 SC 1.1.1 Non-text Content, level A | [W3C: Understanding non-text content](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html) | 2023 |
| F17 | Zoomed-in and small-screen users can scroll a table sideways inside its own container, but the page around it must not scroll sideways at 320px. | Mobile and zoomed desktop · all traffic | Platform doc | WCAG 2.2 SC 1.4.10 Reflow, level AA; data tables are excepted, surrounding content is not | [W3C: Understanding reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) | 2023 |
| F18 | Google wants review comparisons to cover alternatives and say which product suits which use. It also suggests linking to more than one seller. | All devices · organic | Platform doc | Google Search Central review guidance, last updated Dec 2025 | [Google: Write high quality reviews](https://developers.google.com/search/docs/specialty/ecommerce/write-high-quality-reviews) | 2025 |
| F19 | People with limited dexterity mis-tap small buttons and links packed into narrow columns. Each target needs at least 24×24px, or enough space around it. | All devices · all traffic | Platform doc | WCAG 2.2 SC 2.5.8 Target Size (Minimum), level AA | [W3C: Understanding target size (minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) | 2023 |

## What to check in a design

- No more than 5 products in view on desktop and about 2 columns visible at a time on mobile (F1, F10)
- Product name, image and Check Price stay pinned when the table is taller than the screen (F2, F3)
- The row-label column stays fixed while product columns scroll sideways (F6)
- A cut-off last column or arrows inside the table show that more products exist; a "Swipe to view more" line above the table isn't enough on its own (F6, F7)
- On desktop, every column fits without sideways scrolling, or visible, clickable next and previous controls are provided (F7)
- Rows that are identical for every product are dropped (F3, F4)
- Each cell reads on its own ("Soft: 6/10", not "6"), and check-mark rows are grouped together (F4, F5)
- Rows are separated by lines or shading so check marks can be traced to their attribute (F5)
- The table is designed for desktop comparison first; the mobile version isn't the only proof it works (F8)
- Rows cover the attributes readers use to choose between picks, such as "best for," firmness and price, not specs that rarely differ (F9, F18)
- Ratings show their source (editorial score or customer rating) and, for customer ratings, the count (F11, F12)
- A highlighted column carries a text label such as "Our pick," not color alone (F13, F14)
- Product names are column headers, attribute labels are row headers, and the table has a caption (F15)
- Check marks, dashes and stars have text alternatives (F16)
- The table scrolls inside its own container, and the page doesn't scroll sideways at 320px (F17)
- Check Price and Read Review targets are at least 44px tall on mobile, the P4 standard (WCAG's minimum is 24px) (F19)

## Where sources disagree

- **Comparison on mobile:** NN/g (F1, F6) says mobile tables should still support some comparison with about 2 columns and signaled scrolling. Baymard (F8) found almost no mobile shoppers used comparison tools. Baymard tested tools where users pick the products; a static table on an editorial page isn't the same thing.
- **Sideways scrolling:** NN/g (F6) calls it acceptable on mobile if it's clearly signaled. Baymard (F7) advises caution with inline scroll areas on mobile and avoiding them on desktop.
- **Choice overload:** Chernev et al. (F10) find a reliable effect once complexity and preference uncertainty are accounted for. An earlier meta-analysis of 50 experiments found an average effect of about zero ([Scheibehenne, Greifeneder & Todd 2010](https://econpapers.repec.org/RePEc:oup:jconrs:v:37:y:2010:i:3:p:409-425)).

## Gaps

- No public research covers static comparison tables inside editorial affiliate roundups. The studies cover retailer compare tools and pricing tables.
- No research says how many columns or rows lead readers to click out most, or where on a roundup the table works best.
- No research on editorial pages shows whether a highlighted "featured" column shifts clicks toward that product. F13 is one industry test on a SaaS pricing page.
- No research compares a Check Price button in every column with a single "Read Review" link per product.
- No public data compares how paid and organic visitors use a comparison table.
