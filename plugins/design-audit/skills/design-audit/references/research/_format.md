# Research entry format

Each block in `block-taxonomy.md` gets one research file, named `<slug>.md`. The slug is the block name in lowercase with hyphens, e.g. `foundational-product-block.md`.

Entries hold **published research only**. P4 test results never go here: they change every week, so `audit-test-history` pulls them fresh into the user's cache.

## Depth

| Depth | Used for | Findings |
|---|---|---|
| Deep | Templates and product blocks | 10–20 |
| Standard | Content blocks (Block Library) | 6–10 |
| Light | Molecules | 3–5, plus the UX laws in `ux-laws.md` |

## Sources

- **Prefer:** Baymard, NN/g, peer-reviewed studies, and platform docs (Google Search Central, Google Ads, Meta, W3C/WCAG).
- **Open every source** before citing it, and cite the page you read, not a summary of it.
- **Every finding has a source and a year.** If you can't trace a claim to a source, write **Unverified** in the Source column. Keep it only if it's useful.
- **No P4 test results,** and no claims about how a P4 brand performs.
- Prefer sources from the last 10 years. Keep an older one only if it's still the standard reference, and say so in Evidence.

## Type

| Type | Means | Strength tier in `evidence.md` |
|---|---|---|
| Study | Peer-reviewed, eyetracking, or usability testing with a stated sample | Published research |
| Benchmark | Baymard or another large-sample benchmark | Published research |
| Platform doc | Official guidance from Google, Meta or W3C | General guidance |
| Guidance | Expert heuristics or articles without new data | General guidance |

## Template

```markdown
---
block: Foundational Product Block
section: Product Block Library   # Templates · Product Block Library · Block Library · Molecules
node: "6060:38382"               # UI Kit node ID
depth: deep                      # deep · standard · light
aliases: [FPB]                   # names P4 tests use for it
status: current                  # current · deprecating · archived
replacement: ""                  # for deprecating or archived blocks
researched: 2026-12-14
---

# Foundational Product Block

**What it is:** one sentence, from the UI Kit.
**Its job:** what the user does with it on the page, in one sentence.

## Findings

| # | Finding | Fit | Type | Evidence | Source | Year |
|---|---|---|---|---|---|---|
| F1 | 25 words max, framed as what users do | All devices · organic and paid | Study | Eyetracking, 120 people | [NN/g: Scrolling and attention](https://…) | 2018 |

## What to check in a design

- One line per check, citing its finding: "Price visible on the card without a tap (F3)"

## Where sources disagree

- (only if they do)

## Gaps

- Questions no credible public research answers. P4's own tests are the only evidence there.
```

**Fit** names the devices (all, mobile or desktop) and traffic (all, organic, paid search, paid social, or email) the finding was observed on. Write "all" only when the source covers both or doesn't depend on it.

## Deprecating and archived blocks

These get a short entry: what replaces the block, and one check: "Any use of this block is a finding: use <replacement>." If the UI Kit doesn't name a replacement, write `replacement: Unverified` and the audit asks the user.
