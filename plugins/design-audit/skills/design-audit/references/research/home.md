---
block: Home
section: Templates
node: "620:12"
depth: deep
aliases: [homepage, home page, home, HP]
status: current
replacement: ""
researched: 2026-12-14
---

# Home

**What it is:** The site homepage, in mobile and desktop frames: a featured-article carousel next to quiz and calculator cards, a row of icon category links, an expert spotlight, latest news and reviews, a newsletter signup, topic cards, a video, "Our Commitment to You" trust links, a logo wall of reviewed brands with comparison and review buttons, and "Featured in" press logos.
**Its job:** Show visitors what the site is and why to trust it, then send them on to a category, a top review or roundup, or a tool.

## Findings

| # | Finding | Fit | Type | Evidence | Source | Year |
|---|---|---|---|---|---|---|
| F1 | Visitors must grasp at a glance what the site is and what they can do. Use a top-left logo, clear tagline and concrete content examples. | All devices · all traffic | Guidance | Principles drawn from NN/g's homepage research. No new data | [NN/g: Homepage Design: 5 Fundamental Principles](https://www.nngroup.com/articles/homepage-design-principles/) | 2024 |
| F2 | Most visitors land deep in the site, not on the homepage. They return to it as an escape route and to find categories. | All devices · all traffic | Benchmark | 17,000+ UX scores across 180+ sites, plus usability testing. Ecommerce, not publishers | [Baymard: Ecommerce navigation best practices](https://baymard.com/blog/ecommerce-navigation-best-practice) | 2024 (updated 2026) |
| F3 | People often scroll past big carousel images and miss later slides. Use five slides at most, show progress, and don't auto-advance on mobile. | All devices · all traffic | Guidance | Usability observations. Cites eyetracking: animated, ad-like content gets looked at 27% of the time. Published 2013, reviewed 2026 | [NN/g: Designing Effective Carousels](https://www.nngroup.com/articles/designing-effective-carousels/) | 2013 (reviewed 2026) |
| F4 | A carousel that starts by itself and runs over 5 seconds needs a pause, stop or hide control. Auto-updating content gets no 5-second exemption. | All devices · all traffic | Platform doc | WCAG 2.2 SC 2.2.2, Level A | [W3C: Understanding Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html) | 2023 |
| F5 | Users skip anything that looks like an ad, and content next to it. On mobile, big standout graphics get mistaken for ads. | All devices · all traffic | Study | Eyetracking: 26 desktop participants, plus mobile gaze replays | [NN/g: Banner Blindness Revisited](https://www.nngroup.com/articles/banner-blindness-old-and-new-findings/) | 2018 |
| F6 | On desktop, 57% of viewing time goes above the fold and 74% to the first two screens. Users seldom reach modules placed lower down. | Desktop · all traffic | Study | Eyetracking: 120 people, 130,000+ fixations, 1920×1080 screens | [NN/g: Scrolling and Attention](https://www.nngroup.com/articles/scrolling-and-attention/) | 2018 |
| F7 | Hiding navigation behind a menu cut how often people used it and how much content they found, on both desktop and mobile. | All devices · all traffic | Study | 179 users on 6 sites. Mobile navigation use: 89% with partly visible navigation vs 44% with it fully hidden | [NN/g: Hamburger Menus and Hidden Navigation](https://www.nngroup.com/articles/find-navigation-mobile-even-hamburger/) | 2016 |
| F8 | With a centered logo, users were 6 times as likely to fail to reach the homepage in one click as with a left-aligned one. | Device not stated · all traffic | Study | 50 users on 14 retail sites; p < 0.05 | [NN/g: Centered Logos Hurt Website Navigation](https://www.nngroup.com/articles/centered-logos/) | 2016 |
| F9 | Most icons are ambiguous to users. Only a few, like home, search and print, are understood everywhere, so category icons need visible text labels. | All devices · all traffic | Guidance | Older, but still NN/g's standard reference on icons | [NN/g: Icon Usability](https://www.nngroup.com/articles/icon-usability/) | 2014 |
| F10 | Users judge credibility on four things: professional design, being upfront, complete and current content, and links to outside sources such as third-party reviews. | All devices · all traffic | Guidance | Synthesis of NN/g's user research | [NN/g: Trustworthiness in Web Design](https://www.nngroup.com/articles/trustworthy-design/) | 2016 |
| F11 | People form a first impression in as little as 17–50ms. Sites that looked simple and followed familiar layouts rated most appealing. | Desktop · all traffic | Study | Lab: 119 website screenshots, IJHCS 70(11). Older, but the standard reference | [Tuch et al.: Visual complexity and prototypicality](https://research.google/pubs/the-role-of-visual-complexity-and-prototypicality-regarding-first-impression-of-websites-working-towards-understanding-aesthetic-judgments/) | 2012 |
| F12 | Google's raters check who runs the site and wrote its content, usually via About and Contact pages. Trust is E-E-A-T's most important part. | All devices · organic | Platform doc | Search Quality Rater Guidelines, Dec 10, 2026 version, §2.5.2 and §3.4 | [Google: Search Quality Rater Guidelines](https://static.googleusercontent.com/media/guidelines.raterhub.com/en//searchqualityevaluatorguidelines.pdf) | 2026 |
| F13 | A single affiliate disclosure on the homepage is not enough. Readers need the disclosure close to each recommendation. | All devices · all traffic | Platform doc | FTC staff FAQ on the 2023 Endorsement Guides (regulator, not a platform) | [FTC: Endorsement Guides FAQ](https://www.ftc.gov/business-guidance/resources/ftcs-endorsement-guides-what-people-are-asking) | 2023 |
| F14 | An embedded YouTube player loads about 540KB before anyone presses play. A static preview (about 3KB) loads the player only on click. | All devices · all traffic | Platform doc | Chrome Lighthouse docs. Page undated; it refers to Lighthouse 13 (2025) | [Chrome: Lazy load third-party resources with facades](https://developer.chrome.com/docs/lighthouse/performance/third-party-facades) | 2025 |
| F15 | Google's ranking systems use Core Web Vitals. Google also asks whether ads or interstitials distract from or get in the way of the main content. | All devices · organic | Platform doc | Undated page, read Dec 2026 | [Google: Understanding page experience](https://developers.google.com/search/docs/appearance/page-experience) | 2026 |
| F16 | Users felt overwhelmed by more than about 10 options. 96% of sites don't highlight where the user is in the main navigation. | All devices · all traffic | Benchmark | Same Baymard benchmark and testing as F2 | [Baymard: Ecommerce navigation best practices](https://baymard.com/blog/ecommerce-navigation-best-practice) | 2024 (updated 2026) |

## What to check in a design

- The first screen says what the site is (a tagline or statement) and shows real examples of its content, not just a brand image (F1).
- Category links are visible without opening a menu, there are about 10 or fewer of them, and each icon has a visible text label (F7, F9, F16).
- The logo sits top-left and links to the homepage (F8).
- The carousel has five slides or fewer, shows progress and has large controls. It doesn't auto-advance on mobile, has a pause control if it auto-advances anywhere, and nothing important lives only in a later slide (F3, F4).
- On mobile, the carousel doesn't fill the whole first screen: a heading or category link shows above the fold (F3, F6).
- Tool cards, promos and the brand logo wall don't look like ads, and no editorial module sits right next to an ad (F5).
- The page reaches About, methodology, editorial policy and expert reviewers within one click (F10, F12).
- The homepage isn't the site's only affiliate disclosure (F13).
- The video loads as a click-to-play preview, not a full embed on page load (F14).
- The hero image is light enough for a fast LCP, and no interstitial covers the page on arrival (F15).
- Sections share a small set of visual styles. Each new card or band style adds visual complexity (F11).

## Gaps

- No public research covers the homepages of affiliate review publishers: how much traffic or revenue they drive, or which modules (expert spotlight, latest news, brand logo wall) earn clicks.
- "Featured in" press logos: no credible public study on whether they raise trust or clicks. The CXL social-proof study often cited for this is no longer online.
- No credible research on where a newsletter signup belongs on a content homepage, or whether quiz and calculator cards in the hero beat featured articles.
