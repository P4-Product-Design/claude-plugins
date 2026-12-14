---
block: Legacy Product Block
section: Product Block Library
node: "160:6717"
depth: deep
aliases: []
status: current
replacement: ""
researched: 2026-12-14
---

# Legacy Product Block

**What it is:** A review-page product card with the brand and product name, an image, a short editorial blurb, Sleepopolis Score stars, a "Read [product] Review" link, a Check Price button and a promo box. Below it sit two accordions: "Product Details" (icon-labelled specs such as material, trial, shipping, firmness, warranty and price range) and "Our Recommendation" (sleeper types it suits, a customer quote, average customer rating, a video review link, a financing note and a second Check Price). It stacks into one column on mobile.
**Its job:** Readers on a review page get one product's key facts and verdict, then click out to the retailer.

## Findings

| # | Finding | Fit | Type | Evidence | Source | Year |
|---|---|---|---|---|---|---|
| F1 | People overlook product details hidden behind tabs, even when looking for them. Testing favors expanded sections on desktop, collapsed ones on long mobile pages. | Desktop and mobile · all traffic | Benchmark | Many rounds of large-scale product page testing; article updated Jul 2026 | [Baymard: Avoid horizontal tabs for product page sections](https://baymard.com/research-articles/avoid-horizontal-tabs) | 2026 |
| F2 | When people need most of the content, collapsing it just adds clicks. Vague headings and missing carets mean they never open it. | Desktop · all traffic | Guidance | Expert article drawing on NN/g scanning research | [NN/g: Accordions on desktop](https://www.nngroup.com/articles/accordions-on-desktop/) | 2023 |
| F3 | On phones, a long open section loses people: they scroll far to close it or mistake it for a new page. Sticky headings help. | Mobile · all traffic | Guidance | Expert review of live mobile sites, one tested control. Older than 10 years, still NN/g's reference on mobile accordions | [NN/g: Accordions on mobile](https://www.nngroup.com/articles/mobile-accordions/) | 2015 |
| F4 | Keyboard and screen-reader users can open a panel only if its header is a button that announces whether it's expanded. | All devices · all traffic | Platform doc | WAI-ARIA Authoring Practices accordion pattern; undated living doc, read Dec 2026 | [W3C: Accordion pattern](https://www.w3.org/WAI/ARIA/apg/patterns/accordion/) | 2026 |
| F5 | Google wants reviews to say who a product suits and why, show its drawbacks as well as its benefits, and back claims with first-hand evidence. | All devices · organic | Platform doc | Google Search Central review guidance, last updated Dec 2025 | [Google: Write high quality reviews](https://developers.google.com/search/docs/specialty/ecommerce/write-high-quality-reviews) | 2025 |
| F6 | Shoppers lean on average customer ratings, yet the higher-rated product tested better only 57% of the time. Ratings also run higher for pricier brands. | All devices · all traffic | Study | 1,272 products in 120 categories vs Consumer Reports tests; *Journal of Consumer Research* | [ScienceDaily: Online ratings vs quality (de Langhe et al.)](https://sciencedaily.com/releases/2016/04/160428132610.htm) | 2016 |
| F7 | Shoppers trust a rating more when they see how many people gave it. A "5/5" with no count gives them little to go on. | All devices · all traffic | Benchmark | Five surveys, 5,170+ respondents; nearly twice as many chose 4.5 stars from 57 ratings over 5 stars from 4 | [Baymard: Users' perception of product ratings](https://baymard.com/research-articles/user-perception-of-product-ratings) | 2023 |
| F8 | People read a star rating as higher than the same number, and will pay more for it. | Not stated · all traffic | Study | Experiments; *Journal of Marketing Research* (sample not given in the release read) | [UBC: Stars beat stats when it comes to shopping decisions](https://news.ubc.ca/2025/04/stars-beat-stats-when-it-comes-to-shopping-decisions/) | 2025 |
| F9 | A quote shown as a customer's must come from a real buyer and match their experience. The FTC bans fake or misrepresented testimonials. | All devices · all traffic | Platform doc | FTC final rule on fake reviews and testimonials (US regulation), announced Aug 2024 | [FTC: Final rule banning fake reviews and testimonials](https://www.ftc.gov/news-events/news/press-releases/2024/08/federal-trade-commission-announces-final-rule-banning-fake-reviews-testimonials) | 2024 |
| F10 | Readers can miss a disclosure at the very top of a page. The FTC says the closer it sits to the recommendation, the better. | All devices · all traffic | Platform doc | FTC Endorsement Guides FAQ (regulator guidance; Guides revised 2023) | [FTC: Endorsement Guides, what people are asking](https://www.ftc.gov/business-guidance/resources/ftcs-endorsement-guides-what-people-are-asking) | 2023 |
| F11 | People skip boxes that look like ads: tinted rectangles, promo styling, and anything sitting next to an ad. | All devices · all traffic | Study | Eyetracking, 26 people, with findings back to 1997 | [NN/g: Banner blindness revisited](https://www.nngroup.com/articles/banner-blindness-old-and-new-findings/) | 2018 |
| F12 | Shoppers miss offers placed far from the price and read reworded repeats as separate offers. Some lose trust when they can't find a price. | Desktop and mobile · all traffic | Benchmark | Product page testing plus benchmark: 14% of desktop sites put offers far from the price, 19% repeat them confusingly | [Baymard: Displaying price discounts](https://baymard.com/research-articles/product-page-price-discounts) | 2022 |
| F13 | People notice offers placed next to the price far more than distant ones, and feel misled when conditions only show up later. | All devices · all traffic | Guidance | Observations from NN/g ecommerce usability research; sample not stated | [NN/g: Communicating discounts](https://www.nngroup.com/articles/communicating-discounts/) | 2019 |
| F14 | A generic link label leaves people unsure where it goes, so they hesitate or open it just to check. Naming the destination fixes this. | All devices · all traffic | Guidance | Expert article. Older than 10 years, still NN/g's reference on link labels | [NN/g: "Learn more" links](https://www.nngroup.com/articles/learn-more-links/) | 2015 |
| F15 | Screen-reader users get nothing from star images or sleeper-type icons unless they have a text alternative ("Score: 5 out of 5"). | All devices · all traffic | Platform doc | WCAG 2.2 SC 1.1.1 Non-text Content, level A | [W3C: Understanding non-text content](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html) | 2023 |
| F16 | Attention stays near the top: 57% of viewing time goes above the fold and 74% to the first two screens. | Desktop · all traffic | Study | Eyetracking, 120 people, 130,000+ fixations on 1920×1080 screens | [NN/g: Scrolling and attention](https://www.nngroup.com/articles/scrolling-and-attention/) | 2018 |
| F17 | People with limited dexterity mis-tap small buttons and links. Each target needs at least 24×24px, or enough space around it. | All devices · all traffic | Platform doc | WCAG 2.2 SC 2.5.8 Target Size (Minimum), level AA | [W3C: Understanding target size (minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) | 2023 |

## What to check in a design

- On desktop, the specs and "who it's for" readers need are visible without opening an accordion (F1, F2)
- On mobile, the two accordions start closed, and the long "Our Recommendation" panel keeps its heading sticky or has a close control at its end (F1, F3)
- Accordion headings say what's inside, carry a visible caret, and are real buttons with expanded/collapsed state (F2, F4)
- The block says who the product suits and who it doesn't, with a drawback or two, tied to test results (F5)
- The Sleepopolis Score and the average customer rating are labeled so readers can tell an editorial test score from customer reviews (F6, F8)
- The average customer rating shows its count and source, not a bare "5/5" (F7)
- The customer quote is a real review from a named source, and the block doesn't present it as typical if it isn't (F9)
- An affiliate disclosure sits near the Check Price buttons, not only at the top of the page (F10)
- The promo box reads as part of the card, not as a tinted ad (F11)
- The promo sits next to the main Check Price button and uses the same wording as elsewhere on the page (F12, F13)
- A price or price range is visible on the card itself, not only inside Product Details (F12)
- Links name their destination ("Read our [product] review," "Watch the [product] video review") (F14)
- Stars and sleeper-type icons have text alternatives (F15)
- The first Check Price button and the key facts fall within the first screen of the block, not inside the accordions (F16)
- Check Price buttons and the review links are at least 44px tall on mobile, the P4 standard (WCAG's minimum is 24px) (F17)

## Where sources disagree

- **Collapsed details on desktop:** Baymard (F1) and NN/g (F2) agree that content most readers need should be open on desktop. NN/g still calls accordions useful for product details people only sometimes need. Which of this block's details count as needed hasn't been tested.

## Gaps

- No public research covers product cards on editorial review pages; the accordion and pricing studies cover retailer product pages.
- No research says whether showing both an editorial score and a customer rating helps or confuses readers.
- No research covers how many Check Price buttons a single product card should carry.
- No research covers financing notes or video review links on affiliate product cards.
