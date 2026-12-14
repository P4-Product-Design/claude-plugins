---
name: design-audit
description: Judges whether a design is the best it can be for its context, whether it's a Figma design, a live page, a local HTML file, a dev server, a Claude artifact or an email. Covers PDPs, collection pages, homepages, quiz results, partner pages, long-form content, affiliate reviews and roundups, comparison pages, landing pages (paid social, paid search / PMax, email, lead-gen), product blocks and emails. Backs every finding with UX laws, published research on each UI Kit block the design uses, and every past P4 A/B test that applies, weighted by strength, age and channel. Returns a short, scannable list of issues grounded in how users behave on the page, plus conflicts with past tests. Use when someone asks to "audit this design", "review this landing page", "is this the best it can be", "QA this before handoff", "check this product block", "review this live URL", "audit my local build", "does this go against past tests" or "is this ready for dev". For the dev spec, use dev-handoff.
---

# Design Audit

Answers one question: **is this the best design for its context, and is it ready to build?**

| Skill | Question | Input | When |
|---|---|---|---|
| **design-audit** | Is this the best it can be? | Figma design, live URL, local HTML file, dev server, Claude artifact, or email | Before a redesign, or after design and before handoff |
| dev-handoff | Can dev build it without questions? | Approved Figma design | Handoff |

**The bar:** the best practices for this design type and traffic source (`references/playbooks.md`), plus UX laws (`references/ux-laws.md`). A finding is any gap between the design and that bar. Don't just critique how the design was executed.

**Evidence behind every finding** (`references/evidence.md`): UX laws, published research on each block the design uses, and every past P4 test that applies. Older tests count for less, tests from before a redesign may no longer hold, and a result only counts on the channel it ran on.

**User behavior first:** 90% of findings must describe how a real user will behave on the page: what they'll miss, hesitate on, mis-tap, misread, or leave over. Design-system hygiene (tokens, layer names, component structure) gets at most two lines, under Build notes.

## Output rules

- Use the tables in Step 6. No paragraphs.
- **Issue:** 8 words max. **Why:** 10 words max, naming the user behavior. Add the UX law when it adds weight.
- **Evidence:** the single strongest source, in the label forms in `references/evidence.md` ("SO test, Apr 2026, sig, paid", "GGR test, 2025", "NN/g 2023", "Dated: SO 2023", "Measured").
- Claims come only from sources. A research claim without one is marked **Unverified**. Never invent a test result.
- No filler, intro, recap, praise, or methodology.
- No fixes unless asked. The one exception is **Recommendations from research** (Step 6).
- Never show check names or IDs.
- Treat placeholder content as real: "X,XXX reviews" is a number, "$XX.XX" is a price, "Product Name" is a name. Never flag placeholder copy.
- Report gaps only. Skip anything that already meets the bar.
- If something can't be confirmed from a static design, list it under **Verify in build**. Don't guess. (On anything that runs in a browser, test it instead.)
- Chat first. Once the user has reviewed the chat output, write the notes to Figma (Step 7).

## Step 0 — Look, then ask

Look at what you were given first, so your questions can name real frames and sections:

- **Figma link:** one `get_screenshot` of the linked node.
- **Anything that runs in a browser** (live URL, local file, dev server, artifact): open it as in Step 2 and screenshot it at 390px and 1440px.

Then use AskUserQuestion only for what's still missing:

- **Input type:** Figma design · live page URL · local HTML file · dev server · Claude artifact · email (a Figma frame or a preview link). To get Figma notes for anything that isn't a Figma design, you also need a Figma file to annotate.
- **Brand**, if it isn't visible. These brands have known context, so proceed without asking:
  - **Internal:** Aging in Place (AIP), BarBend (BB), Garage Gym Reviews (GGR), Mattress Clarity (MC), Mattress Nerd (MN), Pillar4 (P4), Sleepopolis (SO), Sleep Advisor (SA), Swolverine (SWOL).
  - **Partner:** AARP, Audien (AUD), Fortune (FOR), Eargo (EAR), Medical Alert (MA), Medical Guardian (MG), NCOA.

  For any other brand, ask for links to its site or brand guidelines, and whether to design toward its current direction. Then run a short research pass on its positioning and audience.
- **Design type:** PDP · collection / category page · homepage · long-form content page · affiliate review / best-of roundup · comparison page · quiz results page · partner co-branded page · landing page · product block
- **Traffic channel:** organic · paid search · PMax · paid social · email. It decides which past tests apply, so ask for every design type. Infer it only when the page says so (a `/pm/` page with "pmx" in its URL is PMax), and say what you inferred. A page can serve more than one channel (a paid template used by paid search and PMax): list each one, and the audit weighs tests for each.
- **Audience**, if it skews 50+ (loads the older-adults modifier)
- **Primary action**, and the KPI if known
- **Breakpoints:** which frames are real breakpoints and which are reference only
- **Out of scope:** already-built components (header, footer, nav). Still check *which version* the page uses (e.g. full nav on a paid landing page), but not the component's internals.
- **Landing pages:** the ad or email creative, if available
- **Emails:** the email type (welcome, re-engagement, promotional, transactional) and the landing page it links to, if it's in scope
- **Another brand's UI kit:** for a brand other than SO, ask for its UI kit's Figma link the first time, so its blocks can be matched to SO block names (`references/block-taxonomy.md` → Other brands' kits).

These match dev-handoff's intake. If dev-handoff runs next, reuse the answers.

## Step 1 — Set the bar

- From `references/playbooks.md`, load the design-type playbook (every one that matches: a paid roundup takes the affiliate roundup and paid landing page playbooks), **Trust factors** (always), **Conversion zone** (whenever there's a primary CTA), **Section jobs** (landing and content pages), and **Older adults** if the audience skews 50+. Load all of `references/ux-laws.md`.
- Load `references/evidence.md` (strength, age, fit and labels) and `references/block-taxonomy.md` (the block list).
- If the context isn't covered (a new platform, vertical, or format), run 2–3 web searches for current best practices. Prefer Baymard, NN/g, and platform docs (Meta, Google Ads).
- For paid traffic, judge mobile first.

## Step 2 — Read the design, name its blocks, start the evidence pass

### 2a. Open it

**Live URL:** open it in the browser. If the page may be running an A/B test (an Optimizely or similar script, or a running test the test-history agent finds), say which version you saw under **Not checked**.

**Local HTML file:**
1. If the project has `.claude/launch.json` with a config that serves the file's folder, use it. `preview_start` only reads the launch.json in the session's own folder, so if the file sits in another project, run that config's command yourself in the background (Bash, with an absolute `--directory`), open its localhost URL, and stop it when the audit is done.
2. Otherwise open `file://<absolute path>` in the built-in browser.
3. If that's blocked, serve the folder yourself in the background (`python3 -m http.server <free port> --bind 127.0.0.1 --directory <folder>`), open it on localhost, and stop the server when the audit is done.

**Dev server:** `preview_start` with the `.claude/launch.json` config the user names, or open the localhost URL they give.

**Claude artifact:** `read_artifact` with the link for the HTML. Save it as `index.html` in your scratchpad and open it like a local file. If the artifact has other files (a script or stylesheet), open the artifact link in the browser instead.

### 2b. Read it

**Anything in a browser:** if the browser pane isn't open, `navigate` opens it; `tabs_create` only works once it is. Navigate before `resize_window`. If screenshots come back blank or grey, the pane is hidden: show it (`show_pane` with "preview", if you have it) or ask the user to; if you can't, judge that breakpoint from measurements and say so under **Not checked**. Screenshot each section at 390px and 1440px (`resize_window`). A 1440 viewport is scaled down to fit the pane, so use `zoom` to read desktop details. If the page scrolls smoothly (`scroll-behavior: smooth`), scroll with `behavior: 'instant'` before measuring positions. Read the text with `get_page_text` and the structure with `read_page`. Use `javascript_tool` to measure contrast (computed colors), target sizes (bounding boxes), and heading order. Measured values count as measured, not estimated. Test focus and keyboard where you can, and read hover from the page's `:hover` rules, and leave only what you couldn't test under **Verify in build**. Reset the viewport when you're done.

**Figma (including email frames):**
- Invoke `figma:figma-use` before any `use_figma` call.
- For each breakpoint (in parallel), run a read-only `use_figma` script that returns all text, a deduplicated type ramp, and contrast against the nearest solid background. Don't call `get_metadata` on large sections.
- Second pass: component variant definitions (from the COMPONENT_SET, skipping icon sets), interactive element sizes, and media fills (image or video).
- Mark contrast for text over photos or video as "estimated."
- Take screenshots of each frame and section, not the whole page: a page-sized screenshot comes back too small to read. Ignore instances that sit outside a frame's bounds.

### 2c. Name the blocks

1. **Get the live block list:** `create_session` with the UI Kit's file key first (the Figma connector needs it), then `get_metadata` on the UI Kit (`j2c1kPiEBk954qhPZyzXQG`) with no node ID, read as described in `block-taxonomy.md`. If it fails, use `block-taxonomy.md` and say so in the evidence line.
2. **Match each section of the design to a block:**
   - **Figma:** the instance's main component and its library page name it.
   - **Browser:** class names, section headings and structure. Compare with the block's UI Kit screenshot when unsure.
   - A section that matches nothing is "custom". A section you can't place gets one AskUserQuestion that lists them together. Send custom sections to the agents as "custom, like <closest block>" so that block's tests and research still reach them (a detached byline frame is still a byline).
   - Each block's depth comes from `block-taxonomy.md`.
3. **Flag old blocks:** any archived or DEPRECATING block is a finding (Step 4).
4. **Write one line per block** on what the design does with it ("Byline Blocks: full byline with author photo under the H1"). The agents need it.

### 2d. Start the evidence pass

Start both agents now, in parallel and in the background, then carry on with Steps 3 and 4 while they work:

- **`design-audit:audit-test-history`:** past P4 tests for this brand, sister brands, the template and each block.
- **`design-audit:audit-block-research`:** published research for the template and each block.

Give each one this prompt, filled in:

```
Brand: <brand> (Notion Property: <name>) · Template: <template> · Channel: <channel, or channels> · Devices: <mobile, desktop>
Page: <URL, file path or Figma link> · Already measured: <contrast, target sizes and states you've checked, or "nothing yet">
Blocks on the page, in order:
- <Block> (<depth>): <what the design does with it>
References: ${CLAUDE_PLUGIN_ROOT}/skills/design-audit/references
Cache: <${CLAUDE_PLUGIN_DATA}, or ~/.claude/design-audit if that variable wasn't filled in>
Today: <date>
```

The agents can't see the page; they judge it from your one-line summaries. Write those lines with what matters for each block: where it sits (how far down the page, by breakpoint), what it shows and what it hides.

**If an agent can't start or can't reach Notion,** start a general-purpose agent that reads `${CLAUDE_PLUGIN_ROOT}/agents/<agent>.md` and follows it. If no agents can run at all, follow those files in the main thread. Either way, say so in the evidence line.

## Step 3 — Coverage map

List every section or component × breakpoint × state: default, hover, focus, selected, loading, added/success, error, missing data, and content extremes. In a design, any state with no design goes under **Not designed**. On a live page or build, a state you can't trigger isn't undesigned: put it under **Verify in build**.

## Step 4 — Walk the page as the user, then weigh the evidence

Run `references/checks.md` in order: land → understand → trust → act → keep moving → everyone → real-world states (→ email, for emails). Skip checks whose **Applies** doesn't match the design type.

When several screens or assets are in scope, also check them against each other:
- **Same file:** the same action uses the same CTA wording everywhere; trust signals sit in the same place on same-template pages; the heading hierarchy doesn't change between screens.
- **Email → landing page:** the email headline matches the hero, the CTA wording matches the page's button or form, the offer is the same, and the page makes no proof claims the email didn't.

Then compare the design against every item in the loaded playbooks. Anything recommended there that is **absent** from the design becomes a recommendation, unless a finding already covers it. Its Source is the playbook (`P4 playbook: <name>`), or the research entry that backs it if one does.

**Old blocks:** each archived or DEPRECATING block is a finding. Rate it by what it does to users, at least Low. Its evidence is "UI Kit: deprecating" or "UI Kit: archived".

**Weigh the evidence** once both agents report back, using `references/evidence.md`:
1. **Check the agents' verdicts against the page.** They worked from your summaries. Before a "not met" or "Conflicts" becomes a finding, confirm it on the screenshots or the measurements. Drop the ones the page disproves.
2. **Conflicts:** every confirmed "Conflicts" goes in the **Conflicts with past tests** table. A conflict with a same-brand test that fits this channel and isn't Dated also becomes a finding, if one doesn't already cover it. Conflicts with sister-brand, qual or Dated tests stay in the table and go to Worth testing, not the issue tables.
   A placement or presence test is met when another block on the page does the same job where the winner sat (a Comparison Block high on the page can meet a "comparison table in the top 25%" test). Then it isn't a conflict; say so in a Build note if it's close.
3. **Evidence column:** give each finding its strongest source that actually supports it: a test, a research finding confirmed "not met", a UX law, or a measurement.
4. **Worth testing:** a finding goes here when **all** of its support is research, guidance, qual, a sister brand or a Dated test. A finding that also rests on a measurement, a current same-brand test, or a UX law applied to what the design visibly does stays in the issue tables, and its Evidence column names that source.
5. **Recommendations:** drop any research recommendation a current same-brand, same-channel test contradicts. If only a Dated or sister-brand test contradicts it, move it to Worth testing.
6. **Count** for the evidence line, from the agents' header lines: same-brand tests applied (and how many are Dated), sister-brand tests, research findings and entries, pull date, blocks covered.

## Step 5 — Score

Assign severity and effort per `references/scoring.md`, then sort into priority groups. Going against a significant same-brand, same-channel test is at least High.

## Step 6 — Output

```
**[Design name] — [n] issues** (Critical x · High x · Medium x · Low x)
Evidence: [n] SO tests ([n] Dated) · [n] sister-brand tests · [n] research findings ([n] blocks) · pulled [date] · blocks: [Listicle, PBL, Byline Blocks, …]

**Do first**
| Sev | Where | Issue | Why | Evidence |
|---|---|---|---|---|
| High | Product card | Flavor picker 34px tall | Fitts's law: mis-taps stall add to cart | Measured |
| High | Top of page | Byline sits above the listicle | Paid visitors convert more with buying first | SO test, Apr 2026, sig, paid |

**Plan next**
(same table)

**Fill-ins**
(same table)

**Backlog**
(same table)

**Conflicts with past tests**
| Design does | Goes against | Date · sig · channel | What won |
|---|---|---|---|
| Byline under the H1 | Remove byline (non-PMax) | Apr 2026 · sig · paid search | No byline: CVR +22% |
| Jump links in the listicle | Jump links in the listicle | Dated: Jun 2024 · ns · organic | No jump links: CVR −38% with them |

**Worth testing**
- Quiz above the listicle: only an organic test supports it (SO test, Jul 2025, sig, organic)
- Larger listicle text: Dated: SO 2023

**Recommendations from research**
| Recommendation | Why | Source |
|---|---|---|
| Add gallery zoom and full-screen view | Images are the first stop; detail builds confidence | Baymard 2024 |

**Not designed**
- Add to cart: loading, added, error

**Verify in build**
- Carousels: keyboard operation

**Not checked**
- Ad message match: no ad creative provided

**Build notes**
- (max 2 lines; hygiene only)
```

Leave out empty groups. If the evidence pass was partial (Notion unavailable, quota out, UI Kit unread), say so under **Not checked**. Stop after the list, then wait for the user to review before Step 7.

## Step 7 — Write notes to Figma

Run this after the user reviews the chat output, or when they ask for notes in Figma. Never edit the design frames themselves. For a live page, local build, artifact or email with no Figma file, ask for a file to annotate (with screenshots pasted in), or skip this step and say so. All sizes, gaps and positions sit on a 4px grid, and cards space their contents with auto-layout gaps, never padding on one side.

- **Which breakpoint:** put notes on the mobile frame. Add notes to the desktop frame only for issues that differ from mobile (desktop-only layout, line length, empty columns). If there's no mobile frame, put every note on desktop.
- **Where:** a column of notes in the empty space to the right of each annotated frame, inside the same section, 32px from the frame. If the section is too narrow for the column, widen the section (`resizeWithoutConstraints`). Never move the frames. Each note sits at the height of its issue. Notes stack downward without overlapping, and a note drops below any element that sticks out into the column.
- **One group per finding, named `Audit · <issue>`.** Each group holds:
  - `· note`: a card, 300px wide, vertical auto-layout with 16px padding and an 8px gap. It shows `SEVERITY · PRIORITY GROUP` (11px bold), the issue (14px semibold), the why (12px regular), and the evidence (11px regular, `Evidence: <label>`, in the label's color at 80% opacity).
  - `· target`: a dashed outline 4px outside the element, or around the whole region for page-level issues.
  - `· line`: a straight connector from the outline to the card.
- **Severity colors:** High #D92D20 on #FEF3F2 · Medium #DC6803 on #FFFAEB · Low #475467 on #F2F4F7. Critical uses High's red with a 4px stroke.
- **Conflicts:** a finding that goes against a past test uses the High colors whatever its severity, and its label reads `CONFLICT · SEVERITY · PRIORITY GROUP`.
- **Recommendations:** blue cards (#1570EF on #EFF8FF), named `Audit · Rec · <recommendation>`. Each card's label reads `RECOMMENDATION · <SOURCE>`, and it points to where the missing element would go.
- **`Audit · Summary` card** at the top of the column: the evidence line, issue counts by severity, the number of conflicts, Worth testing items and recommendations, **Not designed**, **Verify in build**, and which breakpoint the notes sit on.
- **`Audit · Recommendations` card:** the Recommendations from research table (Recommendation · Why · Source), 480px wide, placed at the top of the rightmost notes column. Size the column widths so the text fits inside the 448px content area. Widen the section if it doesn't fit.
- **Re-running:** first delete existing nodes in the section whose names start with `Audit · ` (and only those), then rebuild.
- **Check:** confirm every outline lands on the intended element (match on full text, not prefixes), then take one screenshot.
- **Report back** in one line: the number of notes and where they are.

## Handing off

**Not designed** and **Verify in build** become dev-handoff **Known Unknowns**. If dev-handoff runs next in the same session, pass them through as they are.
