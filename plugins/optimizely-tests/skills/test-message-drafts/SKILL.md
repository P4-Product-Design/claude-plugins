---
name: "test-message-drafts"
description: "Draft the Slack posts for an Optimizely test (QA request, launch announcement, wrap-up, standup line) from its Notion test ticket, with the ticket link, page list, channel, stakeholder tags and screenshots filled in. Use when a PM says a test is ready for QA, is launching or has ended, or asks for a test's Slack message."
---

# Test message drafts

Writes the Slack posts the product team sends for every Optimizely test, filled in from the test ticket in Product Tasks. Nothing goes to Slack until the PM approves that specific message.

The process lives in the [Optimizely Test Playbook](https://app.notion.com/p/3f1930dda5e0810fa612d7d073c3d4a4), and the playbook is the source of truth. If its channels, example posts or ticket steps differ from this skill, follow the playbook and tell the PM this skill needs updating. If Notion can't be reached, use what's below.

## 1. Ask which post

Unless the PM already said which post they want, ask before doing anything else. Don't pick one from the ticket's Status. Use your question tool if you have one, with these options:

- QA request
- Launch announcement (plus the standup line)
- Wrap-up
- Standup line only

## 2. Read the playbook and the ticket

- Fetch the playbook once per conversation. Read **QA & Launch** (where each post goes, what it includes, the example posts) and the **Launch & Monitor** and **Close Out** dropdowns in The Journey (ticket updates and the wrap-up line).
- Get the test ticket link. If you only have a name, search Notion for it in the Product Tasks database, then fetch the page.
- Pull from the ticket:
  - **Title** (the Idea property), **Channel** (Organic, Paid Search, etc.) and **Property**
  - From the page body: **Test Description**, **Hypothesis** or **Test Goal**, and the **Specific Pages** URL list
  - **OG Screenshot** and **Var. Screenshot**, or the original and variation screenshots in the body
  - For wrap-ups: **W, L, Inconclusive**, **Takeaway** and **Next Steps**
- Ticket link for Slack: `https://app.notion.com/p/<page id>`.
- Short test name: the title without bracketed tags like [O], [P] or [Test] and without the property, e.g. "[O] [Test] SO Expandable PBL" → "Expandable PBL".

If the ticket is missing something the chosen post needs (pages, a description, results), ask for it. Don't guess.

## 3. Channel and who to tag

| Post | Channel | Tag |
|---|---|---|
| QA request | #product-team (C08410W9ZUJ) | Nobody, unless the PM names a teammate |
| Standup line | Today's standup thread in #product-team, if there is one | Nobody |
| Organic launch or wrap-up for Sleepopolis or Mattress Clarity | #so-product (C08PGT70Y3X) | Mel Kassel <@U04D757LXEU> and Grant Smith <@U065STTMG6Q>. Add Andrew Warren <@U016X3W7HPV> (SEO) when the test changes page content that could affect rankings. |
| Organic launch or wrap-up for GGR | #ggr-product (C08BTRF6RTP) | Amanda Dvorak <@U0563G55P6D> |
| Paid launch or wrap-up | #paid-product (C08R111MHC3) | SO: Anna Credle <@U06CUKTFUTX> and Tyler Hockett <@U07K4RWT9NE>. NCOA: Thomas Rush <@U08TGHKRXQC> and Anna Credle. Fortune: Anna Credle and Elizabeth Whaley <@U075Q3K4JE7>. |
| Microsite tests (e.g. Medical Guardian) | #microsites | Anna Credle, Grant Smith and Thomas Rush |

- Wrap-ups go to #product-team and to the channel the launch was announced in. In the launch channel, reply in the launch post's thread: search that channel for the ticket link or test name to find it. If there's no launch post, post a new message.
- For a property that isn't listed, search Slack channels for "<property>-product" or ask the PM.
- People change, so always show the PM who you plan to tag and let them adjust it.

## 4. Write it

- Keep the team's voice: short, friendly and plain.
- Link the test name to the ticket: `[<short test name> test](<ticket link>)`.
- Description: one or two sentences on what the variation changes and why, based on the ticket's description and hypothesis.
- Pages: one per line, linked, with the domain and path as the text (no https:// or trailing slash), e.g. `[sleepopolis.com/best-mattress](https://sleepopolis.com/best-mattress/)`.
- Tag people as `<@USERID>`.
- Results: only use numbers from the ticket's Takeaway or from the PM. Say "at stat sig" only when they do. Never invent, round or fill in missing results.
- If the W, L, Inconclusive field and the Takeaway disagree, or the result is split (e.g. a win for HA and a loss for MAS), use the Takeaway's wording and point out the mismatch to the PM.

**QA request** (#product-team)

```
Hey Team,
The [<short test name> test](<ticket link>) is ready for QA

<One or two sentences: what the test changes and why>

For those QA'ing, screenshots of the original and variation are attached with the pages for QA in the ticket
```

**Launch, organic**

```
<tags> The [<short test name> test](<ticket link>) is now live! The test <what it changes and why>. I attached the two variations for reference.

Let me know if y'all need to make lineup changes for any of the following pages while this test is live:
[<domain/path>](<url>)
[<domain/path>](<url>)

Please let me know if you have any questions!
```

**Launch, paid** (#paid-product)

```
<tags> The [<short test name> test](<ticket link>) is now live on <property or page group>! <One or two sentences: what it changes and what we want to learn>. Screenshots of the original and variation are attached.

Let me know if you have any questions!
```

**Wrap-up** (#product-team and the launch channel)

```
Hey everyone! We ended the [<short test name> test](<ticket link>) as a <win / loss / inconclusive> with TR <+/-x%><" at stat sig" if it is>, CVR <+/-x%><" at stat sig" if it is>, and RPV <+/-x%>. <One or two sentences on what drove the result>. <Next steps>.

Please let me know if you have any questions! <tags>
```

**Standup line** (reply in today's standup thread in #product-team)

```
• <short test name> test is live
```

## 5. Screenshots

- Use the ticket's OG Screenshot (original) and Var. Screenshot (variation). If those are empty, use the screenshots in the ticket body.
- For a test with more than one variation, attach each one and say "the original and both variations" (or "all three variations").
- If there aren't any, tell the PM and leave "attached" out of the post until they add them.

## 6. Review, then draft or post

1. Show each draft in chat with its channel and tags, and ask for edits.
2. After the PM approves a message, save it as a Slack draft in that channel with `slack_send_message_draft` (the standup line and a launch-channel wrap-up as draft replies in their threads). Give them the channel link so they can drag in the screenshots and hit send. Slack allows one draft per channel; if one already exists, tell them.
3. If the PM asks you to post it with the screenshots instead, confirm the channel first, because this posts right away. Download the two screenshots from the ticket and upload each with `slack_get_file_upload_url`, a POST of the file bytes, then `slack_complete_file_upload` to that channel, with the message as the `initial_comment` on the first file. If the download or upload fails, fall back to the draft.
4. Never post anything without a clear yes for that specific message.

## 7. Before you finish

Remind the PM of the ticket updates for that stage, as listed in the playbook's Launch & Monitor and Close Out dropdowns:

- Launch: Status → Running, the Testing Period start date and the Results Link.
- Wrap-up: a green Complete status, W/L/Inconclusive, Takeaway, Next Steps, the Testing Period end date and the Results & Takeaways card.