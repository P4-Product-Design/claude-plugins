# Block taxonomy

The blocks a design can use, from the **SO UI Kit (UPDATED)** Figma file (key `j2c1kPiEBk954qhPZyzXQG`). Every audit identifies the blocks on the page with this list, then gathers research and test history for each one.

## Read the live list first

At the start of each audit, call `get_metadata` on the UI Kit with no node ID. It lists every page:

- **Blocks** are the pages indented with `↳` under these four headers: `🟦 Templates / Patterns`, `✳️ Product Block Library`, `❇️ Block Library` and `⚛️ Molecules`.
- **Variants** are the pages indented with `-` under a block, such as Sticky Table of Contents. They share the parent's research but keep their own test history. The tables below list them under their block with `↳`.
- **Archived** blocks are the pages under `Archived`.
- `(DEPRECATING)` in a page name means the block is on its way out.

A block on the live list that isn't in this file is new: treat it as a block with no prebuilt research (SKILL.md, Step 4). A block in this file that's gone from the live list has been removed: any use of it is a finding. If the UI Kit can't be read, use this file and say so in the evidence line.

**Last checked:** Dec 14, 2026. All 73 blocks and 5 archived blocks matched.

## How to read the tables

- **Depth** sets how deep the research goes (see `research/_format.md`). **Deep:** templates and product blocks. **Standard:** content blocks. **Light:** molecules.
- **P4 Product** is the block's page in the Notion "P4 Products" database (`collection://f2cf149e-9ffe-4294-a594-4d81f0a80da3`), given as its 32-character page ID. Product Tickets link to it through their "P4 Products" relation, which is the most reliable way to find a block's tests. "(archived)" means the Notion page is archived; its old tests still count.
- **Test names** are the names and abbreviations P4 tickets use for the block. Match them case-insensitively against the ticket's Idea. Many tickets have no P4 Products link, so name matching is still needed.
- **Generic names** match too much on their own: roundup, RU, RUs, paid template, PMax, header, header image, hero, banner, promo, video, title, H1, headline, nav, accordion, FAQ, top of page. Count one only together with a block ID, the template link, or a second, specific name, and confirm it in the Takeaway.
- **Match P4 Product IDs in full.** Several IDs share their first 14 characters (Homepage, Buttons, Navigation, Chatbot and Imagery all start `231930dda5e080`).
- **Banners:** countdown, promo and sale banners link to Promo Banner (`2cc930dda5e080c1843aea5cdafe1896`), not Hero Banner.
- **The template link** (Roundup or Paid Roundup) is on most roundup tickets. On its own it says a test ran on that template, not which block it was about: read the Takeaway for that.

## 🟦 Templates (9) · deep

| Block | Node | P4 Product | Test names |
|---|---|---|---|
| Home | `620:12` | Homepage `231930dda5e080958b7bfbdf0cdfe422` | homepage, HP |
| Hub | `7051:6457` | — | hub, hub page |
| Roundup | `2642:2212` | [O] Roundup Template `e338d746dbfd4735a9500f15b7b23c29` | roundup, RU, RUs, best-of, BIC RU, [O] roundup |
| Paid Roundup | `6925:8819` | [P] Roundup Template `f9d67e30881a4bb8bfa20236355836aa` | paid RU, paid roundup, paid template, NB (non-brand), PMax, /pm/, Bing |
| Reviews | `2643:2` | Organic Review Template `75fac086f9bb42d39f150d56ffa32e51` · Paid Brand Review `80c4d02804c041a7aae8b6382f866bc6` | review, reviews, review template, brand review |
| Branded Sales Page | `10830:5547` | — | sales page, branded page |
| Quizzes | `9503:7891` | Quizzes `bb70b52f503343d5b642947f83c5d63e` | 3QQ, 3 Question Quiz, quiz |
| Calculators | `6904:6340` | Calculators `46e6c51d2bbf441bbfefde6c9ca24080` | calculator |
| Browsing Tool | `6501:5606` | Browsing Tool `5b99bbf05f34481b99412d8ea8eda418` (archived) | browsing tool |

## ✳️ Product Block Library (12) · deep

| Block | Node | P4 Product | Test names | Status |
|---|---|---|---|---|
| Listicle | `5993:18544` | Listicle Block `57fbf5230c344a83ad15cfa9006a3beb` | listicle, deals listicle, sub-listicle, top picks, first listicle, superlative | current |
| Foundational Product Block | `6060:38382` | Foundational Product Block `7eadacbb5f7148c69676713295fc0dd4` | FPB, product block, tabbed product block, product highlights, SO score | current |
| Product Block Lite | `6060:38384` | Product Block Lite `229930dda5e08097beaaf058b09ce166` | PBL, PBLs, expandable PBL, paid panel | current |
| Comparison Block | `6060:38381` | Comparison Widget `7537092dd4da457194be9a6aea587280` (match unconfirmed) | comparison block, comparison widget | current |
| Comparison Table | `160:6714` | Roundups Comparison Table `73bd845cf9f448b78e01b968b4a876b7` · Reviews Comparison Table `5f5aec76e8874bc2a048b8ed0409db65` | CT, comparison table, comp table, table placement, AirTable | current |
| Accessory Block | `6060:38379` | Accessory Block `273930dda5e080f08523f3eae216532c` (archived) | accessory block, accessories | current |
| Product Rows | `160:6705` | Product Rows `3d87009896cd4cce88dded30c7638224` | product rows | current |
| Podium for PMax Pages | `9719:22353` | — | podium, top 3 | current |
| Legacy Product Block | `160:6717` | — | legacy product block | current |
| Paid Product Block | `336:1748` | — | paid product block | DEPRECATING |
| Product Block | `6060:38383` | — | (old) product block | DEPRECATING |
| Quick Links | `6060:39560` | — | quick links, jump links, jumplinks | DEPRECATING |

## ❇️ Block Library (33) · standard

| Block | Node | P4 Product | Test names |
|---|---|---|---|
| Accordion | `160:6413` | Accordion / FAQs `27c0c302a1a54146ad8386f3bb15eca4` | accordion |
| Article List | `160:6708` | Article List `6c9973babf2f44b0b74cd65d959e3b75` | article list |
| Author Biography | `160:6690` | Author Biography `88df4c7ed62748b09c8a14d43113de6d` | author bio, author biography |
| Bibliography | `160:6691` | Bibliography `a3b12ac6d1a84c97b2b3281662719aca` (archived) | bibliography, sources, citations |
| Byline Blocks | `160:6696` | Standard Byline `0f78553028ad4f8997475d968c092693` | byline, expanded byline, fact-checked, How We Tested, methodology, trust statement |
| Callout | `160:6692` | Callout `a20ff1ebc5cc4c5cbbac13fe595cda21` | callout, top pick callout, top-pick box, Editor's Pick, Best in Rest |
| Category Filters | `160:6699` | — | category filters, filters |
| Content Carousel | `4130:861` | — | content carousel |
| Customer Testimonial | `7739:1375` | Customer Testimonial `234930dda5e0808b96bbd13a3a9d88a5` | testimonial, testimonials, UGC |
| Customizable Table | `160:6716` | Customizable Table `6f8ec45019d543bc9906d0b59ae80a07` | customizable table |
| Data Viz | `160:6693` | Data Viz `9ae0037b39274912836c6903d32be314` | data viz, data-viz icons, infographic, performance scores |
| Expandable Container | `4041:142` | Expandable Container `234930dda5e080bbb81de26c9c71dd72` | collapsed container, mini review, mini reviews, Read More, collapse |
| FAQ | `8002:1148` | Accordion / FAQs `27c0c302a1a54146ad8386f3bb15eca4` | FAQ, FAQs |
| Featured Article | `7321:1057` | Featured Article Block `233930dda5e080bf9bafd3aecbd5bf77` | featured article |
| Hero Banner | `7052:5387` | — | hero, hero banner, header image |
| Hero Carousel | `160:6698` | Hero Carousel `f111d833556c4f67a40da6fe9dd0af75` (archived) | hero carousel |
| Image & Text | `160:6701` | Image and Text `ab9958b1d3c34c4991e7c75db92cfa86` | image and text |
| Image Carousel | `160:6700` | Image Carousel `1f693d4302b94a8ea6b7028978a47290` | image carousel, gallery, GIFs, image order |
| List with Icons | `160:6702` | — | list with icons, icon list |
| Logo Grouping | `160:6704` | — | logos, as seen in |
| Mattress Layers | `2202:1216` | Mattress Layers Graphics `8c61cf500c7e46e69530d5431c02d13a` (archived) | mattress layers |
| Media & Text | `8063:1053` | Media & Text Block `28b930dda5e080e693b6d103b362bcc7` | media and text |
| Product List | `6310:13629` | — | product list |
| Pros & Cons | `160:6706` | Pro/Cons List `e74ad3b57d6b48a88fc274ee6d2e1983` | pros and cons, pros & cons |
| Quotes | `160:6707` | Quote `e1ada9b6941f4e1fbadb2b7a9600cf57` | quote, quotes |
| Quizzes | `4074:203` | Quizzes `bb70b52f503343d5b642947f83c5d63e` · Product Quiz `234930dda5e0809eab41f0c363b75efd` (archived) | 3QQ, quiz |
| Scrollable Container | `7684:1237` | Scrollable Container `248930dda5e0800d94f6cb134ede3125` | scrollable container |
| Sleeping Positions Chart | `4103:3272` | — | sleeping positions |
| Tabbed Content Block | `8311:3295` | Tabbed Blocks `710418cbc0af4fdab5f7e6776020e5fc` | tabs, tabbed content |
| Table of Contents | `160:6710` | Table of Contents `2de3bcd709e04f639b56ae53bf9d691e` | ToC, TOC, table of contents |
| ↳ Sticky Table of Contents | `10698:69824` | Table of Contents `2de3bcd709e04f639b56ae53bf9d691e` | sticky ToC, sticky TOC |
| Video with Timestamp | `6270:883` | Video `79b0225f368049da84ead74346ca79eb` | video, timestamps |
| YouTube Video (Lazy Load) | `6060:40608` | Video `79b0225f368049da84ead74346ca79eb` | video, YouTube |

## ⚛️ Molecules (19) · light

| Block | Node | P4 Product | Test names |
|---|---|---|---|
| Article Titles | `2568:4653` | — | H1, title, headline |
| Avatars | `325:22540` | — | avatar |
| Badges | `8682:18867` | — | badge, badges, superlative |
| Breadcrumbs | `460:22713` | — | breadcrumbs |
| Body Copy | `2586:10437` | — | intro, body copy, text size |
| Buttons | `52:10` | Button / CTA `231930dda5e0806ba79acf4e249cfbcf` | CTA, button, Check Price, CTA color, rounded buttons |
| Dividers | `2817:1498` | — | divider |
| Helpful UI | `5853:6057` | — | — |
| Inputs | `2557:57` | — | input, form field |
| Lists | `160:6703` | — | list |
| Navigation | `24:6553` | Navigation / Menu `231930dda5e080f1aeb2ec1cca71bd33` | nav, site nav, header, mega menu, nav arrows |
| ↳ Promo Banner Updates | `8649:57821` | Promo Banner `2cc930dda5e080c1843aea5cdafe1896` | promo banner, brand banner |
| ↳ Paid Navigation | `8784:67168` | Navigation / Menu `231930dda5e080f1aeb2ec1cca71bd33` | paid nav, paid-specific nav |
| Pagination | `10:9060` | — | pagination |
| Promo Cards | `2082:13422` | — | promo, promo code, coupon |
| Star Ratings | `2574:1346` | Customer Rating `8523388f6b244cb68c967d486e98b6b6` (archived) | star rating, customer rating |
| Tooltips | `408:22830` | Tooltips `232930dda5e08087b300c0edcfdf6901` | tooltip |
| Tags/Chips | `2828:25567` | — | tag, chip |
| Tables | `5917:44241` | — | table |

## Archived (5)

Any use of these is a finding.

| Block | Node | P4 Product |
|---|---|---|
| Expert Reviewer (DEPRECATING) | `160:6697` | — |
| Countdown Timer (DEPRECATING) | `160:6694` | Countdown Timer Block `1ee68f65a71544f1b61bb0aac29bfb1c` (archived) |
| Image & Text Exploration | `7873:69524` | — |
| Bundle Block (DEPRECATING) | `6060:38380` | — |
| Team Member (DEPRECATING) | `6060:40081` | — |

## Page-level test names

These tests are about the page rather than one block. Match them to the template, plus the block named in brackets when the design has it.

| Test names | Scope |
|---|---|
| top of page, top-of-page, above the fold | Template (Byline Blocks, Callout, Hero Banner) |
| section headers, headers between blocks | Template (Article Titles) |
| page width, sidebar, page length | Template |
| modal, pop-up, popup | Template · Notion: Modal `cc8c0cb0dfca4f528511ea984febbbf0` |
| chat, chatbot, Drift | Template · Notion: Chatbot `231930dda5e0806090fed913e3f3cef1` (archived) |
| imagery, illustrations, photography | Template · Notion: Imagery `231930dda5e080b599c2ccfbc57b8c05` |
| countdown, timer | Archived Countdown Timer |
| disclosure, affiliate disclosure | Template |
| new tab, links open in new tabs | Template |
| recommender tool, Right Mattress Tool | Quizzes · Notion: Recommender Tool `1daf348c81504544b5c87cb6c9e25375`, Right Mattress Tool `ba3b9e3eddd248ec838b06338369b211` (both archived) |

## Other brands' kits

Sister brands' UI kits use their own block names. Map each of their blocks to the SO name above before matching tests, and note the mapping in the evidence line. The kits' Figma links aren't recorded yet: ask the user for them the first time an audit needs one, and add them here.

| Brand | UI kit | Notes |
|---|---|---|
| Sleepopolis (SO) | `j2c1kPiEBk954qhPZyzXQG` | This file's source |
