---
name: mortgage-social-media
description: "Social media skills for mortgage loan officers and mortgage brokers: a monthly content calendar, posts with a Reg Z trigger-term, APR, NMLS ID and Equal Housing check, and the Thursday Rate Desk that turns this week's Freddie Mac PMMS rate into checked posts and a rate card. Business memory, drafts in Publora, never published without your yes."
license: MIT
---

# Mortgage Social Media Skills

A bundle of 3 skills for mortgage loan officers and mortgage brokers: what to post and when, posts
written in your voice with the Reg Z and NMLS check, a data card for the
picture, and drafts in Publora. One signature move: Thursday Rate Desk.

## When to use this bundle

- **A month of posts, or first-time setup** -> `mortgage-content-planner`
- **One post, a caption, or checking a draft** -> `mortgage-post-writer`
- **This week's rate post (Thursday, Freddie Mac PMMS), the yearly loan-limit post** -> `mortgage-rate-desk`

## Core pattern

1. **Memory first.** `./mortgage-memory/`: profile, voice, rules, facts, ideas,
   lessons, consent (`references/memory.md`).
2. **Facts from sources.** Every number comes from a fetched feed or from
   memory (`references/sources.md`, `lib/provenance.py`).
3. **The check, every time.** Reg Z and NMLS plus the common rules,
   shown with every fix (`references/compliance.md`, `references/precedence.md`).
4. **A draft, not a post.** Publora draft with the card attached; scheduling
   only after a yes to a read-back (`references/publishing.md`).

## Keys

API keys are optional and live in environment variables or `.env`. No skill here
asks for a key in the chat, repeats one or writes one into a file.

## Shared references

- `references/sources.md`, `references/calendar.md`, `references/post-ideas.md`
- `references/compliance.md`, `references/compliance-common.md`, `references/compliance-rules.json`
- `references/memory.md`, `references/publishing.md`, `references/images.md`, `references/autopilot.md`
- `references/voice-rules.md`, `references/precedence.md`, `references/untrusted-content.md`

## Voice rules

No em dashes. Specific numbers from the source beat adjectives. The owner's
own lines first. Full list: `references/voice-rules.md`.

Not legal advice; the owner is responsible for what they publish.
