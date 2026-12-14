---
block: Product Rows
section: Product Block Library
node: "160:6705"
depth: deep
aliases: []
status: current
replacement: ""
researched: 2026-12-14
---

# Product Rows

**What it is:** A sideways-scrolling row of small product cards, with "Drag to view more" on desktop and "Swipe to view more" on mobile, and a hover outline on desktop. The base card holds an image, promo note, product tag, title, star rating, description, price (with an optional struck-through sale price), Check Price and Learn More buttons and a Quick View link. Two presets trim it: "Promo Cards" (name, deal text, View Sale button, View All link) and "People Also Bought" (tag, title, rating, promo, Check Price).
**Its job:** Readers browse related products or current deals in a compact strip, then click out to one that catches their eye.

## Findings

| # | Finding | Fit | Type | Evidence | Source | Year |
|---|---|---|---|---|---|---|
| F1 | Inline scroll rows caused many problems on desktop. On mobile, some people never noticed a row scrolled and assumed nothing more was there. | Desktop and mobile · all traffic | Benchmark | Large-scale usability testing; Baymard advises a clearly cut-off last item and visible arrows, or avoiding inline scrolling | [Baymard: Mobile interactive color swatches](https://baymard.com/research-articles/mobile-interactive-color-swatches) | 2023 |
| F2 | Desktop users rarely scroll sideways. In eyetracking, people never looked at a product strip's arrows, so never saw the other products. | Desktop · all traffic | Guidance | Eyetracking heatmaps and test observations; sample not stated. Older than 10 years, still NN/g's reference on horizontal scrolling | [NN/g: Beware horizontal scrolling](https://www.nngroup.com/articles/horizontal-scrolling/) | 2014 |
| F3 | People miss items past the first few in a sliding row. A peek of the next card, in-row controls and 5 or fewer items help. | All devices · all traffic | Guidance | NN/g eyetracking and observation; first published 2013, reviewed Aug 2026 | [NN/g: Carousel usability](https://www.nngroup.com/articles/designing-effective-carousels/) | 2013 |
| F4 | People who can't drag precisely need another way to move the row, such as previous and next buttons. | All devices · all traffic | Platform doc | WCAG 2.2 SC 2.5.7 Dragging Movements, level AA; covers custom drag and swipe, not native scrollbars | [W3C: Understanding dragging movements](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html) | 2023 |
| F5 | Keyboard and screen-reader users need labeled previous and next buttons, and a pause control if the row ever moves on its own. | All devices · all traffic | Platform doc | WAI-ARIA Authoring Practices carousel pattern; undated living doc, read Dec 2026 | [W3C: Carousel pattern](https://www.w3.org/WAI/ARIA/apg/patterns/carousel/) | 2026 |
| F6 | People ignore suggested products, or open each one to check, when the card lacks a clear thumbnail, full name, price or rating with count. | Desktop and mobile · all traffic | Benchmark | Usability testing plus benchmark: 68% of desktop sites miss at least one of these on cross-sells | [Baymard: 6 list item attributes for cross-sell recommendations](https://baymard.com/research-articles/product-page-suggestions-information) | 2021 |
| F7 | One suggestion that looks unrelated makes people distrust every suggestion. Lists based only on what others bought were often irrelevant. | All devices · all traffic | Benchmark | Checkout usability testing; 52% of desktop sites showed irrelevant or "others bought" cross-sells | [Baymard: Product recommendations in the cart](https://baymard.com/research-articles/product-recommendations-cart) | 2021 |
| F8 | People judge suggestions better when the heading says why they're shown. Mixed lists are hard to use, and rows low on the page get missed. | All devices · all traffic | Guidance | Qualitative user research on recommendation features; sample not stated | [NN/g: UX guidelines for recommended content](https://www.nngroup.com/articles/recommendation-guidelines/) | 2018 |
| F9 | For spec-heavy products, most people ignore Quick View, and some open it by accident when aiming for the product. | All devices · all traffic | Benchmark | Usability testing on Newegg, Grainger and Northern Tool; 21% of spec-driven sites offer Quick Views | [Baymard: Avoid Quick Views for spec-driven products](https://baymard.com/research-articles/ecommerce-quick-views) | 2023 |
| F10 | Repeated generic labels like "Learn More" tell people little about the destination, and screen-reader users can't tell them apart. | All devices · all traffic | Guidance | Expert article. Older than 10 years, still NN/g's reference on link labels | [NN/g: "Learn more" links](https://www.nngroup.com/articles/learn-more-links/) | 2015 |
| F11 | When buttons and links look flat or unclickable, people take 22% longer to find them and look around more. | Desktop · all traffic | Study | Eyetracking, 71 people, 9 page pairs | [NN/g: Flat UI elements attract less attention](https://www.nngroup.com/articles/flat-ui-less-attention-cause-uncertainty/) | 2017 |
| F12 | Shoppers spot a sale when the old price is struck through next to a bolder new price, with the offer text right beside it. | Desktop and mobile · all traffic | Benchmark | Product page testing plus benchmark: 14% of desktop sites put offers far from the price | [Baymard: Displaying price discounts](https://baymard.com/research-articles/product-page-price-discounts) | 2022 |
| F13 | People skip anything styled like an ad: tinted boxes, promo badges, and content next to ads. | All devices · all traffic | Study | Eyetracking, 26 people, with findings back to 1997 | [NN/g: Banner blindness revisited](https://www.nngroup.com/articles/banner-blindness-old-and-new-findings/) | 2018 |
| F14 | Shoppers trust a rating more when they see how many people gave it; stars alone don't let them rank similar products. | All devices · all traffic | Benchmark | Five surveys, 5,170+ respondents | [Baymard: Users' perception of product ratings](https://baymard.com/research-articles/user-perception-of-product-ratings) | 2023 |
| F15 | People with limited dexterity mis-tap small links and buttons. Each target needs at least 24×24px, or enough space around it. | All devices · all traffic | Platform doc | WCAG 2.2 SC 2.5.8 Target Size (Minimum), level AA | [W3C: Understanding target size (minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) | 2023 |

## What to check in a design

- The last visible card is clearly cut off so readers can see the row continues (F1, F3)
- On desktop, cards fit without sideways scrolling, or visible previous and next arrows sit inside the row; arrows don't appear only on hover (F1, F2, F4)
- Anything readers must see to choose isn't hidden off-screen in the row (F2)
- The row holds 5 or fewer cards, or shows how many there are and where the reader is (F3)
- Previous and next buttons are labeled for screen readers, and the row never moves on its own (F4, F5)
- Each card shows a clear image, the full product name, the price and a rating with its count; Promo Cards without a price is a finding (F6, F14)
- "People Also Bought" items clearly relate to the page's product; one off-topic card is a finding (F7)
- The row's heading says why these products are shown, and the row isn't placed so low that few readers reach it (F8)
- Quick View is dropped for spec-heavy products like mattresses and gym equipment (F9)
- Button labels name the action or destination ("Check Price at [retailer]," "See [product] deals"); "Learn More," "View Sale" and "View All" are findings (F10)
- Each card has one clear primary button; outlined and text-only actions look clickable without hover (F11)
- Sale prices show the old price struck through beside the new one, with the deal text next to it (F12)
- Promo cards read as editorial picks, not as an ad strip (F13)
- Buttons and the Quick View link are at least 44px tall on mobile, the P4 standard (WCAG's minimum is 24px) (F15)

## Where sources disagree

- **Sideways rows on mobile:** Baymard (F1) found swiping itself easy for mobile users once they noticed the row, but still advises caution or avoiding inline scroll areas. NN/g (F3) treats a peek of the next card as enough of a signal.

## Gaps

- No public research covers product rows on editorial affiliate pages; the studies cover retailer product pages, carts and homepage carousels.
- No research says how many cards a row should hold or how many readers swipe past the first two.
- No research compares Promo Cards with full product cards for click-outs.
- No research says how many actions a card can carry (Check Price, Learn More, Quick View) before readers hesitate.
