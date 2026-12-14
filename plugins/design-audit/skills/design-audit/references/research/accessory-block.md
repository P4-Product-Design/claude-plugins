---
block: Accessory Block
section: Product Block Library
node: "6060:38379"
depth: deep
aliases: []
status: current
replacement: ""
researched: 2026-12-14
---

# Accessory Block

**What it is:** A product card for an accessory, with an image, name, short description, Sleepopolis Score stars, a "Read Full Review" link, a Check Price button and a promo note. A collapsible "Product Details" panel below lists who it suits and icon-labelled specs (material, trial period, shipping, firmness, warranty, price range). The card stacks on mobile; on desktop the image, text and button sit side by side above the panel.
**Its job:** Readers size up an add-on product, such as a pillow or protector, and click out to buy it.

## Findings

| # | Finding | Fit | Type | Evidence | Source | Year |
|---|---|---|---|---|---|---|
| F1 | People ignore suggested products, or open each one to check, when the card lacks a clear thumbnail, full name, price or rating with count. | Desktop and mobile · all traffic | Benchmark | Large-scale usability testing plus benchmark: 68% of desktop sites miss at least one of these on cross-sells | [Baymard: 6 list item attributes for cross-sell recommendations](https://baymard.com/research-articles/product-page-suggestions-information) | 2021 |
| F2 | Mobile cards that drop details make people dismiss good matches, because tapping into each product is slow. | Mobile · all traffic | Benchmark | Same testing as F1; Baymard recommends the same details on mobile and desktop | [Baymard: 6 list item attributes for cross-sell recommendations](https://baymard.com/research-articles/product-page-suggestions-information) | 2021 |
| F3 | One suggestion that looks unrelated makes people distrust every suggestion and skip them all. | All devices · all traffic | Benchmark | Checkout usability testing; 52% of desktop sites showed irrelevant or "others bought" cross-sells | [Baymard: Product recommendations in the cart](https://baymard.com/research-articles/product-recommendations-cart) | 2021 |
| F4 | People get confused when add-ons and alternative products share one list. Separate, labeled groups help them tell which is which. | All devices · all traffic | Benchmark | Benchmark of 50 top sites plus usability testing. Older than 10 years, still Baymard's reference article on accessory vs alternative suggestions | [Baymard: Recommend both alternative and supplementary products](https://baymard.com/research-articles/product-page-suggestions) | 2014 |
| F5 | People judge a suggestion faster when the heading says why it's shown, and get unsure with vague labels. | All devices · all traffic | Guidance | Qualitative user research on recommendation features; sample not stated | [NN/g: UX guidelines for recommended content](https://www.nngroup.com/articles/recommendation-guidelines/) | 2018 |
| F6 | People overlook product details hidden behind tabs, even when looking for them. Testing favors expanded sections on desktop, collapsed ones on long mobile pages. | Desktop and mobile · all traffic | Benchmark | Many rounds of large-scale product page testing; article updated Jul 2026 | [Baymard: Avoid horizontal tabs for product page sections](https://baymard.com/research-articles/avoid-horizontal-tabs) | 2026 |
| F7 | When people need most of the content, collapsing it just adds clicks. Vague headings and missing carets mean they never open it. | Desktop · all traffic | Guidance | Expert article drawing on NN/g scanning research | [NN/g: Accordions on desktop](https://www.nngroup.com/articles/accordions-on-desktop/) | 2023 |
| F8 | On phones, a long open section loses people: they scroll far to close it or mistake it for a new page. Sticky headings help. | Mobile · all traffic | Guidance | Expert review of live mobile sites, one tested control. Older than 10 years, still NN/g's reference on mobile accordions | [NN/g: Accordions on mobile](https://www.nngroup.com/articles/mobile-accordions/) | 2015 |
| F9 | Keyboard and screen-reader users can open a panel only if its header is a button that announces whether it's expanded. | All devices · all traffic | Platform doc | WAI-ARIA Authoring Practices accordion pattern (`button` in a heading, `aria-expanded`); undated living doc, read Dec 2026 | [W3C: Accordion pattern](https://www.w3.org/WAI/ARIA/apg/patterns/accordion/) | 2026 |
| F10 | People skip boxes that look like ads: tinted rectangles, promo styling, and anything sitting next to an ad. | All devices · all traffic | Study | Eyetracking, 26 people, with findings back to 1997 | [NN/g: Banner blindness revisited](https://www.nngroup.com/articles/banner-blindness-old-and-new-findings/) | 2018 |
| F11 | People notice offers placed next to the price far more than distant ones, and feel misled when conditions only show up later. | All devices · all traffic | Guidance | Observations from NN/g ecommerce usability research; sample not stated | [NN/g: Communicating discounts](https://www.nngroup.com/articles/communicating-discounts/) | 2019 |
| F12 | Shoppers struggle to tie an offer to a product when it sits far from the price, and read reworded repeats as separate offers. | Desktop and mobile · all traffic | Benchmark | Product page testing plus benchmark: 14% of desktop sites put offers far from the price, 19% repeat them confusingly | [Baymard: Displaying price discounts](https://baymard.com/research-articles/product-page-price-discounts) | 2022 |
| F13 | People read a star rating as higher than the same number, and will pay more for it. | Not stated · all traffic | Study | Experiments; *Journal of Marketing Research* (sample not given in the release read) | [UBC: Stars beat stats when it comes to shopping decisions](https://news.ubc.ca/2025/04/stars-beat-stats-when-it-comes-to-shopping-decisions/) | 2025 |
| F14 | Shoppers lean on average customer ratings, yet the higher-rated product tested better only 57% of the time. | All devices · all traffic | Study | 1,272 products in 120 categories vs Consumer Reports tests; *Journal of Consumer Research* | [ScienceDaily: Online ratings vs quality (de Langhe et al.)](https://sciencedaily.com/releases/2016/04/160428132610.htm) | 2016 |
| F15 | A generic link label tells people little about where it goes, and screen-reader users can't tell identical labels apart. | All devices · all traffic | Guidance | Expert article. Older than 10 years, still NN/g's reference on link labels | [NN/g: "Learn more" links](https://www.nngroup.com/articles/learn-more-links/) | 2015 |

## What to check in a design

- The card shows a clear image, the full product name, the price and the rating source without opening the panel; price isn't only a "$$$$$" range inside Product Details (F1)
- The mobile card keeps the same details as desktop (F2)
- Every accessory clearly relates to the page's main product; one off-topic item is a finding (F3)
- Accessories sit in their own labeled group, apart from alternative products (F4)
- The block's heading says why these items are shown, such as "Pairs well with your mattress" (F5)
- Specs readers need to choose are visible; a collapsed Product Details panel is fine on mobile, but desktop shows it open (F6, F7)
- On mobile, a long open panel keeps its heading sticky or has a close control near the end (F8)
- The panel header is a real button with expanded/collapsed state and a visible caret (F7, F9)
- The promo note reads as part of the card, not as a tinted ad box (F10)
- The promo sits next to the Check Price button and states its condition plainly; a deal that needs a mattress purchase says so on an accessory card (F11, F12)
- The promo's wording matches the same offer elsewhere on the page (F12)
- The Sleepopolis Score is labeled as an editorial score so readers don't take it for customer ratings (F13, F14)
- "Read Full Review" names the product, e.g. "Read our [product] review" (F15)

## Where sources disagree

- **Collapsed details on desktop:** Baymard (F6) and NN/g (F7) agree that content most readers need should be open on desktop. NN/g still calls accordions useful for product details people only sometimes need. Which case accessory specs fall into hasn't been tested.

## Gaps

- No public research covers accessory or add-on cards on editorial review pages; Baymard's work covers retailer product pages and carts.
- No research says how many accessories a roundup or review page should show, or where on the page they work best.
- No research covers promos that need another purchase ("with a mattress purchase") shown on an accessory card.
- No research compares an editorial test score with a customer rating on the same card.
