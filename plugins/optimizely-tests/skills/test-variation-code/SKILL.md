---
name: "test-variation-code"
description: "Write the Optimizely variation code for a test from its ticket, design and pages, as per-page Code Editor code or a reusable template (the PM chooses), then check it on script-free copies of every test page. Use when a PM needs to build or fix a test variation."
---

# Test variation code

Writes the code for a test's variation(s) and checks it on every test page before anyone pastes it into Optimizely. It never creates or changes anything in Optimizely: the PM pastes the code in. It never opens the live test pages either, because that loads Optimizely and counts as a visit. Pages are read through a tab on the site's robots.txt, the same way the test-selector-finder skill does it.

This is step 5 of the Optimizely Setup Guide in the [Optimizely Test Playbook](https://app.notion.com/p/3f1930dda5e0810fa612d7d073c3d4a4). If the playbook and this skill disagree, follow the playbook and tell the PM this skill needs updating.

## 1. Ask how they want it built

Unless they already said, ask the PM which they want. Use your question tool if you have one:

- **Custom code for each page:** JavaScript (and CSS) pasted into each page rule in the Code Editor. Quickest, and right for most one-off tests.
- **An Optimizely template:** a reusable block with editable fields (product names, scores, links) that's added to each page with the Visual Editor. Better when the same component goes on many pages with different content, or might be rolled out later.

Say which one fits this test and why, but let them choose.

## 2. Gather the inputs

- **The ticket** (Product Tasks): Test Description, Hypothesis, the Specific Pages list, the original and variation screenshots, any Figma link, and how many variations there are (a 3-way test needs code for each).
- **The design:** if there's a Figma link and a Figma connector, pull the frame's screenshot and design details (sizes, colors, fonts, copy), following that connector's own instructions. Otherwise work from the ticket's screenshots (download them and look at them). Ask for anything that's unclear, like exact copy, which brands it applies to, or how it should look on mobile.
- **Past work:** search the [Code Sharing](https://app.notion.com/p/765bc35a7e914aecb1e51dec17754dd2) library for similar components and selectors. For a big new component built from Figma, [AI Build Step by Step](https://app.notion.com/p/234930dda5e08065b5bfd079d653283a) covers the Figma → Lovable → template route.

## 3. Study the pages

1. Open a browser tab at the site's `/robots.txt` (e.g. https://sleepopolis.com/robots.txt). One tab per domain.
2. With the browser's JavaScript tool, fetch each test page's HTML and parse it without running it: `new DOMParser().parseFromString(await (await fetch(url, { cache: 'no-store' })).text(), 'text/html')`.
3. Find the elements the change targets and confirm they exist on every page. Note pages that differ, like a page with no comparison table or a different number of products.
4. Prefer the P4 block classes (`.p4-products-…`, `.p4-blocks-…` and their `__` children) over position-based selectors like `nth-child`.

## 4. Write it

Follow the team's patterns from live tests:

- **Plain JavaScript in the team's style:** `var` and `function`, no jQuery, wrapped in a function so nothing leaks onto the page.
- **Wait for elements:** use `window.optimizely.get('utils').waitForElement('<selector>').then(function (el) { … })` instead of assuming the element is already there.
- **Fail safe:** if a target or the data you need is missing, leave the page as it is. Never guess and never throw.
- **Run once:** put a marker class (e.g. `optly-<test-slug>`) on everything you add or change, and skip anything that already has it.
- **Keep tracking intact:**
  - Don't remove, duplicate or change affiliate links (`/go/`), so the take-link count stays the same unless the test is meant to change it.
  - Give any new clickable element its own class (e.g. `optly-<test-slug>__cta`) so it can get its own event.
  - If that element sits inside a tracked section, note the `:not()` exclusion for the test-selector-finder skill.
- **CSS:** scope every rule to your own classes and include mobile rules. It goes in the Code Editor's CSS for that page. A template gets its own CSS.
- **Per-page content:** take it from the page when you can (e.g. superlatives from the H2 headings). Otherwise put a small data map at the top of that page's code.
- **Each arm separately:**
  - Write code for each variation.
  - If WordPress has both versions on the page (e.g. the new block sits next to the old one), the Original needs code too, usually to hide the new block.
  - Never put arm-specific code in All Variations: that's shared code and runs in the Original too.
- **Nothing else:** no network requests, tracking calls, cookies or localStorage unless the test is about them.
- **Comment each block:** start each part of the code with a short plain-English comment (e.g. `// Add the badge under each product name`). These comments line up with the step-by-step in the breakdown (section 6).

**Template mode** (Implementation → Templates). Optimizely templates use:

- **Fields:** each one has a name, API name, type and default, e.g. a Selector field `selector` for where it goes.
- **HTML** with mustache placeholders: `{{ extension.field }}` (escaped) or `{{{ extension.field }}}` for rich text.
- **CSS** for the template.
- **Apply JS** that inserts `extension.$html` at the chosen spot, e.g.:

```js
var utils = window.optimizely.get('utils');
utils.waitForElement(extension.selector).then(function (el) {
  el.insertAdjacentHTML('beforebegin', extension.$html);
});
```

Add an Undo JS that removes what Apply added. The team's older templates use `widget.` instead of `extension.`, and both work.

## 5. Check it on every page

Run the check script at the bottom from the robots.txt tab. For each page it:

1. Builds a copy of the page with every script removed, so Optimizely, analytics and the site's own JavaScript never run.
2. Runs your code in that copy and reports:
   - errors,
   - how many elements your code changed (via `markSelector`),
   - the take links before and after.

Then:

- **Every page should run with no errors.**
- **Changed count:** it should match what you expect, like one per product. A 0 usually means that page doesn't have the target (e.g. no comparison table), so tell the PM.
- **Take links:** they should stay the same unless the test means to change them. If they changed, find out why before handing it over.
- **Template mode:** check it the same way. Render the HTML with each page's field values, and pass the Apply JS with `var extension = { …fields, $html: '<rendered html>', $instance: 'check' };` at the top as `code`.
- **Screenshots:** set `show: true` and check one page against the design:
  1. Scroll the preview to the change with `document.querySelector('iframe.optly-preview').contentDocument.querySelector('<selector>').scrollIntoView()`.
  2. Take a screenshot.
  3. Set `width: 390` and run it again for mobile.
  4. Remove the preview when you're done: `document.querySelectorAll('iframe.optly-preview').forEach(f => f.remove())`.

Lazy-loaded images can show up blank in the copy, and anything the page builds after it loads isn't there (quiz results, countdown timers, call-tracking numbers). Those need checking in Optimizely's Preview.

## 6. Hand it back

Give the PM:

1. **The code**, grouped by arm (Original if needed, Variation #1, Variation #2) and by page, in code blocks. If the same code works on every page, say so.
2. **How the code works**, in plain language for a PM who doesn't read JavaScript. Write it about the code you actually wrote, not general JavaScript. Do it for each arm, and for each group of pages that gets different code:
   - **What it targets:** a table with each selector the code uses, the section of the page it points to, named the way it looks on the page (e.g. `.p4-products-list__item` → "each product card in the top product list"), and what the code does there (adds something after it, hides it, changes its text). Note any page that doesn't have that section.
   - **Step by step:** 3–6 short numbered lines that follow the code in order, matching its comments. For example: waits for the product list to load, reads each product's name, builds the badge, adds it under the name, and marks it with `optly-<test-slug>` so it only runs once.
   - **Where the content comes from:** pulled from the page, from the data map at the top of the code, or from template fields. Say which line the PM edits to change copy, a link or an image. In template mode, say what each field controls.
   - **Styles:** one or two lines on what the CSS does, including what changes on mobile.
   - **If something's missing:** the page stays as it is. Name the pages this applies to, from the check results.
   - **Tracking:** whether take links are untouched (or what changed and why), and the class on any new clickable element, for its event.
3. **Where it goes:**
   - **Custom code:** Design → Code Editor → Edit code for the variation → on Page Rule, pick the page → paste the JS (and CSS). Repeat for every page, then use Preview (setup guide step 5).
   - **Template:** create it under Implementation → Templates with the fields, HTML, CSS, Apply JS and Undo JS above, then add it to each page in the Visual Editor with that page's field values.
4. **The check results:** a table with page, ran OK, take links before → after, and elements changed. Add the desktop and mobile screenshots.
5. **New clickable elements:** their selectors, for the test-selector-finder skill, with any `:not()` exclusions.
6. **What to check in Optimizely's Preview:** both arms, mobile, and anything the copy couldn't show.

## Check script

```js
// ===== Fill in this block =====
const CHECK = {
  pages: [
    { url: 'https://sleepopolis.com/best-mattress/', code: `/* variation JS for this page */`, css: `` }
  ],
  takeSelector: 'a[href*="/go/"]',     // the test's All Takes selector
  markSelector: '.optly-test-slug',    // what your code adds or marks, to count changes ('' to skip)
  width: 1280,                         // 1280 desktop, 390 mobile
  show: false                          // true = leave the last page's preview on screen for a screenshot
};
// ===== Don't edit below =====
const sleep = ms => new Promise(r => setTimeout(r, ms));
document.querySelectorAll('iframe.optly-preview').forEach(f => f.remove());
const results = [];
for (const p of CHECK.pages) {
  const res = await fetch(p.url, { cache: 'no-store' });
  const doc = new DOMParser().parseFromString(await res.text(), 'text/html');
  doc.querySelectorAll('script, noscript, iframe').forEach(n => n.remove());
  const base = doc.createElement('base'); base.href = p.url; doc.head.prepend(base);
  const frame = document.createElement('iframe');
  frame.className = 'optly-preview';
  frame.style.cssText = 'position:fixed;top:0;left:0;width:' + CHECK.width + 'px;height:100vh;border:0;background:#fff;z-index:2147483647;';
  document.body.appendChild(frame);
  await new Promise(r => { frame.onload = r; frame.srcdoc = '<!doctype html>' + doc.documentElement.outerHTML; });
  const w = frame.contentWindow, d = frame.contentDocument;
  let error = null;
  w.addEventListener('error', e => { error = error || String(e.message); });
  w.addEventListener('unhandledrejection', e => { error = error || String(e.reason); });
  w.optimizely = { get: k => k === 'utils' ? {
    waitForElement: sel => new Promise(resolve => { const t0 = Date.now(); (function poll() { const el = d.querySelector(sel); if (el) return resolve(el); if (Date.now() - t0 < 5000) setTimeout(poll, 50); })(); }),
    observeSelector: (sel, cb) => { d.querySelectorAll(sel).forEach(cb); }
  } : null };
  const before = d.querySelectorAll(CHECK.takeSelector).length;
  try {
    if (p.css) { const s = d.createElement('style'); s.textContent = p.css; d.head.appendChild(s); }
    w.Function('$', p.code)(undefined);
  } catch (e) { error = String(e); }
  await sleep(1500);
  results.push({ page: new URL(p.url).pathname, status: res.status, error, takesBefore: before, takesAfter: d.querySelectorAll(CHECK.takeSelector).length, changed: CHECK.markSelector ? d.querySelectorAll(CHECK.markSelector).length : null });
  if (!CHECK.show || p !== CHECK.pages[CHECK.pages.length - 1]) frame.remove();
}
results;
```