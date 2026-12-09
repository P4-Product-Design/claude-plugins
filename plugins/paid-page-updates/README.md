# paid-page-updates

Keeps the paid roundup pages (NCOA, AARP and Fortune) in sync with brand promos: checks brand sites for deal changes, audits affiliate links, logs page changes to the sprint "Paid Page Updates" Notion ticket, adds promos to the "Paid Promos Starting & Ending" calendar, and posts daily promo reminders to #paid-media-promos.

**Owner:** Luke Roosa. Install it from the [P4 plugin marketplace](../../README.md#install-one-time-per-person), which has every P4 plugin in one place.

## Prerequisites

- Notion connected (required). Slack connected for the daily reminders.
- Claude desktop app open, with the session linked to your computer, for deal checks and link audits (they use the built-in browser).
- New here? Ask for an "Overview" and the skill walks you through setup.

## Use it

> Check promos on all pages

> Updated Legion and Swolverine, log it

> Add this promo schedule to the calendar: `<pasted schedule>`

## What's in this plugin

```
paid-page-updates/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── paid-page-updates/
│       └── SKILL.md
└── README.md
```

## Updating this plugin

Edit the files in this folder, bump `version` in `.claude-plugin/plugin.json`, and push to `main`. Teammates get the new version on their next sync. The full steps are in [CONTRIBUTING.md](../../CONTRIBUTING.md). In Claude Code, you can also ask Claude to "publish my update to the P4 marketplace".
