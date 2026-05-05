# Changelog

All notable changes to the Wink Routines prompts and playbook live here.

The version format is `YYYY-MM-DD` (date of release).

---

## 2026-05-05 — Initial public release

First public version. Both routines are production-tested in Wink Intelligence's own consulting workflow before publication.

**Included:**

- `CLIENT_PLAYBOOK.md` — 2-page setup guide covering both routines from pre-flight through verification
- `prompts/daily-brief-template.md` — universal Daily Brief prompt with 6 paste-in placeholders
- `prompts/weekly-catch-all-template.md` — universal Weekly Catch-All prompt with 6 paste-in placeholders

**Daily Brief features:**

- Pulls today's Google Calendar and last 24h of Gmail
- Filters newsletters, marketing, and bulk-sender noise
- Categorizes follow-up vs FYI with priority weighting on business lanes
- Cross-references calendar attendees with email senders
- Fans out to Calendar event (6:05–6:25 AM as the phone push), Gmail email, and Notion page

**Weekly Catch-All features:**

- Scans 14 days of inbound + outbound email
- Identifies four "slipped-through" signals (S1: you owe a reply · S2: direct question to you · S3: outgoing question awaiting reply · S4: lane-relevant inbound)
- Deduplicates by priority (S3 > S2 > S1 > S4)
- Tiers results: top 5 act-this-week, next 10 decide-on-Monday, count of remainder
- Fans out to Calendar event with 5-hour-prior reminder (the actual delivery moment), Gmail email, and Notion page
