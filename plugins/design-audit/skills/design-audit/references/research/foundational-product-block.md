---
block: Foundational Product Block
section: Product Block Library
node: "6060:38382"
depth: deep
aliases: [FPB]
status: current
replacement: ""
researched: 2026-12-14
---

# Foundational Product Block

**What it is:** A full product card with these parts:
- A superlative header with a score: the Sleepopolis Score on organic pages, a customer rating on paid roundups.
- An image carousel with a thumbnail strip, the brand and product name, product tags, icon highlights and a promo box.
- A full-width "Check Price" button, plus links to the video and the full review.
- A dark tab bar (Overview, Who It's For, Pros & Cons, Shipping & Returns, Bottom Line). On mobile the tab bar scrolls sideways.

**Its job:** Readers judge one product from its images, score and highlights, open tabs for detail, then click out to the retailer.

## Findings

| # | Finding | Fit | Type | Evidence | Source | Year |
|---|---|---|---|---|---|---|
| F1 | People focus on the default tab and often ignore the rest, so non-default tabs should hold only supplemental content. | All devices · all traffic | Guidance | Expert guidance; 2024 update of a 2007 article, reviewed 2026 | [NN/g: Tabs, used right](https://www.nngroup.com/articles/tabs-used-right/) | 2024 |
| F2 | On product pages, users repeatedly overlooked core content inside horizontal tabs. Baymard recommends expanded sections on desktop and collapsed sections on mobile. | Desktop and mobile · all traffic | Benchmark | Large-scale usability testing, re-confirmed in 2026; 29% of benchmarked sites still use tabs | [Baymard: Avoid horizontal tabs](https://baymard.com/blog/avoid-horizontal-tabs) | 2018, upd. 2026 |
| F3 | Tabs suit content people needn't compare side by side. Use few tabs, one- or two-word plain labels, and two cues for the active tab. | All devices · all traffic | Guidance | Expert guidance | [NN/g: Tabs, used right](https://www.nngroup.com/articles/tabs-used-right/) | 2024 |
| F4 | On mobile, a tab bar that overflows becomes a carousel, and people find the hidden tabs less often. Accordions often work better on mobile. | Mobile · all traffic | Guidance | Expert guidance | [NN/g: Tabs, used right](https://www.nngroup.com/articles/tabs-used-right/) | 2024 |
| F5 | Keyboard and screen-reader users need tablist, tab and tabpanel roles, aria-selected, and arrow keys to move between tabs. | All devices · all traffic | Platform doc | WAI-ARIA Authoring Practices, tabs pattern | [W3C: ARIA APG tabs pattern](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) | Undated (live page, 2026) |
| F6 | 56% of users start by exploring the product images. 42% try to judge size from them, so in-scale shots (a person on the product) matter. | All devices · all traffic | Benchmark | Product-page usability study plus a 60-site benchmark | [Baymard: In-scale product images](https://baymard.com/blog/in-scale-product-images) | 2017 |
| F7 | Without thumbnails, desktop users tend to miss extra images. Mobile users swipe through galleries whatever indicator is shown. | Desktop and mobile · all traffic | Benchmark | Usability testing; 94% of desktop and 34% of mobile sites use thumbnails | [Baymard: Always use thumbnails](https://baymard.com/blog/always-use-thumbnails-additional-images) | 2020, upd. 2026 |
| F8 | When a thumbnail strip is cut short, users assume they've seen every image. A partly cut-off last thumbnail signals that there are more. | Desktop and mobile · all traffic | Benchmark | Usability testing; arrows and "+N" thumbnails also tested | [Baymard: Signpost hidden thumbnails](https://baymard.com/blog/truncating-product-gallery-thumbnails) | 2017 |
| F9 | Motion that starts by itself and runs over 5 seconds, such as GIFs or auto-advancing carousels, needs a way to pause, stop or hide it. | All devices · all traffic | Platform doc | WCAG 2.2 SC 2.2.2 Pause, Stop, Hide, level A | [W3C: Understanding pause, stop, hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html) | 2023 |
| F10 | Nearly twice as many people pick 4.5 stars from 57 ratings over 5 stars from 4 ratings. Without a count, people can't judge an average. | All devices · all traffic | Benchmark | Five surveys, 5,170+ respondents | [Baymard: User perception of product ratings](https://baymard.com/blog/user-perception-of-product-ratings) | 2023, upd. 2025 |
| F11 | People read partial stars as about 0.12 points higher than the rating and numerals as 0.05 lower. Stars that look complete reduce the error. | All devices · all traffic | Study | 12 experiments; *Journal of Marketing Research* | [Sirwani, Kumar & Thomas: Overestimating stars](https://www.ama.org/research-insights/research-insight-consumers-perceive-star-ratings-to-be-higher-than-numerals/) | 2025 |
| F12 | Average user ratings track measured quality poorly. Shoppers still lean on them heavily and ignore how few ratings stand behind them. | All devices · all traffic | Study | 1,272 products in 120 categories compared with Consumer Reports; *Journal of Consumer Research* | [de Langhe, Fernbach & Lichtenstein: Navigating by the stars](https://www.colorado.edu/business/node/9868) | 2016 |
| F13 | A top rating paired with cons reads as inconsistent. A moderate rating backed by pros and cons reads as more credible. | All devices · all traffic | Study | Experiments; *Journal of Consumer Psychology*. Older than 10 years, but still the core study on whether ratings and written arguments agree | [Schlosser: Pros and cons in reviews](https://foster.uw.edu/news/pros-cons/) | 2011 |
| F14 | Google wants first-hand evidence (your own photos and measurements), pros and cons from your own testing, and a reason why each "best" pick is best. | All devices · organic | Platform doc | Google Search Central product-review guidance, last updated Dec 2025 | [Google: Write high quality reviews](https://developers.google.com/search/docs/specialty/ecommerce/write-high-quality-product-reviews) | 2025 |
| F15 | People skip boxed, tinted or promo-styled content in the middle of a page as if it were an ad. | All devices · all traffic | Study | Eyetracking, 26 people | [NN/g: Banner blindness revisited](https://www.nngroup.com/articles/banner-blindness-old-and-new-findings/) | 2018 |
| F16 | When links and buttons don't look clickable, people take 22% longer to find their target and make 25% more fixations. | Desktop · all traffic | Study | Eyetracking, 71 people, 9 page pairs | [NN/g: Flat UI elements attract less attention](https://www.nngroup.com/articles/flat-ui-less-attention-cause-uncertainty/) | 2017 |
| F17 | Tooltips disappear and don't work on touchscreens. Keep essential information visible, and make "i" tips open on tap and on keyboard focus. | All devices · all traffic | Guidance | Expert guidance | [NN/g: Tooltip guidelines](https://www.nngroup.com/articles/tooltip-guidelines/) | 2019 |
| F18 | Readers who jump straight to a product skip the top disclosure. The FTC says one disclosure works only if seen together with the link. | All devices · all traffic | Platform doc | FTC Endorsement Guides FAQ (regulator guidance) | [FTC: Endorsement Guides, what people are asking](https://www.ftc.gov/business-guidance/resources/ftcs-endorsement-guides-what-people-are-asking) | 2023 |
| F19 | Screen-reader users need every repeated "Check Price" to carry its product name through its container or an aria-label. | All devices · all traffic | Platform doc | WCAG 2.2 SC 2.4.4 Link Purpose (In Context), level A | [W3C: Understanding link purpose (in context)](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html) | 2023 |

## What to check in a design

- The facts people need to choose (firmness, who it suits, price range, the key pro and con) are visible without opening a tab (F1, F2)
- Comparison facts are not split across tabs (F3)
- Tab labels are one or two plain words, and the active tab has two cues, such as fill plus weight (F3)
- On mobile, the tab bar shows that more tabs exist, or the content becomes collapsed sections (F4)
- Tabs carry tablist, tab and tabpanel roles, and arrow keys move between them (F5)
- The image order includes an in-scale shot of a person on the product (F6)
- Desktop shows thumbnails, and the last thumbnail is cut off or shows "+N" when there are more images (F7, F8)
- The bounce-test GIF stops within 5 seconds or has a pause control (F9)
- Customer ratings show their count, and the source is labeled ("Sleepopolis Score" or "Customer Rating") (F10, F12)
- Partial stars are drawn so they don't look complete, and the number sits beside the stars (F11)
- The score matches the pros and cons: a top score doesn't sit beside heavy cons (F13)
- Organic versions lead with original testing photos and show pros and cons from that testing (F14)
- The promo box doesn't look like an ad unit: no banner styling, and it sits next to the price and CTA (F15)
- "Check Price" reads as a button, and "Watch Video Review" and "Read Full Review" read as links (F16)
- The score's "i" tip opens on tap and on keyboard focus, and can be dismissed (F17)
- A disclosure is visible near the block's CTA, or near the jump target readers land on (F18)
- Each "Check Price" names its product for screen readers (F19)
- Tap targets are at least 44px (P4 standard)

## Where sources disagree

- **Tabs vs. sections:** NN/g (F3, F4) says tabs often suit desktop and accordions suit mobile. Baymard's product-page testing (F2) says to avoid horizontal tabs on both and use expanded sections on desktop.
- **Ratings:** Baymard (F10) treats rating averages and counts as essential decision information. de Langhe et al. (F12) show averages are a weak quality signal that shoppers over-trust. Both agree that shoppers lean on them heavily.

## Gaps

- No public research covers tabbed product cards inside editorial roundups, as opposed to retailer product pages.
- No research compares an editorial score with a customer rating on affiliate pages.
- No research covers image order, such as a testing photo first or a brand photo first.
- No research covers how many tags or highlights a card should carry, or how to word a promo box.
- No public data shows how organic and paid visitors use product cards differently.
