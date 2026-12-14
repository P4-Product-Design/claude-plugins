---
block: Comparison Block
section: Product Block Library
node: "6060:38381"
depth: deep
aliases: []
status: current
replacement: ""
researched: 2026-12-14
---

# Comparison Block

**What it is:** A headline and short description above stacked product rows. Each row has a thumbnail, product name, product type, a "4.5/5" star rating, a "Check Price" button and a "Product Name Review" link. On mobile, each row becomes a tall card with a large image and a full-width button.
**Its job:** Readers compare a short set of products on a few attributes, then pick one to check its price or read its review.

## Findings

| # | Finding | Fit | Type | Evidence | Source | Year |
|---|---|---|---|---|---|---|
| F1 | Comparisons work best with about five items. Past that, people need filters to narrow the set. | All devices · all traffic | Guidance | Expert guidance | [NN/g: Comparison tables](https://www.nngroup.com/articles/comparison-tables/) | 2024 |
| F2 | Compare the attributes people care about, in plain terms. Missing or inconsistent attributes quickly make a comparison useless. | All devices · all traffic | Guidance | Expert guidance | [NN/g: Comparison tables](https://www.nngroup.com/articles/comparison-tables/) | 2024 |
| F3 | Phones rarely fit more than two items side by side. Stacking or tabbing the items keeps them readable but loses the side-by-side comparison. | Mobile · all traffic | Guidance | Expert guidance | [NN/g: Comparison tables](https://www.nngroup.com/articles/comparison-tables/) | 2024 |
| F4 | On spec-heavy sites, 67% of desktop testers used comparison features. On mobile, 3 of 38 did. | Desktop and mobile · all traffic | Benchmark | Usability testing plus benchmark; 17% of spec-driven sites lack a comparison tool | [Baymard: Provide comparison features](https://baymard.com/blog/provide-comparison-features) | 2022 |
| F5 | A comparison matrix led shoppers to smaller, better consideration sets and improved some measures of decision quality. | Desktop (lab) · all traffic | Study | Controlled experiment in a simulated online store; *Marketing Science*. Older than 10 years, but still the standard reference on comparison matrices | [Häubl & Trifts: Interactive decision aids](https://ideas.repec.org/a/inm/ormksc/v19y2000i1p4-21.html) | 2000 |
| F6 | Shoppers decide from what each row shows: price, title or type, thumbnail, and rating with count. Product type helps when names are vague. | Desktop and mobile · all traffic | Benchmark | Usability testing; 50% of sites show inadequate list-item information | [Baymard: What to display in product listings](https://baymard.com/blog/product-listing-information) | 2023 |
| F7 | When one row lacks an attribute the others show, users drop that product. Say "not available" rather than leave it blank. | Desktop and mobile · all traffic | Benchmark | Usability testing; 64% of sites display list-item attributes poorly | [Baymard: List item design](https://baymard.com/blog/list-item-design-ecommerce) | 2023 |
| F8 | Nearly twice as many people pick 4.5 stars from 57 ratings over 5 stars from 4 ratings. Without a count, people can't judge an average. | All devices · all traffic | Benchmark | Five surveys, 5,170+ respondents | [Baymard: User perception of product ratings](https://baymard.com/blog/user-perception-of-product-ratings) | 2023, upd. 2025 |
| F9 | People read partial stars as about 0.12 points higher than the rating and numerals as 0.05 lower, so "4.5/5" plus stars pull in opposite directions. | All devices · all traffic | Study | 12 experiments; *Journal of Marketing Research* | [Sirwani, Kumar & Thomas: Overestimating stars](https://www.ama.org/research-insights/research-insight-consumers-perceive-star-ratings-to-be-higher-than-numerals/) | 2025 |
| F10 | Shoppers lean heavily on average user ratings, even though those ratings track measured quality poorly. | All devices · all traffic | Study | 1,272 products in 120 categories compared with Consumer Reports; *Journal of Consumer Research* | [de Langhe, Fernbach & Lichtenstein: Navigating by the stars](https://www.colorado.edu/business/node/9868) | 2016 |
| F11 | People open higher-ranked items more. Once they open an item, its rank doesn't change whether they buy. | All devices (not split) · on-site search | Study | Field experiment with randomized Expedia rankings; *Marketing Science* | [Ursu: The power of rankings](https://econpapers.repec.org/RePEc:inm:ormksc:v:37:y:2018:i:4:p:530-552) | 2018 |
| F12 | Google wants reviews to cover comparable options, say which product suits which use, and link to more than one seller. | All devices · organic | Platform doc | Google Search Central product-review guidance, last updated Dec 2025 | [Google: Write high quality reviews](https://developers.google.com/search/docs/specialty/ecommerce/write-high-quality-product-reviews) | 2025 |
| F13 | Mobile tables that scroll sideways must show that more columns exist, with arrows or a cut-off column, and must lock the first column. | Mobile · all traffic | Guidance | Expert guidance | [NN/g: Mobile tables](https://www.nngroup.com/articles/mobile-tables/) | 2017 |
| F14 | When links don't look clickable, people take 22% longer to find their target and make 25% more fixations. | Desktop · all traffic | Study | Eyetracking, 71 people, 9 page pairs | [NN/g: Flat UI elements attract less attention](https://www.nngroup.com/articles/flat-ui-less-attention-cause-uncertainty/) | 2017 |
| F15 | Attention stays near the top: 57% of viewing time goes above the fold and 74% to the first two screens, so lower rows get less. | Desktop · all traffic | Study | Eyetracking, 120 people, 130,000+ fixations | [NN/g: Scrolling and attention](https://www.nngroup.com/articles/scrolling-and-attention/) | 2018 |
| F16 | People scan down the left edge and read only the first words of each line. Whatever starts a row gets seen most. | All devices · all traffic | Study | Eyetracking heatmaps of 45+ and 47 people, plus mobile gaze replays | [NN/g: F-shaped pattern of reading](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/) | 2017 |
| F17 | Screen-reader users need every repeated "Check Price" and "Review" link to get its product name from the same row or cell, or from an aria-label. | All devices · all traffic | Platform doc | WCAG 2.2 SC 2.4.4 Link Purpose (In Context), level A | [W3C: Understanding link purpose (in context)](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html) | 2023 |
| F18 | Each button and link in a row needs a 24×24px target, or enough spacing from its neighbor. | All devices · all traffic | Platform doc | WCAG 2.2 SC 2.5.8 Target Size (Minimum), level AA | [W3C: Understanding target size (minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) | 2023 |

## What to check in a design

- The block compares about five products or fewer (F1)
- Columns are attributes shoppers decide on, and every row fills every column (F2, F7)
- On mobile, each stacked card keeps the same fields in the same order so readers can compare (F3)
- The comparison works without a separate compare tool, since mobile users rarely use one (F4)
- The block narrows the set to a short list rather than repeating the whole roundup (F5)
- Each row shows a thumbnail, name, product type and rating; price is shown or deliberately left out (F6)
- The rating shows its count and its source, such as "Sleepopolis Score" or "Customer Rating" (F8, F10)
- Partial stars don't look complete (F9)
- Row order matches the page's ranking, with Best Overall first (F11)
- Each row says what the product is best for, not only its type (F12)
- If the block scrolls sideways on mobile, a cut-off column shows that it does (F13)
- The "Review" link looks like a link and is clearly secondary to "Check Price" (F14)
- On mobile, the stacked cards are short enough that lower rows still get seen (F15)
- The product name sits at the left of each row, not after a wide thumbnail (F16)
- Repeated "Check Price" and "Review" links carry their product name for screen readers (F17)
- Tap targets are at least 44px with clear spacing between "Check Price" and "Review" (P4 standard; WCAG's minimum is 24px) (F18)

## Where sources disagree

- **Comparison on mobile:** NN/g (F3) says to support some comparison on mobile. Baymard (F4) found almost no mobile testers used comparison tools.
- **Rating format:** Sirwani et al. (F9) find that stars read high and numerals read low. Showing both may not cancel out, and the study doesn't test the two together.

## Gaps

- No public research covers compact comparison rows (rather than full comparison tables) on editorial roundups.
- No research covers where a comparison block should sit in a roundup, or which attributes mattress or fitness shoppers compare on.
- No public research covers whether a "Review" link next to "Check Price" pulls clicks away from the retailer link.
