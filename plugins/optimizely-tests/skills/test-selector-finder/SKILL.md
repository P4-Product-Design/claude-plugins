---
name: "test-selector-finder"
description: "Find and check the Optimizely click-event selectors for a test. Reads every test page (read-only), finds which P4 sections each page has, counts what each event would catch, flags gaps and double counting, and returns paste-ready event names and selectors. Use when setting up events and metrics for an Optimizely test, or checking an existing test's events."
---

# Test selector finder

Turns a test's page list into the click events to create in Optimizely, and checks every selector on every page before anyone builds it. It only reads pages: it never creates or changes anything in Optimizely and never clicks links on the site.

The team's standard selectors are the tables in step 3 of the Optimizely Setup Guide in the [Optimizely Test Playbook](https://app.notion.com/p/3f1930dda5e0810fa612d7d073c3d4a4), which is the source of truth.

## 1. Gather the inputs

- **Pages:** the Specific Pages list from the test ticket in Product Tasks, or ask for the URLs. Use full URLs.
- **Test name and prefix:** the short test name (e.g. "Comparison Table Header") and [O] for organic or [P] for paid.
- **Events:** fetch the playbook and use the property's table from step 3 of the setup guide, if it has one, adding the flags described under Standard event lists. If Notion can't be reached, use the copies at the bottom of this file. If the property has no standard list, leave `events` empty and the script finds the sections on the pages itself.
- **What the test adds:** if the variation adds a new clickable element (like a mini placement), get its selector and where it sits on the page.

## 2. Run the check

1. Open a browser tab at the site's `/robots.txt` (e.g. https://sleepopolis.com/robots.txt). That puts the tab on the same site so the script can fetch the pages, without loading Optimizely, so it creates no test traffic. Use whichever browser tools you have (the built-in browser or Claude in Chrome). If a test spans two domains, run it once per domain.
2. Fill in `CONFIG` in the script at the bottom and run it with the browser's JavaScript tool. It fetches each page's HTML and parses it without running the page's scripts. It also writes the result onto the robots.txt page, so if the JavaScript tool cuts the result off, read it with the page-text tool.
3. Close the tab when you're done.

## 3. Read the results

- `eventsToCreate`: the event names and selectors.
- `table`: how many links each event catches on each page.
- `zeroOnEveryPage`: don't create these (e.g. PBL Takes on SO organic roundups, which have no PBLs), unless they're rendered after the page loads (see step 4). If a standard event shows 0 on pages that clearly have that section, its selector in the playbook may be out of date, so tell the PM.
- `zeroOnSomePages`: fine when that section isn't on those pages. Mention it.
- `takesNotInAnySection`: affiliate links only All Takes will count, like links in article text, tables or lists. Say where they are. If there are a lot, offer `otherTakesSelector` as an optional "Other Takes" event.
- `matchedByTwoEvents`: the same link would count in two sections. Fix one of the selectors with `:not()`.
- `(n not takes)` next to a count: that selector also catches links that aren't affiliate or phone links, so the event counts clicks All Takes doesn't. On store roundups (e.g. Costco), some H2 links go straight to the retailer. Ask the PM whether those should count.
- `wrapperBlocksSkipped`: blocks that wrap other sections, left out on purpose.
- `failedPages`: check those URLs.

## 4. What this check can't see

The script reads the HTML the server sends, so it misses anything added by JavaScript after the page loads:

- the element the test adds (Optimizely adds it),
- quiz results (3QQ Takes),
- countdown timers (Urgency Takes),
- phone numbers swapped in by call tracking.

For the element the test adds, create its own event (e.g. `.so-tbmp a`). If it sits inside an existing section, add `:not(<its selector>)` to that section's selector so it isn't counted twice. The NCOA Mini Placement test did this with `:not(.so-tbmp__card)` on PBL Takes.

For the others, before launch, open one test page itself, let it finish loading, set `live: true` and run the script on that tab. Don't do this on a test that's already live, because opening the page counts as a visit.

## 5. Hand it back

Give the PM:

1. The events to create, each as `name → selector`, with All Takes first (it becomes the primary metric).
2. The URL list for the tracking page's URL Match, one per line.
3. A short list of flags and what to do about each one.
4. The per-page counts table.

The URL list goes in the tracking page's URL Match (setup guide step 2) and the events in step 3.

## Standard event lists

Copies of the playbook's step 3 tables, for when Notion can't be reached. If the playbook's tables differ, use the playbook's. Paste one of these into `events`. Flags: `all: true` marks All Takes, `notTake: true` marks an event that isn't a link click (3QQ Submits), and `crossCut: true` marks a breakdown that overlaps sections on purpose (Phone Takes).

**Sleepopolis (organic)**

```js
[
  { name: 'All Takes', selector: 'a[href*="/go/"]', all: true },
  { name: 'Listicle Takes', selector: '.p4-products-product-listicle a' },
  { name: 'Comparison Table Takes', selector: '.p4-products-comparison-table a' },
  { name: 'FPB Takes', selector: '.p4-products-foundational-product-block a[href*="/go/"]' },
  { name: 'PBL Takes', selector: '.p4-products-product-block-lite a' },
  { name: 'Header Takes', selector: 'h2 a' },
  { name: '3QQ Takes', selector: '.quiz-result__card a[href*="/go/"]' },
  { name: '3QQ Submits', selector: 'button.button-base', notTake: true }
]
```

**NCOA (paid)**

```js
[
  { name: 'All Takes', selector: 'a[href*="/go/"], a[href*="surveys.ncoa.org/"], .p4-products-product-block-lite__cta-button--secondary, .p4-products-foundational-product-block__cta-button-secondary', all: true },
  { name: 'Listicle Takes', selector: '.p4-products-product-listicle a[href*="shop.ncoa.org/go/"], .p4-products-product-listicle a[href*="surveys.ncoa.org/"]' },
  { name: 'PBL Takes', selector: '.p4-products-product-block-lite a[href*="shop.ncoa.org/go/"], .p4-products-product-block-lite a[href*="surveys.ncoa.org/"], .p4-products-product-block-lite__cta-button--secondary' },
  { name: 'FPB Takes', selector: '.p4-products-foundational-product-block a[href*="shop.ncoa.org/go/"], .p4-products-foundational-product-block a[href*="surveys.ncoa.org/"], .p4-products-foundational-product-block__cta-button-secondary' },
  { name: 'Tile Takes', selector: '.p4-products-product-row a[href*="shop.ncoa.org/go/"]' },
  { name: 'Phone Takes', selector: '.p4-products-product-block-lite__cta-button--secondary, .p4-products-foundational-product-block__cta-button-secondary', crossCut: true },
  { name: 'Urgency Takes', selector: '.check-price-button, .ncoa-countdown-timer__cta-button' }
]
```

## Script

```js
// ===== Fill in this block =====
const CONFIG = {
  testName: 'Comparison Table Header',   // goes in every event name
  prefix: '[O]',                          // [O] organic, [P] paid
  urls: [
    'https://sleepopolis.com/best-mattress/',
    'https://sleepopolis.com/best-mattress/best-mattress-for-kids/'
  ],
  events: [],    // empty = find the sections automatically, or paste a standard list
  live: false    // true = check only the page this tab is on, after it has fully loaded
};
// ===== Don't edit below =====
const TAKE = 'a[href*="/go/"], a[href*="surveys."], a[href^="tel:"]';
const ROOT_RE = /^p4-(?:products|blocks)-[a-z0-9]+(?:-[a-z0-9]+)*$/;
const NAMES = { 'p4-products-product-listicle': 'Listicle', 'p4-products-comparison-table': 'Comparison Table', 'p4-products-product-block-lite': 'PBL', 'p4-products-foundational-product-block': 'FPB', 'p4-products-product-row': 'Tile', 'p4-blocks-callout': 'Callout' };
const safe = (fn, d) => { try { return fn(); } catch (e) { return d; } };
const num = v => parseInt(String(v), 10) || 0;
const rootClass = el => (el.getAttribute('class') || '').split(/\s+/).find(x => ROOT_RE.test(x));
const rootElOf = el => { for (let n = el.parentElement; n; n = n.parentElement) if (rootClass(n)) return n; return null; };
const where = el => { const r = rootElOf(el); if (r) return rootClass(r); for (let n = el; n; n = n.parentElement) { const t = n.tagName.toLowerCase(); if (['header', 'nav', 'aside', 'footer', 'h1', 'h2', 'h3', 'h4', 'table'].includes(t)) return t; } const p = el.parentElement && el.parentElement.closest('[class]'); return p ? p.tagName.toLowerCase() + '.' + p.getAttribute('class').trim().split(/\s+/)[0] : 'page body'; };
const titleCase = s => s.replace(/^p4-(?:products|blocks)-/, '').split('-').map(w => w[0].toUpperCase() + w.slice(1)).join(' ');
const docs = [];
if (CONFIG.live) docs.push({ page: location.pathname, status: 200, doc: document });
else for (const url of CONFIG.urls) {
  try { const res = await fetch(url, { cache: 'no-store' }); docs.push({ page: new URL(url).pathname, status: res.status, doc: new DOMParser().parseFromString(await res.text(), 'text/html') }); }
  catch (err) { docs.push({ page: url, status: 'error: ' + err }); }
}
let events = CONFIG.events && CONFIG.events.length ? CONFIG.events : null;
const wrappers = [];
if (!events) {
  const byClass = new Map();
  docs.forEach(d => d.doc && d.doc.querySelectorAll(TAKE).forEach(a => { const r = rootElOf(a); if (r) { const c = rootClass(r); if (!byClass.has(c)) byClass.set(c, new Set()); byClass.get(c).add(r); } }));
  const allRoots = Array.from(byClass.values()).flatMap(s => Array.from(s));
  const sectionClasses = Array.from(byClass.keys()).filter(c => { const w = Array.from(byClass.get(c)).some(el => allRoots.some(o => o !== el && el.contains(o))); if (w) wrappers.push(c); return !w; });
  events = [{ name: 'All Takes', selector: 'a[href*="/go/"]', all: true }]
    .concat(sectionClasses.map(c => ({ name: (NAMES[c] || titleCase(c)) + ' Takes', selector: '.' + c + ' a[href*="/go/"]' })))
    .concat([{ name: 'Header Takes', selector: 'h2 a[href*="/go/"]' }]);
}
const all = events.find(e => e.all);
const sections = events.filter(e => !e.all && !e.notTake && !e.crossCut);
const otherSel = all && sections.length ? all.selector.split(',').map(s => s.trim() + ':not(' + sections.map(e => e.selector).join(', ') + ')').join(', ') : null;
const names = events.map(e => e.name).concat(otherSel ? ['Other Takes'] : []);
const rows = [], uncovered = {}, twice = {};
for (const d of docs) {
  if (!d.doc) { rows.push({ page: d.page, status: d.status }); continue; }
  const takes = Array.from(d.doc.querySelectorAll(TAKE));
  const counts = {};
  for (const e of events) {
    const els = safe(() => Array.from(d.doc.querySelectorAll(e.selector)), null);
    if (!els) { counts[e.name] = 'invalid selector'; continue; }
    const nonTake = e.notTake ? 0 : els.filter(el => !el.matches(TAKE)).length;
    counts[e.name] = nonTake ? els.length + ' (' + nonTake + ' not takes)' : els.length;
  }
  if (otherSel) counts['Other Takes'] = safe(() => d.doc.querySelectorAll(otherSel).length, 'invalid selector');
  for (const t of takes) {
    const hits = sections.filter(e => safe(() => t.matches(e.selector), false)).map(e => e.name);
    if (!hits.length) { const w = where(t); uncovered[w] = (uncovered[w] || 0) + 1; }
    if (hits.length > 1) { const k = hits.join(' & '); twice[k] = (twice[k] || 0) + 1; }
  }
  rows.push({ page: d.page, status: d.status, counts });
}
const ok = rows.filter(r => r.counts);
const result = {
  eventsToCreate: events.map(e => ({ name: CONFIG.prefix + ' ' + e.name + ' (' + CONFIG.testName + ')', selector: e.selector })),
  otherTakesSelector: ok.some(r => num(r.counts['Other Takes']) > 0) ? otherSel : null,
  wrapperBlocksSkipped: wrappers,
  zeroOnEveryPage: names.filter(n => n !== 'Other Takes' && ok.length && ok.every(r => num(r.counts[n]) === 0)),
  zeroOnSomePages: names.filter(n => ok.some(r => num(r.counts[n]) === 0) && ok.some(r => num(r.counts[n]) > 0)).map(n => n + ': ' + ok.filter(r => num(r.counts[n]) === 0).map(r => r.page).join(', ')),
  takesNotInAnySection: uncovered,
  matchedByTwoEvents: twice,
  failedPages: rows.filter(r => r.status !== 200).map(r => r.page + ' (' + r.status + ')'),
  table: ['page | ' + names.join(' | ')].concat(rows.map(r => r.page + ' | ' + (r.counts ? names.map(n => r.counts[n]).join(' | ') : r.status))).join('\n'),
  trackingPageUrls: CONFIG.live ? location.href : CONFIG.urls.join('\n')
};
if (!CONFIG.live) document.body.innerText = JSON.stringify(result, null, 1);
result;
```