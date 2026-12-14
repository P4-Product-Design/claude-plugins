# Evidence

Every finding names the evidence behind it. This file says where evidence comes from, how much each kind counts, and how it's labeled in the output.

## Sources

| Kind | Where | Who gathers it |
|---|---|---|
| UX laws | `ux-laws.md` | The main audit, from the design itself |
| Published research | `research/<block>.md` (prebuilt), plus runtime entries in the cache | `audit-block-research` |
| P4 tests | Notion (below) | `audit-test-history` |

Behavior data (GA4, Redshift) is out of scope for now, because not every teammate has access to it.

## Strength, highest first

1. **A significant test on the same brand**
2. **A non-significant test on the same brand,** including inconclusive results and qual studies (label qual as "qual")
3. **A significant test on a sister brand**
4. **Published research:** studies and benchmarks (`research/_format.md` → Type)
5. **General guidance:** platform docs, expert heuristics, and UX laws

**Sister brands** are every other P4 property. Rank brands in the same Notion "Vertical" first (Sleep: SO, Mattress Clarity, Mattress Nerd, Sleep Advisor, Mattress Advisor). Sister-brand results are weaker evidence, never rules: they can support a finding but never set its severity floor.

**When sources disagree,** P4's own current tests outweigh published research.

## Age

Age runs from the end of the test (Testing Period end, or else its start, or else the ticket's creation date) to today.

| Age | Label | Use |
|---|---|---|
| Under 12 months | none | Full weight |
| 12–24 months | **check** | Full weight, but the label tells the reader it's aging |
| Over 24 months | **Dated** | Shown, but never used alone to decide a finding |

**Redesigns.** A test is also **Dated** if a redesign or retheme of that page or block came after it and changed what the test was about:

- A **visual retheme** dates styling tests (color, size, shape, look). It doesn't date presence or placement tests (add, remove, move), because those don't depend on the styling.
- A **page or template redesign** dates layout and placement tests on that template.
- A **rollout of the test's own winner** never dates it. The redesign was built on that result.
- **When unsure,** add the **check** label and name the redesign.

### Redesign log

From Product Tickets, Dec 14, 2026. The test-history agent refreshes it on each pull (query A below) and adds new entries to the cache's `redesigns.md`.

| Brand | Date | What changed | Ticket |
|---|---|---|---|
| SO | Apr 2023 | BIC roundup template rolled out on the sleep sites (organic) | BIC RU Template Rollout (Audit) |
| SO | Feb 2025 | Top-of-page redesign of paid roundups, tested from Feb 24 and rolled out | Top of Page Redesign - SO Paid RUs |
| SO | Mar 2025 | Sitewide re-theme, including the P4 Block Library (QA tickets dated Mar 3) | [QA] SO Re-Theme: Theme Files |
| SO | Apr 2025 | Paid template rollout (ticket dated Apr 7) | SO Paid Template Rollout |
| SO | May 19, 2025 | FPB redesign rolled out: tabbed states and color | SO FPB Redesign (Tabbed States & Color) |
| NCOA | Feb 2025 | Top-of-page redesign of paid roundups, rolled out | Top of Page Redesign - NCOA Paid RUs |
| GGR | Aug 2025 | Re-theme (product template QA, Aug 4) | GGR Re-theme: Product Template QA |
| BB | Oct 29, 2025 | Paid template rollout | [P] BB Paid Template Rollout |
| Fortune | Aug 2026 | Organic top-of-page redesign built | [O] [Build] Fortune Top-of-page Redesign |

## Fit

Evidence only counts where it fits the page being audited.

- **Channel:** a paid result never applies to an organic page, and an organic result never applies to a paid page. Show them only as context, labeled with their channel.
- **PMax vs other paid:** PMax and other paid traffic often react in opposite ways, so a non-PMax paid result on a PMax page (or the reverse) gets the label "non-PMax" (or "PMax"). Show it in the test table, and in the conflicts table if the design goes against it, but it never sets a severity floor and a finding it alone supports goes to Worth testing. When one ticket reports both (a win on search, a loss on PMax), show both halves.
- **Published research and platform docs:** the PMax split is for P4 tests. Google Ads landing-page guidance written for Search applies to PMax pages too, since PMax serves on Search.
- **Paid social vs paid search:** keep them apart the same way.
- **Device:** if a test ran on one device, or its result split by device, say so ("mobile only", "desktop won, mobile lost"), and apply it to that breakpoint.
- **Page type:** a test on another template (a review page, say) counts for a block on this template, labeled with where it ran.

### Reading a ticket's channel

Use the first of these that's present:

1. The Idea prefix: `[P]` or `(P)` means paid, `[O]` or `(O)` means organic. The prefix wins over the Channel field when they disagree.
2. For a paid ticket, check for PMax next: Testing Location `PMAX`, or "PMax" / "PMX" in the Idea, means PMax, even when the Channel field says Paid Search. "Non-PMax" in the Idea means paid, not PMax. `Non-Brand (Paid)`, `Brand (Paid)`, "NB" or "Bing" means paid search.
3. "Paid" in the Idea (e.g. "… Paid RUs") means paid.
4. Channel: `Organic` and `Partner Sites Organic` mean organic; `Paid Search` and `Paid Optimization` mean paid search; `Paid Social` means paid social; `Email` and `SMS` mean email; `Media Partnerships` and `YouTube` are their own channels and never fit a page from another channel.

If nothing says, the channel is unknown. A test with an unknown channel is shown but never decides a finding.

### Reading a ticket's other fields

- **Several brands on one ticket** (Property `["Sleepopolis", "Mattress Clarity"]`): it counts as a same-brand test for each brand listed.
- **Inconclusive marked significant:** report it as "Inconclusive (sig box checked)". It never sets a severity floor.
- **Lifts that disagree with the Takeaway:** show both ("lifts CVR −3.7%; takeaway says −24.3%") and note it. Use the result field (Win, Loss) as the result. If the two disagree on direction, the test can't set a severity floor.
- **Empty result with a Takeaway:** read the result from the Takeaway only if it says plainly that a version won or lost; otherwise treat it as qual.

## Labels for the Evidence column

Give the single strongest piece of evidence, in this form:

| Evidence | Label |
|---|---|
| Same-brand test | `SO test, Apr 2026, sig, paid` · `SO test, Oct 2025, ns, PMax` · `SO qual, Sept 2023` |
| Aging test | `SO test, Feb 2025, sig, paid · check` |
| Other side of PMax | `SO test, May 2026, sig, paid · non-PMax` · `SO test, Oct 2026, sig, PMax` on a paid search page |
| Inconclusive with the sig box checked | `SO test, Oct 2026, inconclusive (sig box checked), paid` |
| Dated test | `Dated: SO 2023` |
| Sister-brand test | `GGR test, 2025` · `Fortune test, Nov 2026, sig, PMax` |
| Published research | `NN/g 2023` · `Baymard 2024` · `Mogilner 2008` |
| Guidance or law | `Google docs` · `WCAG 2.2` · `Fitts's law` · `FTC guidance` |
| A P4 playbook item | `P4 playbook: Paid roundup` |
| An undated source | `W3C, read Dec 2026` |
| A measurement on the live build | `Measured` |
| A test with an unknown channel | `SO test, 2024, ns, channel unknown` |

## How evidence changes the output

- **Conflicts with past tests:** the design goes against a test result when it does what lost, drops or changes what won, or moves something a placement test settled. Every conflict with a test that fits this page's channel goes in the conflicts table, whatever its strength, with its date, significance and channel. A test that doesn't fit the channel is never a conflict: a paid page that differs from an organic winner isn't going against anything. Leave out a sister-brand conflict that a current same-brand test on this channel contradicts.
- **Severity floor:** going against a significant, same-brand, same-channel test that isn't Dated makes the finding at least **High** (`scoring.md`).
- **Worth testing:** a finding whose only support is published research, general guidance, qual, a sister brand or a Dated test goes in the **Worth testing** list instead of the issue tables. Findings backed by a current same-brand test, by a measurement, or by a UX law applied to what the design visibly does stay in the issue tables. So do accessibility failures (WCAG) and disclosure or legal requirements (FTC, platform policy): those aren't up for testing.
- **Recommendations from research:** drop a recommendation that a current same-brand, same-channel test contradicts. If only a Dated, sister-brand or other-side-of-PMax test contradicts it, move it to Worth testing.
- **Partial matches:** if the design does something close to what a test covered but not the same (the same block in a different spot, a text version of a tested video), the test-history agent marks it "Unclear". An Unclear test goes in the conflicts table with what differs, never sets a severity floor, and its finding goes to Worth testing.

## Notion: where past tests live

Use the Notion connector (`notion-fetch`, `notion-query-data-sources`, `notion-search`).

| Database | Data source | Use |
|---|---|---|
| Product Tickets (titled "Product Tasks") | `collection://4286402a-16cf-4fe0-ad9e-b598e0edeeb3` | One row per test: name, brand, channel, dates, result, significance, takeaway, linked blocks |
| Results & Takeaways | `collection://9b884786-1bfa-4523-9722-f5e081f70cab` · [page](https://app.notion.com/p/Results-Takeaways-45fb6e3ecbd3415c9015ccd969c9cca2) | Lift figures per test |
| P4 Products | `collection://f2cf149e-9ffe-4294-a594-4d81f0a80da3` | The block catalog that tickets link to (IDs in `block-taxonomy.md`) |

**Product Tickets columns for SQL:** `url`, `"Idea"` (the test name), `"Property"` (brand, a JSON array), `"Channel"`, `"Testing Location"`, `"Device Type(s)"`, `"Vertical"`, `"W, L, Inconclusive"` (Win, Loss, Inconclusive or N/A), `"Significance?"` (`__YES__` or `__NO__`), `"Qual or quant?"`, `"Takeaway"`, `"Next Steps"`, `"Status"`, `"P4 Products"` (a JSON array of P4 Products page URLs), `"date:Testing Period:start"`, `"date:Testing Period:end"`, `"date:Rolled Out Date:start"`, `"Date Created"`.

**Results & Takeaways columns for SQL:** `url`, `"Name"`, `"Description"`, `"CVR Lift"`, `"RPV Lift"`, `"TR Lift"`, `"AOV Lift"` and `"Product Ticket"` (a JSON array of ticket URLs). Property, Channel, Test dates, the result and Takeaway are rollups that SQL can't read: get them from the linked ticket.

**Brand → Property name:** SO → `Sleepopolis` · MC → `Mattress Clarity` · MN → `Mattress Nerd` · SA → `SleepAdvisor` · GGR → `GGR` · BB → `BarBend` · AIP → `Aging In Place` · NCOA → `NCOA` · AARP → `AARP` · FOR → `Fortune` · SWOL → `Swolverine` · P4 → `Pillar4`. Microsite partners (e.g. Medical Guardian) may sit under `Microsites`; check the Idea for the brand name. For any other brand, ask.

On Dec 14, 2026, Sleepopolis had about 245 completed tickets with a result or takeaway, 40 of them significant; about 200 link to a P4 Product.

### Queries

SQL and rows mode both spend one query allowance that the whole Notion workspace shares, and it runs out after a handful of queries. View mode (a saved view, `mode: "view"`) doesn't count against it. So:

- **Pull with view mode first** (query A), and filter the rows yourself with `jq`.
- **Use SQL only where a view can't do the job** (queries B and C), one query each.
- **Write every page of results to the cache as you go.** Full pages come back as files saved in the session's tool-results folder (the path is in the tool result); parse them with `jq`, and don't read them whole. A short last page comes back inline: write just its rows with a result or takeaway to the cache yourself, values unchanged.

A. **All completed tickets, every brand,** from the Product Tickets "Completed" view (about 1,700 rows in 17 pages on Dec 14, 2026; about 2 minutes): `view://2cb930dd-a5e0-800b-b481-000cc09c9ed4` (Status Complete, Complete - Rolled out, Complete - Retest or Complete - Not Rolled Out; newest first). Use `page_size: 100`, and pass `filter_properties`: `["Idea", "Property", "Channel", "Testing Location", "Device Type(s)", "Vertical", "W, L, Inconclusive", "Significance?", "Qual or quant?", "Takeaway", "Status", "P4 Products", "Testing Period", "Rolled Out Date", "Date Created", "Ticket Type"]`. Follow `next_cursor` until `has_more` is false; for an incremental pull, stop at the first row created before the cutoff. Keep rows with a result or a takeaway and save them to `<cache>/tests/_all-tickets.json`. That one file covers this brand (rows whose Property includes it), sister brands (every other row) and redesigns (Idea contains retheme, re-theme, template rollout or redesign, or `P4 Products` contains the Retheme product `1c9930dda5e08035a87ccb53ff9e1f37`). Split the brand's rows into `<cache>/tests/<brand>/_tickets.json`.
B. **Lifts, only for the tickets that apply to this page,** after matching. One SQL query on Results & Takeaways with an `OR` per ticket (up to 50 per query):
   ```sql
   SELECT url, "Name", "CVR Lift", "RPV Lift", "TR Lift", "AOV Lift", "Product Ticket"
   FROM "collection://9b884786-1bfa-4523-9722-f5e081f70cab"
   WHERE "Product Ticket" LIKE ? OR "Product Ticket" LIKE ? …
   ```
   with params like `["%<ticket page id>%", …]`. Most Takeaways already give the lifts, so skip tickets whose Takeaway has them. Save to `<cache>/tests/_lifts.json` and merge by `url`.
C. **Brand tickets, by SQL,** only if view mode fails: the query below, paged with `LIMIT 100 OFFSET n` until a page comes back short, with params `["%Sleepopolis%", 0]`.
   ```sql
   SELECT url, "Idea", "Property", "Channel", "Testing Location", "Device Type(s)", "Vertical",
          "W, L, Inconclusive" AS result, "Significance?" AS sig, "Qual or quant?" AS kind,
          "Takeaway", "Status", "P4 Products" AS products,
          "date:Testing Period:start" AS ts, "date:Testing Period:end" AS te,
          "date:Rolled Out Date:start" AS rolled, "Date Created" AS created
   FROM "collection://4286402a-16cf-4fe0-ad9e-b598e0edeeb3"
   WHERE "Property" LIKE ?
     AND (("W, L, Inconclusive" IS NOT NULL AND "W, L, Inconclusive" <> '')
          OR ("Takeaway" IS NOT NULL AND "Takeaway" <> ''))
   ORDER BY url LIMIT 100 OFFSET ?
   ```

**If the allowance runs out** (`usage_limit_reached`), don't retry. Finish with what view mode gave you, take lifts from the Takeaways, and say in the evidence line which part is missing.

## Cache

Pulls and runtime research live in the plugin's data folder, which survives plugin updates: `${CLAUDE_PLUGIN_DATA}`. If that isn't filled in (it shows literally), use `~/.claude/design-audit/`.

```
<cache>/
├── tests/
│   ├── _all-tickets.json         # query A, every brand, with a "pulled" date
│   ├── <brand>/
│   │   ├── _tickets.json         # this brand's rows from query A
│   │   ├── _template-<template>.md # this brand's tests on the template
│   │   └── <block>.md            # this brand's tests for one block, with a "pulled" date
│   ├── _sister/<block>.md        # sister-brand tests per block
│   └── _lifts.json               # query B, merged by url
├── research/<block>.md           # runtime research entries (research/_format.md)
└── redesigns.md                  # redesign log additions
```

- **Brand and block names** are slugs: `sleepopolis`, `product-block-lite`.
- **Reuse** a file pulled under 30 days ago.
- **Older than 30 days:** fetch only tickets created in the 120 days before the last pull or later (tests finish and get results after they're created), then merge them into the file by `url`.
- **Runtime research** never expires on its own, but redo an entry older than 12 months.
- **Sharing new research:** the README explains how to send runtime research entries back into the plugin's `research/` folder.

## Notion access from agents

Both agents inherit the session's tools, including the Notion connector. If an agent reports that it can't reach Notion (the connector can drop out mid-session), the main thread runs the same steps from the agent's file and says so in the evidence line.
