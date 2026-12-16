---
name: "paid-page-updates"
description: "Luke's paid page workflows: check brand sites for deal changes, audit affiliate links, log page changes to the sprint ticket, add promos to the calendar, and first-time setup."
---

# Paid Page Updates

## Start: pick the workflow

If the request already makes the workflow clear, skip the menu:
- Before/after screenshots or a described page change → **Part A** (log to the sprint ticket)
- A pasted promo schedule → **Part B** (promo calendar)
- "Overview", "set up", "how does this work", "I'm new", or similar → **Part F** (first-time setup)

Otherwise, ask with AskUserQuestion, using this exact question text so first-time users see how to reach setup:

**"What do you want to do with Paid Page Updates? (New here? Type “Overview” under Something else for setup and a tour.)"**

- Check sites for deals → **Part D**
- Audit links → **Part E**
- Log page changes in ticket → **Part A**
- Calendar or setup → ask a follow-up: "Add promos to the calendar" (**Part B**) or "First-time setup & overview" (**Part F**)

If the user types "Overview" (or anything similar) as their answer, go to **Part F**.

For **Part A**, follow up with: "Type it in" or "Before & after screenshots".
For **Parts D and E**, follow up with the property: All / NCOA / AARP / Fortune.

# Part F: First-time setup & overview

For someone new to the skill (or Luke on a new computer or account). Walk through it conversationally. Don't dump everything at once.

## Step 1: Overview

Give a short overview of what the skill does:
- **Check sites for deals**: reads the promo boxes on the paid roundup pages (NCOA, AARP, Fortune), visits each product's brand site once, and flags promos that changed, with a confidence level and suggested copy.
- **Audit links**: checks every affiliate link on the pages loads, lands on the right product and matches its block.
- **Log page changes in ticket**: adds page changes (typed in, or from before/after screenshots) to the current sprint's "Paid Page Updates" Notion ticket.
- **Add promos to the calendar**: turns a pasted brand promo schedule into entries on the "Paid Promos Starting & Ending" Notion calendar.
- **Paid Updates Skills (Notes page)**: a Notion page of brand-specific checking rules and open issues. The skill reads it before every check and adds to it whenever a result gets corrected.

## Step 2: Setup checklist

Check each item yourself where you can, and tell the user what's done and what they need to do:

1. **Connectors**: Notion is required. Check that the Notion tools are available. If they're missing, search the connector registry and suggest it.
2. **Notion access**: confirm you can fetch:
   - the Product Tasks data source `collection://4286402a-16cf-4fe0-ad9e-b598e0edeeb3`
   - the promo calendar `collection://797eccbd-ea46-4b12-ab79-2feccde442e4`
   - Paid Updates Skills, the Notes page (`437930dd-a5e0-8055-a590-fa3b14797d4c`)
   If any fail, the user needs to be given access in Notion.
3. **Allowed domains** (cuts down on approval prompts): ask the user, or their admin, to add these under Settings → Capabilities on claude.ai:
   - prod.fortune.pillarfour.com
   - shop.ncoa.pillarfour.com
   - aarp.pillarfour.com
   Test with `curl` on one page. A 200 means it worked. Changes usually only apply in a new session. Without them the skill still works, with two browser approvals per property.
4. **Google sign-in**: the page lists come from two Google Sheets (Fortune Paid P&L and Well Paid LPs), which are read in the built-in browser. Open the sheet there and, if it shows a Google sign-in page, ask the user to sign in once. The sign-in is saved for later runs. The user also needs view access to both sheets.
5. **Built-in browser**: deal checks and link audits need the Claude desktop app open, with the session linked to the user's computer. The first time each brand site is visited, the browser asks for permission. Tell the user to choose **"keep allowed"** so it's only asked once. The three pillarfour domains are treated as high-risk and ask on every action no matter what. That's expected.

## Step 3: Tips

- The skill uses the prod roundup pages, so checks don't interfere with live tests.
- Different affiliate links for the same product are just tracking. Deal checks look at one per product, and link audits check them all.
- Every finding has a confidence level. "Didn't see the old offer" is low confidence; "saw a different offer" is high.
- When a result is wrong, tell Claude why (e.g. "you have to click the CTA to see it"), and it's saved to the Notes page for next time.

End by offering to run a first deal check.

## Reference: the Notes page

Before any deal check or link audit, fetch **Paid Updates Skills** (Notion page `437930dd-a5e0-8055-a590-fa3b14797d4c`). It holds general rules, brand-specific checking notes and open issues. Follow its brand notes. They override the defaults below.

Whenever the user corrects a result (e.g. "click the CTA to see the $50 off", "that link is fine, it's for a test"), add or fix the brand note on that page in the right property callout and category toggle, so the next run checks it correctly. When they resolve an open issue, check it off.

## Reference: paid pages

Use the prod roundup pages. They avoid interfering with live tests. The page lists live in two Google Sheets. Read them fresh on every run, since pages go live and come down often. Check only pages marked live, using the prod URL, and skip everything else in deal checks and link audits.

| Property | Sheet tab | Prod URL column | Live when |
|---|---|---|---|
| **Fortune** | "All pages" in [Fortune Paid P&L](https://docs.google.com/spreadsheets/d/1N-TaHMGlQjywHc776d-bwqRlCHazjBVxnNTMAkFTXZw/edit?gid=261360025) (sheet `1N-TaHMGlQjywHc776d-bwqRlCHazjBVxnNTMAkFTXZw`, gid `261360025`) | Prod | Live = TRUE |
| **NCOA** | "NEW" in [Well Paid LPs](https://docs.google.com/spreadsheets/d/1LeZAR7vrBjdjk0ZHnS7gyBuy-ph3fvGFVk0inUueQtg/edit?gid=625172482) (sheet `1LeZAR7vrBjdjk0ZHnS7gyBuy-ph3fvGFVk0inUueQtg`, gid `625172482`) | Prod Link | Status = Live |
| **AARP** | "AARP MAS" in [Well Paid LPs](https://docs.google.com/spreadsheets/d/1LeZAR7vrBjdjk0ZHnS7gyBuy-ph3fvGFVk0inUueQtg/edit?gid=1783766) (sheet `1LeZAR7vrBjdjk0ZHnS7gyBuy-ph3fvGFVk0inUueQtg`, gid `1783766`) | Prod Link | Status = Live |

- **How to read a tab:** the Drive connector only returns a sheet's first tab, and these workbooks are too large to export whole. In the built-in browser (signed in to Google), open any `docs.google.com/spreadsheets` page, then run one `javascript_tool` call on that tab that `fetch()`es `/spreadsheets/d/<sheet id>/export?format=csv&gid=<gid>` for each tab you need. Parse the CSV properly: some cells (keywords) hold line breaks inside quotes. The header row isn't always the first row (the Well Paid LPs tabs start with a blank row), so find the row that holds the column names.
- **Live means exactly that value.** A blank or "NOT LIVE" status, or FALSE, is not live. If a row has no prod URL, skip it.
- **Duplicates:** if the same page appears in more than one row, treat it as live when any of its rows is live, and mention the duplicate.
- **Sign-in:** if the browser lands on a Google sign-in page, ask the user to sign in to Google in the built-in browser pane, then retry. Don't fall back to an old page list.

(ag1-review, when live, is a single-brand AG1 roundup: check each AG1 product's own offer on drinkag1.com.)

If the user gives a different page list, use theirs.

**Affiliate link hosts.** Links on the prod pages can use the pillarfour host. That's expected, not a bug. Swap the host before visiting:
- prod.fortune.pillarfour.com/go/ → shop.fortune.com/go/
- shop.ncoa.pillarfour.com/go/ → shop.ncoa.org/go/
- aarp.pillarfour.com/go/ → smartpicks.aarp.org/go/
bit.ly and Amazon links are visited as-is.

## Reference: reading the roundup pages

Read every page of a property in **one batch**:

1. **Try the direct route first.** In the cloud shell, `curl` one page. If it returns 200, fetch all of the property's pages that way and parse the HTML. No browser prompts are needed.
2. **If curl is blocked, use the built-in browser.** The pillarfour domains are treated as high-risk, so each browser action needs a one-time approval. Keep it to two approvals per property:
   - `request_access` (scope "once") → `navigate` to the property's first page
   - `request_access` (scope "once") → one `javascript_tool` call that `fetch()`es every page of the property (same origin), parses each with `DOMParser`, and returns all the extracted data at once.
   Never take extra per-page or follow-up actions on the pillarfour domains. If more data is needed, get it all in that one script.

In the script, for each page, extract:
- **Product blocks**: elements matching `[class*="product-container"]`, plus Product Block Lite rows (`[class*="block-lite"]`). For each block:
  - product name: `[class*="product-name"], [class*="__name"], h3, h4`
  - promo box: `[class*="deal-container"]:not([class*="link"])`. Header = container text minus the `[class*="deal-description"]` text minus "See Details". If there's no deal container, look for any `[class*="deal"], [class*="promo"], [class*="offer"]`, and record "(no promo box)" if none.
  - every affiliate link in the block (`a[href*="/go/"], a[href*="bit.ly"], a[href*="amazon"]`) and its link text
- **Affiliate links outside blocks** (intro lists, top-pick callouts, buttons) with their link text

Return compact results grouped by **product name**, with each distinct promo text and the pages it appears on. Don't trust a single selector. If a property returns zero blocks or a product has no name, inspect the class names and adjust before concluding anything.

## Reference: checking a brand page

Use the built-in browser. Brand sites, the redirect hosts (shop.fortune.com, shop.ncoa.org, smartpicks.aarp.org, bit.ly) and Amazon are normally saved as allowed. If a domain asks, `request_access` with scope "site" once.

- Open up to ~7 brand pages at a time in separate background tabs, then read each.
- **Wait for the page to finish loading** (~3-4s), then read it. Top banners, countdown bars and rotating banners load late.
- **Read both the page text and a screenshot of the top of the page**, since banners can be missing from the text. Bring the tab to the front before taking the screenshot.
- **Close pop-ups** (scratch-offs, email offers) before reading prices.
- **Click through** to the product page when the brand note says the deal only shows there.
- **Confirm the product section actually renders** (name, price, buy button near the top), not just "Add to cart" lower down.
- Never fill in quizzes, forms or checkout. If an offer only appears behind a health quiz or checkout, say so and suggest where the user might confirm it (e.g. the brand's own ads, the affiliate contact).
- If a page won't load from Claude's browser (e.g. Ro hair loss), mark it "couldn't load. Check on your phone" rather than calling it broken.
- Amazon pages: Subscribe & Save % isn't reliable. Note any coupon, but don't flag S&S changes. Retry once if Amazon shows a bot check.

## Reference: confidence levels

Give every finding a confidence level and say what it's based on:
- **High**: saw the new offer text or price directly (e.g. a different headline, a price change, a stale seasonal header like "Labor Day Sale").
- **Medium**: saw part of it, or the offer is close but ambiguous (e.g. a banner vs. the product page disagree).
- **Low**: only *didn't see* the old offer. Codes and add-ons often aren't shown on landing pages, so absence isn't proof.

# Part D: Check sites for deals

1. Fetch the Notes page.
2. Get the live pages for each chosen property from its sheet tab (see Reference: paid pages). Then read the roundup pages for the chosen property or properties.
3. **Group by unique product.** Different links for the same product are only tracking, so check one link per product (prefer the most common link). Separate products from the same brand (e.g. Audien Ion Pro 2 vs. Atom X) are each checked. Note any product whose promo text differs between pages; a stale header on one page is a finding in itself.
4. Visit each product's brand page and compare it with our promo box.
5. Report in this order:
   - **One table** with Product (pages) | On our pages | Brand site now | Source | Confidence | Suggested copy.
     - Source is just the link to the brand page where the promo was found.
     - Put any sale beyond plain Subscribe & Save in the table (sitewide sales, bundle deals, free gifts), even when our box still matches. Suggest "Keep as is" when no change is needed.
     - When 2+ products from the same brand have the same promo (on our pages and on the brand site), put them in one row.
     - Order the rows by product type (e.g. Medical Alert, Hearing Aids, Hair Loss, Creatine, Protein, NMN, TRT), not by confidence. Don't add a Type column; the order is enough.
     - On a rerun, mark rows whose brand site changed since the last run with **(new)**.
   - **Offers our pages don't show**: products with no promo box whose brand is running an offer. Skip the ones the Notes page says are intentional, e.g. test pages.
   - **Couldn't check**, with the reason
   - **Matches**: a one-line count only. Don't list them.

   Don't flag upcoming sale end dates or countdowns. Only flag a promo once its sale has actually ended.
6. Suggest copy in the house style: `**Header:** offer text`. Match the brand's own wording where possible. Drop "up to" when it's the exact amount. Never say "Final Sale" if the brand offers a trial or returns. Don't use the product's actual price (e.g. "Get it for just $9.99"). Use percent off, or a dollar discount when that's how the brand frames the promo ("$500 off" is fine). If there's no way to word the offer without the price, flag it instead of guessing.
7. Offer to log confirmed changes to the sprint ticket once the pages are updated (Part A).

# Part E: Audit links

1. Fetch the Notes page.
2. Get the live pages for each chosen property from its sheet tab (see Reference: paid pages). Then read the roundup pages for the chosen properties. Collect **every** unique affiliate link, not one per product, since tracking variants can break separately.
3. **Static checks** (from the HTML):
   - Every page loads (200).
   - A product block's links all point to the same product, and the link slug matches the block's brand.
   - Intro-list / callout links match the product named in their text.
   - The product name matches the block's logo and images (e.g. a Shed logo labeled "Hers").
4. **Landing checks**: navigate to each unique link (after the host swap), batching ~10 navigations per `browser_batch`. Check it lands on the right brand and product (use the page title and URL), not a homepage, 404 or the wrong partner page. Take a screenshot of anything suspicious to confirm the product section renders.
5. Skip known-expected cases from the Notes page (e.g. Lifeline's NCOA page showing the AARP discount, the Medical Alert FREEEQUIP survey form, Ro blocked from Claude's browser).
6. Report: **Needs fixing** (table: Issue | Where | Confidence), **Worth a look**, **Couldn't verify**, then a one-line all-clear for everything else.
7. Add new open issues to the Notes page if the user wants them tracked.

# Part A: Log page changes to the sprint ticket

There's one Notion ticket per two-week sprint titled "Paid Page Updates <start>-<end>" (e.g. "Paid Page Updates 10/13-10/26") in the Product Tasks database.

## Inputs

- **Type it in**: the user describes the change. Ask only for what's missing (brand, new copy, page).
- **Screenshots**: screenshot 1 = old version, screenshot 2 = new version, unless the user says otherwise.
- **Date**: the date given, otherwise today. Format M/D with no leading zeros.

## Step 1: Find what changed (screenshots)

Compare block by block: header label, score, logo, product name, bullets, promo box header and text, CTA, intro list, ranking order. Ignore rendering differences (fonts, spacing, link styling, image size, cropping). If nothing changed, say so and stop. If something is ambiguous, ask.

## Step 2: Find the current sprint ticket

1. Search Notion for `Paid Page Updates` in data source `collection://4286402a-16cf-4fe0-ad9e-b598e0edeeb3`.
2. Pick the ticket whose title date range contains the target date. Older single-date tickets cover 14 days from that date.
3. If none or more than one covers the date, ask. Don't create a ticket unless asked.
4. Fetch it.

## Step 3: Write the bullets

The ticket is organized by **property callouts** (NCOA, AARP, Fortune), each holding **category toggle headings** like `Hearing Aids (updated 10/20)`. In Notion's markup a toggle heading looks like:

```
<toggle heading="h3">
Hearing Aids (updated 10/20)

- Audien promo update 10/20
  - <b>NCOA Exclusive Offer:</b> Save up to \$250 off (previously Save \$150 off)
</toggle>
```

One bullet per brand, with the new copy as a nested bullet (2-space indent). Copy exactly what the page says now, with the promo header in bold, and add `(previously ...)` when the old copy is known. Labels:
- `<Brand> promo update M/D`, `<Brand> promo added M/D`
- `<Brand> product name update M/D` (nested: `Shed (previously Hers) on best-glp-1s`)
- `<Brand> product bullets update M/D`, `<Brand> score update M/D` (`4.1 → 4.3`), `<Category> ranking order update M/D`, `<Brand> block added/removed M/D`

Each brand gets its own bullet, even if several changed the same day.

## Step 4: Add them to the ticket

- **Check for duplicates** (same brand + date). If one is there, don't re-add it; point out any mismatch.
- Put the bullet in the right property callout and category toggle, after that toggle's last bullet. Use `update_content` with the last bullet (and its nested lines) as `old_str`.
- Update that toggle heading's `(updated M/D)` date.
- If the category toggle doesn't exist yet (e.g. GLP-1s), add a new `<toggle heading="h3">` after the last toggle in that callout.
- Escape `$` as `\$`. Don't touch anything else, especially the inline database at the bottom.

## Step 5: Report back

One or two sentences: what you logged, on which ticket (with a link), and any duplicate or mismatch you found.

# Part B: Add scheduled promos to the promo calendar

Users paste promo schedules from brands, like:

```
MobileHelp

October 1 - October 14 October Sale

* Save $200+ in annual savings with code: FREEFALL

October 15 - November 2 Halloween Sale

* Save $200+ in annual savings with code: FREEFALL
```

Each date range becomes one entry in **🏷️ Paid Promos Starting & Ending**, data source `collection://797eccbd-ea46-4b12-ab79-2feccde442e4` (database https://app.notion.com/p/146930dda5e080a7930ce7ea23fb2081). Properties: `Name` (title), `Date` (date range), `Tags` (leave empty).

## Step 1: Parse the schedule

For each date range, pull out:
- **Brand**: the name at the top, written as given ("MobileHelp", not "MH").
- **Start and end dates.** If no year is given, use the current year. If that would put the whole range well in the past while the paste reads like an upcoming schedule (e.g. January promos pasted in December), use next year. If a range is missing an end date or is otherwise unclear, ask.
- **Sale name**: the text after the date range ("October Sale").
- **Offer lines**: the bullet(s) under it, copied exactly.

## Step 2: Check for duplicates

Search the calendar data source for the brand name. If an entry already exists for the same brand and the same date range, skip it and say so. Older entries may use different titles (e.g. "MH Promo 7/20-7/31"), so compare brand and dates rather than exact titles.

## Step 3: Create one entry per date range

- **Name**: `<Brand> (<M/D>-<M/D>)`, no leading zeros, e.g. `MobileHelp (10/1-10/14)`
- **Date**: `date:Date:start` = start (YYYY-MM-DD), `date:Date:end` = end, `date:Date:is_datetime` = 0
- **Page content**: the sale name in bold on the first line, then each offer line on its own line below, as plain text (no bullets), with `$` escaped as `\$`:

```
**October Sale**
Save \$200+ in annual savings with code: FREEFALL
```

If there's no sale name, skip the bold line and write only the offer line(s).

Create all of a brand's entries in a single create-pages call with the data source as parent.

## Step 4: Report back

One or two short sentences listing the entries created (titles and links), plus any you skipped as duplicates.
