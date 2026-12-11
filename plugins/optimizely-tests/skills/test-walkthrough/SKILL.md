---
name: "test-walkthrough"
description: "Walk a PM through an Optimizely test one stage at a time (Plan, Build, QA, Launch & Monitor, Close Out) using the Optimizely Test Playbook, checking the ticket and handing off to the helper skills. Use when a PM starts a test, asks what's next, or wants guidance."
---

# Test walkthrough

Guides a PM through a test at their own pace, one stage at a time, using the [Optimizely Test Playbook](https://app.notion.com/p/3f1930dda5e0810fa612d7d073c3d4a4). The playbook is the source of truth: read it at the start and follow its current steps, wording and links. If it disagrees with this skill, follow the playbook and tell the PM this skill needs updating.

You guide and the PM does the work:

- Never create or change anything in Optimizely. Reading the results share link is fine (section 5).
- Never edit the ticket. Tell the PM what to update, then check that they did.
- Never post to Slack. The test-message-drafts skill drafts posts and only saves or sends one after a clear yes.

## 1. Start

1. **Ask for the ticket link first.** Your first message on activation is a short request for the link to the test's Notion ticket. Don't do anything else before asking. If the PM already pasted a link with their request, skip the ask and use it.
   - If they don't have the link handy, offer to search the Product Tasks database by test name.
   - If there's no ticket yet, say so and start at Plan (creating the ticket is part of Plan).
2. **Once you have the link:** fetch the ticket and the playbook. From the playbook you'll use The Journey (each stage's "done when" and its "What to do" dropdown) and the Optimizely Setup Guide (steps 1–10).
3. **Ask which stage they're on as a multiple-choice question.** Use the multiple-choice question tool (AskUserQuestion) when it's available. Confirm the test name and mention what the ticket says in the question text (e.g. "Got it: [P] NCOA Top Brand Mini Placement (16 pages, ticket says Running). Which stage are you on?"), but don't decide the stage from the ticket's Status.
   - The tool shows at most four options, so ask in two steps: first **Plan**, **Build**, **QA** and **Test is live** (Launch & Monitor or Close Out). If they pick Test is live, follow with **Launch & Monitor** or **Close Out**.
   - Give each option a one-line description from the playbook's "done when" so the PM can tell them apart.
   - Without the tool, list all five stages as A–E in one message and ask them to reply with a letter.
   - If the stage they pick doesn't fit the ticket (e.g. Build on a ticket that already has a Results Link), say so in one line and ask whether to carry on.
4. If they're on Launch & Monitor or Close Out and the ticket has a Results Link, read the results (section 5) before reporting anything, so the first check already has the real dates, status and numbers.

## 2. Run one stage

1. **Open the stage in one message.** It holds:
   - the stage's "done when" and the playbook's steps for it, briefly, with the links (don't paste the whole page);
   - the ticket updates the stage needs;
   - the stage's Slack drafts, if it has any (point 3);
   - for QA, Launch and Close Out, the stage's one setup guide step, filled in (point 2).
2. **Setup guide steps** (Build 1–7, QA 8, Launch 9, Close Out 10): fill them in with this ticket, not generic instructions. Use its pages and full URLs, page names ([O] or [P] + a short page name), event names ("[P] Section Takes (Test Name)"), the test name, the ticket link and the property's selector table.
   - **In Build, let the PM pick the next step.** After the stage's opening message, and again after each step, ask a multiple-choice question (AskUserQuestion) with the next three steps that aren't done yet, plus **Done with Build** as the fourth option. Example: "Which step next?" with **Step 1: Pages**, **Step 2: Tracking page**, **Step 3: Click events** and **Done with Build**. Give each step option a one-line description of what it sets up. When fewer than three steps are left, list the ones that are.
   - Then show only the step they picked, filled in, and ask again. Keep track of which steps are done, so a skipped step comes back in the next question.
   - Without the question tool, list the same options as A–D and ask them to reply with a letter.
   - **Long content goes in a file:** code, or a selector or page list over about 20 lines, goes in a file in the outputs folder rather than the chat. Say in one line what's in it.
3. **Helper skills** (table below):
   - **test-selector-finder and test-variation-code:** when the PM picks a step a helper covers (Build step 2 or 3 for the selector finder, step 5 for variation code), ask with a clickable question whether to run it: **Run it** or **I'll do it myself**. If they say yes, run it and use its output in place of the generic step. Carry what it returns (event names, selectors, class names) into the later steps.
   - **When test-variation-code returns code:** show its "How the code works" breakdown in the chat with the code file: which page sections the code targets, what it does to each, where to edit copy or links, and what happens on pages without the section. The PM should understand the code before pasting it into Optimizely.
   - **test-message-drafts:** don't ask. Draft the stage's posts automatically in the stage's opening message: the QA request at QA, the launch announcement and standup line at Launch, and the wrap-up at Close Out. Show the channel and the tags. That skill still needs a clear yes before it saves a draft to Slack or posts anything.
4. **Use one class name from the start.** Elements the variation adds use the test-variation-code naming, `optly-<test-slug>` (e.g. `optly-top-brand-mini`). Use that class in the Build step 3 event for the new element, so the event matches the code when it's written.
5. Answer questions while they work, and wait until they say the stage is done (or pick **Done with Build**).
6. **Check the stage** (section 3), and for Launch & Monitor and Close Out also the results (section 5). Also list anything still missing from earlier stages.
7. Don't move on until the PM says the gaps are covered or chooses to skip them.
8. **End the stage with a clickable question** (AskUserQuestion):
   - **Go on to <next stage>**
   - **Run <helper>**, if a helper skill would close one of the gaps
   - **Stop here**

   The PM can also type their own answer; follow what they say. If they stop, tell them they can come back any time and which stage to pick up at.

| Stage | Setup guide steps | Helper skills | Check |
|---|---|---|---|
| Plan | none | none | **Name:** [O] or [P] + property + test name. **Ticket body:** Hypothesis, Test Description, every page's full URL, and original and variation screenshots. **Properties:** Primary Metric, Property, Channel and Est. Weeks set. **Overlap:** no other running test on these pages (section 4). **Tickets:** a Design or Dev ticket is linked if Req. Design? or Req. Dev? is checked. |
| Build | 1–7 | test-selector-finder (steps 2–3), test-variation-code (step 5) | **Code:** the variation has been checked on every page. **Events:** they match the selector finder's list, and the new element's event uses its `optly-` class. **Outside Optimizely:** anything outside it (WordPress blocks, toggles) is done or has an engineering ticket. |
| QA | 8 | test-message-drafts (QA request) | **Ticket:** Experiment ID and the Optimizely link are filled in (the Optimizely Link property, or the Link to Test line in the body). Screenshots and page links are complete. **Sign-off:** a teammate signed off in the #product-team thread. |
| Launch & Monitor | 9 | test-message-drafts (launch announcement and standup line) | **Results Link:** it holds the results *share* link and you can open it (section 5). Stress this one: every later check reads it. **From the results:** status is Running, audience is Everyone, the split is about even and both versions are getting visitors. **Ticket:** Status is Running and the Testing Period start date matches the results' start date. **Announced:** in the paid or organic channel and the standup thread. |
| Close Out | 10 | test-message-drafts (wrap-up) | **From the results:** the run dates, each metric's change and significance, and whether the experiment is paused. If it still says Running, tell the PM to pause it. **Ticket:** a green Complete status, plus W, L, Inconclusive, Takeaway, Next Steps and a Testing Period whose start and end match the results. Offer a draft Takeaway built from the numbers. **Results card:** the Results & Takeaways card is filled in. **Optimizely:** WordPress (or Shopify) test leftovers removed. **What's next:** if it won, the [Product Rollout Process](https://app.notion.com/p/10d930dda5e080d78e71df3f98c31393); if iterating, a new ticket linked through Related To. |

Optimizely's primary metric is usually All Takes (unique), even when the ticket's Primary Metric is Conversion or something else. That's expected, so don't flag it.

## 3. Checking the ticket

- **What to read:** fetch the ticket.
  - Properties: Idea, Status, Property, Channel, Primary Metric, Est. Weeks, Experiment ID, Optimizely Link, Results Link, Testing Period, W, L, Inconclusive, Takeaway, Next Steps, OG Screenshot, Var. Screenshot, Req. Design?, Req. Dev?, 🎨 Design Team Tasks, 🎯 Related Engineering Tasks and Related To.
  - Body: the Hypothesis, Test Description, Specific Pages and screenshots.
- **How to report it:**
  - Start with what's done, as one short ✅ line or list.
  - Then **number the gaps**, so the PM can reply "1 done, skip 2". Lead each one with the fix: which field to update and what to put in it, or which helper skill closes it.
  - Mark items the ticket can't show (like "code checked on every page") with ❓ and ask the PM about them.
  - If something is there but off, say what's wrong with it, like a page without its full URL, a name without [O]/[P], or a Rolled Out Date on a test that wasn't rolled out.
- **Remind, don't edit:** tell the PM what to update, then check again when they say it's done.
- **Keep links private:** don't paste the Results Link or screenshot file URLs into the chat. They carry access tokens.

## 4. Overlap check (Plan)

The playbook says to make sure no other test is running on the test's pages. Every running experiment is listed in the property's public Optimizely snippet, so check it there:

1. Open a browser tab at the site's `/robots.txt` (e.g. https://sleepopolis.com/robots.txt). Never open the test pages themselves.
2. Fill in `URLS` and run the script below with the browser's JavaScript tool.
3. Read the result:
   - **`overlaps`:** each running test that shares a page with this one, and which pages. A name starting with "100%" is a rollout, not a test, but it still changes those pages, so mention it.
   - **Other properties:** a test in another Optimizely project, like [O] Fortune vs [P] Fortune, won't show up. Check the Running tickets in Product Tasks as well if the pages could be in two projects.
4. Close the tab.

```js
// ===== Fill in this block =====
const URLS = [
  'https://sleepopolis.com/best-mattress/'
];
const THIS_TEST = '';   // this test's name in Optimizely once it exists, so it isn't flagged against itself
// ===== Don't edit below =====
const html = await (await fetch(URLS[0], { cache: 'no-store' })).text();
const src = (html.match(/https:\/\/cdn\.optimizely\.com\/js\/\d+\.js/) || [])[0];
if (!src) throw new Error('No Optimizely snippet found on ' + URLS[0]);
const t = await (await fetch(src, { cache: 'no-store' })).text();
const balanced = (s, i) => { let d = 0; for (let j = i; j < s.length; j++) { if (s[j] === '[') d++; else if (s[j] === ']' && --d === 0) return s.slice(i, j + 1); } return ''; };
const views = {};
for (const m of t.matchAll(/\{"id": "(\d+)", "category": "[^"]*", "apiName": "[^"]*", "name": "([^"]*)", "staticConditions": /g)) {
  const conds = balanced(t, m.index + m[0].length);
  views[m[1]] = Array.from(conds.matchAll(/\{"match": "(\w+)", "type": "url", "value": "([^"]+)"\}/g)).map(x => ({ match: x[1], value: x[2].replace(/\\\//g, '/') }));
}
const norm = u => u.replace(/^https?:\/\/(www\.)?/, '').replace(/[?#].*$/, '').replace(/\/$/, '').toLowerCase();
const hits = (c, url) => c.match === 'regex' ? new RegExp(c.value).test(url) : c.match === 'substring' ? url.toLowerCase().includes(c.value.toLowerCase()) : norm(c.value) === norm(url);
const layers = Array.from(t.matchAll(/"name": "([^"]+)", "commitId"/g)).map(m => ({ name: m[1], i: m.index }));
const overlaps = [];
layers.forEach((L, k) => {
  if (L.name === THIS_TEST) return;
  const seg = t.slice(L.i, k + 1 < layers.length ? layers[k + 1].i : t.length);
  const vm = seg.match(/"viewIds": \[([^\]]*)\]/);
  const ids = vm ? Array.from(vm[1].matchAll(/"(\d+)"/g)).map(x => x[1]) : [];
  const shared = URLS.filter(u => ids.some(id => (views[id] || []).some(c => hits(c, u))));
  if (shared.length) overlaps.push({ test: L.name, sharedPages: shared });
});
({ runningInThisProject: layers.map(l => l.name), overlaps });
```

## 5. Reading the results (Launch & Monitor, Close Out)

Read the results yourself instead of asking the PM for numbers. Only ask for what the results can't show: the call itself, whether WordPress or Shopify leftovers are gone, and the Results & Takeaways card.

1. **Open the Results Link** from the ticket in a new built-in browser tab (load the built-in-browser skill first). It's an Optimizely results share link and opens without signing in. Read only: never click Pause, Publish, Reset Results or anything else that changes the experiment.
2. **Wait for it to load.** The first read often shows only the project menu. Wait about 5 seconds and read the page text again.
3. **Pull these:**
   - Experiment name and status (Running or Paused), Last Published, Days Running, audience and page.
   - The results date range. Its start is the Testing Period start; at Close Out, its end is the end date.
   - Visitors per variation and the split.
   - For each metric: the original and variation values, the change, and the statistical significance shown for the primary metric. Results can still be catching up (the page says so); mention that if you see it.
4. **Close the tab.**
5. **Compare with the ticket** and flag mismatches: Testing Period vs. the actual run dates, a Complete status while Optimizely still says Running, an Optimizely name that differs from the ticket name, or a split that isn't even.
6. **Report significance as it is.** Say which changes are at stat sig and which are only directional, and point to the minimums page linked in the Close Out dropdown. The PM makes the call.
7. **Hand the numbers on.** When test-message-drafts drafts the launch, standup or wrap-up post, give it the figures and dates so the PM doesn't have to type them again.

**If you can't read it:** the Results Link is empty or isn't a share link, or the built-in browser is offline. At Launch, ask the PM to add the share link (setup guide step 9). Otherwise check [Product Lab](https://productlab.pillarfour.com/experiments), which matches tickets by Experiment ID and updates at 9am for sleep and fitness and 10am for well, or ask the PM for the numbers.

**When to call it:** add Est. Weeks to the Testing Period start date to estimate when it'll have enough data, and compare it with Days Running from the results.

## Rules

- **Order at the start:** ticket link first, then the stage as a multiple-choice question (section 1). Don't skip either step.
- **Pace:** one stage at a time, with each stage opened in one message. In Build, show one setup step at a time, picked by the PM from the next three. Keep messages short and link to the playbook instead of repeating it.
- **Clickable choices:** use the question tool for the stage, the next Build step, helper offers and the end of each stage. Always follow a typed answer instead of a listed option.
- **Look before you ask:** read the ticket and, from Launch on, the results before asking the PM for anything. Ask about what neither source shows, and still ask which stage they're on.
- **Hand off:** ask before running test-selector-finder or test-variation-code, and draft test-message-drafts posts automatically. Let each helper do its job, including its own approvals.