# StreamMind — Streaming Agent #6: Win-Back Campaign Builder

**Part of the [StreamMind](https://github.com/shreya-patel-PM) AI Product Builder portfolio — 21 agents across streaming, PM automation, and pharma.**

## What it does

When a subscriber cancels, the agent reads the cancellation reason and their viewing history, then generates a 3-email win-back sequence tailored to that specific cancellation type. Each email serves a distinct purpose across a 30/60/90-day arc. The sequence is pushed into Mailchimp with merge fields and tags, ready to trigger automatically.

The goal: stop running the same win-back sequence for every churn type. A "too expensive" cancellation deserves a different sequence than a "not enough content" cancellation.

## Architecture
Scheduler

→ Airtable Search (Cancellations where Winback Status = empty)

→ Iterator (one cancellation at a time)

→ Set Variable (system_prompt — lifecycle strategist + 9 rules)

→ Set Variable (user_message — subscriber details + viewing history)

→ Create JSON (Anthropic API body with assistant prefill)

→ HTTP Claude API

→ Set Variable (prepend { to response)

→ Parse JSON

→ Airtable Update (log strategy + 6 email fields + set Winback Status)

→ Mailchimp Add/Update Subscriber (email + merge fields + cancellation tag)

**Stack:** Make.com · Airtable · Claude API (Sonnet 4.5) · Mailchimp

## The 30/60/90 email arc

| Day | Purpose | Rule |
|---|---|---|
| 30 | Acknowledge & re-engage softly | Reference cancellation reason. No discount. No sales pressure. |
| 60 | Surface new content matched to viewing history | Name specific titles from their watch history. Still no discount. |
| 90 | Make a specific offer if appropriate | Discount or plan change allowed here only — and only for price/content reasons, never for life_circumstance. |

## Cancellation-type strategies

6 cancellation types, each producing a meaningfully different email sequence:

| Type | Strategy | Email 3 offer? |
|---|---|---|
| too_expensive | Lead with value validation, then content, then downgrade option | Yes — plan downgrade or discount |
| not_enough_content | Acknowledge gap, surface new titles matching taste, then free trial | Yes — free week to explore new catalog |
| life_circumstance | Warm, no-pressure tone throughout — "we'll be here when you're ready" | No — never offer discounts |
| frustrated_with_bugs | Acknowledge frustration specifically (not generic apology), show what's fixed | Yes — free month as good-faith gesture |
| switched_competitor | No defensiveness, highlight exclusive content they can't get elsewhere | Yes — competitive offer |
| other | Ask for feedback, build curiosity with personalized recs, soft re-engagement | Conditional |

## Prompt design

System prompt enforces 9 rules:

1. Each email serves a distinct purpose (acknowledge → content → offer)
2. No discount in emails 1-2 — too early signals desperation
3. Cancellation reason referenced in Email 1 only — acknowledge once, then move on
4. Specific title names from viewing history in Email 2 — no generic "great content" language
5. Life_circumstance gets no discounts at any stage
6. Frustrated_with_bugs gets specific acknowledgment, not generic apology
7. Switched_competitor Email 2 highlights platform exclusives
8. Subject lines must be conversational — no ALL CAPS, no "We miss you!" patterns
9. No markdown formatting in email bodies — plain text only for Mailchimp compatibility

## Key design decisions

### Flat schema over arrays (again)
Claude originally returned an `emails[]` array with 3 objects. Make's chip picker can't address specific array positions. Flattened to 12 individual fields: `email_1_subject`, `email_1_body`, `email_1_cta`, `email_2_subject`, etc. Same lesson from Streaming #2 — flat schemas, every time.

### Assistant prefill to prevent JSON fencing
Claude wraps JSON in markdown fences despite explicit prompt instructions. Fixed with the assistant prefill trick: pre-fill the assistant response with `{`, then prepend `{` to the response in a Set Variable. Parse JSON receives clean JSON every time. More reliable than replace() or regex approaches.

### Mailchimp merge fields as content storage
Instead of creating Mailchimp campaigns via API (complex, fiddly), we store the AI-generated email content in merge fields per subscriber. Mailchimp journeys then reference these merge fields in their templates. Simpler architecture, same outcome.

### Winback Status reprocessing guard
Same pattern as every StreamMind agent. Once a cancellation is processed, Winback Status = "Sequence Created" excludes it from the next run.

## Seed data

6 cancellations across all cancellation types:

| Subscriber | Reason | Plan | Months | Key viewing |
|---|---|---|---|---|
| Maya Chen | too_expensive | Premium | 14 | Light Between Tides, Last Call at Neon City, Border Town |
| Jordan Rivera | not_enough_content | Standard | 4 | Crumbs, Pixel Dreams, The Quiet Hours |
| Sam Okafor | life_circumstance | Family | 22 | Pixel Dreams, Crumbs, The Ironworks |
| Priya Malhotra | frustrated_with_bugs | Standard | 9 | Last Call at Neon City, Neon Alley, Street Pharmacist |
| Alex Tanaka | switched_competitor | Premium | 7 | Light Between Tides, The Ironworks, Offside |
| Dana Kowalski | other | Basic | 2 | Neon Alley, The Quiet Hours, Crumbs |

## Problems solved during build

| Problem | Solution |
|---|---|
| Claude wraps JSON in markdown fences despite prompt instruction | Assistant prefill trick: pre-fill response with {, prepend { in Set Variable |
| Make can't address array positions in chip picker | Flat schema: 12 named fields instead of emails[] array |
| Bold markdown (**) in email bodies breaks JSON parsing | Rule 9: no markdown in email bodies, plain text only |
| Mailchimp expects email type not text | Changed Airtable Email column from Email type to Single line text |
| Mailchimp Tags expects array not string | Used Add Item in Tags field, mapped cancellation type inside the array item |
| replace() and regex approaches unreliable for fence stripping | Abandoned in favor of assistant prefill — deterministic, no string manipulation |

## What "shipped" looks like

- [x] 6 cancellations seeded across all cancellation types
- [x] Claude generates meaningfully different strategies per type — not just paraphrased
- [x] No discounts in emails 1-2 for any cancellation type
- [x] Life_circumstance sequence has no discount at any stage
- [x] Specific titles referenced from viewing history in Email 2
- [x] Airtable audit log captures strategy reasoning + all email content
- [x] Mailchimp audience populated with 6 subscribers, tagged by cancellation type, merge fields filled
- [x] Winback Status prevents reprocessing on subsequent runs

## Related agents

- [Streaming #1 — Content Tagger](https://github.com/shreya-patel-PM/streammind-streaming1-content-tagger) — catalog tagging with controlled vocabulary
- [Streaming #2 — Copy Generator](https://github.com/shreya-patel-PM/streammind-streaming2-copy-generator) — marketing copy variants from title briefs
- [Streaming #9 — Licensing Monitor](https://github.com/shreya-patel-PM/streammind-streaming9-licensing-monitor) — renewal briefs with Gmail digest
- [PM #3 — PRD Studio](https://github.com/shreya-patel-PM/PRD-Generator-form) — PRD generator with AI Feature toggle

## License

MIT
