# optimizely-tests

Runs an Optimizely test end to end, following the [Optimizely Test Playbook](https://app.notion.com/p/3f1930dda5e0810fa612d7d073c3d4a4): a stage-by-stage walkthrough from Plan to Close Out, plus helpers for variation code, click-event selectors and the test's Slack posts.

**Owner:** Carter Rathur. Install it from the [P4 plugin marketplace](../../README.md#install-one-time-per-person), which has every P4 plugin in one place.

## Prerequisites

- **Notion** connected: every skill reads the test's ticket in Product Tasks, and the walkthrough reads the playbook.
- **Slack** connected, for test-message-drafts. It only saves a draft or posts after you say yes.
- **Figma** connected, for test-variation-code when the test has a design.
- **The built-in browser or Claude in Chrome**, for reading test pages, the Optimizely snippet and the results share link. Everything is read-only: the skills never change anything in Optimizely.

## Use it

Start with the walkthrough and a ticket link:

> Walk me through this test: `<Notion ticket link>`

It asks which stage you're on, opens that stage, checks the ticket, and offers the helpers when they fit. You can also call a helper on its own:

> Find the click-event selectors for this test: `<Notion ticket link>`
>
> Write the variation code for this test: `<Notion ticket link>`
>
> Draft the launch post for this test: `<Notion ticket link>`

## What's in this plugin

```
optimizely-tests/
├── .claude-plugin/
│   └── plugin.json                  # plugin manifest: name, version, owner
├── skills/
│   ├── test-walkthrough/SKILL.md    # guides a PM through Plan, Build, QA, Launch & Monitor, Close Out
│   ├── test-variation-code/SKILL.md # writes and checks the variation code
│   ├── test-selector-finder/SKILL.md# finds and checks click-event selectors
│   └── test-message-drafts/SKILL.md # drafts the QA, launch, standup and wrap-up posts
└── README.md
```

## Updating this plugin

Edit the files in this folder, bump `version` in `.claude-plugin/plugin.json`, and push to `main`. Teammates get the new version on their next sync. The full steps are in [CONTRIBUTING.md](../../CONTRIBUTING.md). In Claude Code, you can also ask Claude to "publish my update to the P4 marketplace".
