# design-audit

Judges whether a design is the best it can be for its context: a Figma design, a live page, a local HTML file, a dev server, a Claude artifact, or an email. It returns a short, prioritized list of issues based on how users will actually behave on the page, with the evidence behind each one: UX laws, published research on each block the design uses, and every past P4 test that applies. Then it adds notes to the Figma canvas next to each issue.

**Owner:** Chance Chipman. Install it from the [P4 plugin marketplace](../../README.md#install-one-time-per-person), which has every P4 plugin in one place.

## Prerequisites

- **Figma connector:** reads designs and the SO UI Kit's block list, and writes notes.
- **Notion connector:** reads past tests from Product Tickets and Results & Takeaways. Without it, audits still run, but without test history, and say so.
- **A browser** for live pages, local files, dev servers and artifacts. Claude's built-in browser handles localhost and local files.
- **Web search:** used to research blocks that don't have a research entry yet.

## Use it

> Audit this design: `<figma link>`

> Audit my local build: `~/Projects/site/index.html`, organic traffic

> Audit the "roundup" dev server for Sleepopolis paid search

> Audit this artifact: `<claude.ai artifact link>`

> Audit this live page: `<url>`, and this email: `<figma link>`

Claude takes screenshots and asks a few intake questions (input type, brand, page type, traffic channel, primary action, breakpoints, and what's out of scope). Then:

1. **Names the blocks** on the page, using the SO UI Kit's current block list.
2. **Gathers evidence in parallel** with two agents:
   - **audit-test-history** finds past P4 tests for this brand, sister brands, the template and each block, labeled by significance, age and channel.
   - **audit-block-research** collects published research (Baymard, NN/g, peer-reviewed studies, platform docs) for each block, with sources and years.
3. **Posts the audit in chat:**
   - an evidence line: how many tests and studies, when they were pulled, which blocks
   - issue tables in priority groups, each issue with an Evidence column
   - **Conflicts with past tests:** where the design goes against a result, and what won
   - **Worth testing:** ideas that rest only on research or on old tests
   - recommendations from research, states that aren't designed, and items to verify in the build
4. **After you review it,** writes `Audit · <issue>` notes into Figma beside each issue, with an evidence line on each card, plus a summary card and a recommendations table. It never edits the design frames.

## How evidence is weighed

Strongest first: a significant test on the same brand, a non-significant test on the same brand, a significant test on a sister brand, published research, then general guidance.

- **Age:** tests under 12 months count fully. Tests 12–24 months old get a "check" label. Tests over 24 months old, or run before a redesign that changed what they tested, are labeled **Dated**: they're shown, but never decide a finding alone.
- **Channel:** a paid result never applies to an organic page, or the reverse. PMax and other paid traffic are kept apart too, and device splits are noted.
- **Severity:** going against a significant test on the same brand and channel makes an issue at least High.

The full rules are in `skills/design-audit/references/evidence.md`.

## What it checks against

- **Playbooks** for each page type: PDP, collection, homepage, long-form content, affiliate review and roundup, comparison, quiz results, partner co-branded, landing pages (paid social, paid search / PMax, email, lead-gen), and emails. Trust factors, the conversion zone, and section jobs are always checked, and an older-adults (50+) modifier is added for those audiences.
- **UX laws:** Fitts's law, Hick's law, Jakob's law, social proof, and more.
- **Block research:** 21 prebuilt entries for the 9 templates and 12 product blocks. The other content blocks and molecules are researched the first time an audit meets one.
- **Past P4 tests** from Notion.
- **Accessibility:** 44px targets, WCAG contrast, and states that rely on color alone.

The not-designed and verify-in-build lists feed straight into **dev-handoff**'s Known Unknowns.

## Where it saves things

Test pulls and new research are cached in the plugin's data folder, `~/.claude/plugins/data/design-audit-p4-product-design/`, which survives plugin updates. If that folder isn't available, it uses `~/.claude/design-audit/`. A test pull is reused for 30 days, after which only newer tickets are fetched. The first audit takes longest: it reads every completed ticket through a saved Notion view, which doesn't use up the workspace's shared Notion query allowance. Audits running at the same time share the cache safely, because it holds only what Notion says, never one design's verdicts.

## Share new research with the team

When an audit researches a block for the first time, the entry is saved to your cache's `research/` folder. To give it to everyone:

1. Copy the entry from `research/<block>.md` in your cache folder to `skills/design-audit/references/research/` in this plugin.
2. Check that every finding has a source and year, and that nothing from a P4 test slipped in.
3. Ask Claude to "publish my design-audit update to the P4 marketplace" (the p4-publisher plugin), which bumps the version and pushes it.

## What's in this plugin

```
design-audit/
├── .claude-plugin/
│   └── plugin.json
├── agents/
│   ├── audit-test-history.md     # past P4 tests from Notion
│   └── audit-block-research.md   # published research per block
├── skills/
│   └── design-audit/
│       ├── SKILL.md              # workflow, output format, Figma notes
│       └── references/
│           ├── playbooks.md      # best practices per page type
│           ├── checks.md         # user-behavior checks
│           ├── scoring.md        # severity, effort, priority groups
│           ├── ux-laws.md        # UX laws and what they mean on a page
│           ├── evidence.md       # sources, strength, age, fit, labels, Notion queries, cache
│           ├── block-taxonomy.md # SO UI Kit blocks, node IDs, test names
│           └── research/         # one research entry per block (format in _format.md)
└── README.md
```

## Updating this plugin

Edit the files in this folder, bump `version` in `.claude-plugin/plugin.json`, and push to `main`. Teammates get the new version on their next sync. The full steps are in [CONTRIBUTING.md](../../CONTRIBUTING.md). In Claude Code, you can also ask Claude to "publish my update to the P4 marketplace".
