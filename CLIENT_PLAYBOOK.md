# Wink Routines — Client Setup Playbook

Deploy Wink's email-intelligence routines to a new client's Claude account. The setup process is the same for every routine — only the prompt and schedule differ. ~15 minutes per routine from zero to verified test run.

## Routines available

| Routine | Cadence | Window | Outputs | Notification time |
|---|---|---|---|---|
| **Daily Brief** | Daily 6:00 AM local | last 24h | Calendar · Gmail · Notion | Calendar event 6:05 AM |
| **Weekly Catch-All** | Wed 3:00 PM local | last 14d | Calendar · Gmail · Notion | Calendar reminder 3:30 PM (5h prior to 8:30 PM event) |

Both routines share the same setup pattern (steps below) and the same Notion parent page ("Daily Briefs"). They differ only in the prompt template pasted into the routine config.

| Routine | Prompt template |
|---|---|
| Daily Brief | [`prompts/daily-brief-template.md`](prompts/daily-brief-template.md) |
| Weekly Catch-All | [`prompts/weekly-catch-all-template.md`](prompts/weekly-catch-all-template.md) |

## What you're deploying

Claude Code cloud Routines that scan the client's Gmail (and Calendar, for the Daily Brief) on a schedule, filter noise, prioritize follow-ups, and deliver results on three channels: a Google Calendar event with a phone push, a Gmail email, and a Notion page under "Daily Briefs." The routines run in Anthropic's cloud, so the client's machine doesn't have to be on.

## Pre-flight — client needs these accounts

- **Google account** (Gmail + Calendar connectors)
- **Notion workspace** (any plan)
- **GitHub account** (free, 90 seconds at [github.com/join](https://github.com/join) — used purely as identity for the Claude GitHub App)
- **Claude account with Code access**

## Capture these 6 per-client values before starting

Everything else in the prompt is universal.

| Variable | Daily Brief example | Weekly Catch-All example |
|---|---|---|
| `CLIENT_NAME` | Jane Doe | Jane Doe |
| `CLIENT_EMAIL` | jane@example.com | jane@example.com |
| `TIMEZONE` | America/New_York | America/New_York |
| `BUSINESS_LANES` | nonprofit fundraising, board communications, grant writing | nonprofit fundraising, board communications, grant writing |
| `CALENDAR_START_TIME` | 6:05 AM | 8:30 PM |
| `CALENDAR_END_TIME` | 6:25 AM | 8:55 PM |

Schedule (Daily Brief: 6:00 AM local · Weekly Catch-All: Wed 3:00 PM local) is set in the routine trigger, not in the prompt.

---

## Setup steps

### 1. Notion parent page (1 min)
In their Notion workspace, create a page titled exactly **Daily Briefs** with a ☀️ icon. Empty page is fine — the routine fills it.

### 2. Empty GitHub repo (2 min)
- [github.com/new](https://github.com/new)
- Name: `daily-brief-routine`
- Visibility: **Private**
- Initialize: check **Add a README** (so it has a default branch — required by routines)
- Click **Create**

### 3. Claude GitHub App access (1 min)
- [github.com/apps/claude](https://github.com/apps/claude) → Install
- Choose **Only select repositories** → pick `daily-brief-routine`
- Save

### 4. Create the routine (3 min)
- [claude.ai/code/routines](https://claude.ai/code/routines) → **New routine** → **Remote**
- **Name:** `daily-brief` *or* `weekly-catch-all`
- **Repository:** `daily-brief-routine` (one repo can host both routines — they don't conflict)
- **Cloud Environment:** default
- **Trigger:**
  - Daily Brief → Scheduled · Daily · **6:00 AM** · Timezone: client's local
  - Weekly Catch-All → Scheduled · Weekly · **Wednesday 3:00 PM** · Timezone: client's local
- **Connectors:** Gmail · Google Calendar · Notion
- **Allow unrestricted branch pushes:** Off
- **Model:** Claude Sonnet 4.5 (switch to Haiku 4.5 after 1 week of stable runs)

### 5. Paste the prompt (2 min)
Open the prompt template for whichever routine you're setting up:
- Daily Brief → [`prompts/daily-brief-template.md`](prompts/daily-brief-template.md) — 6 placeholders
- Weekly Catch-All → [`prompts/weekly-catch-all-template.md`](prompts/weekly-catch-all-template.md) — 6 placeholders

Find/replace each placeholder with the client's values. Paste the result into the routine's **Prompt / Instructions** field. Save.

### 6. Authenticate connectors (3 min)
On the routine page, each connector shows **Authenticate** until signed in. One click per connector:
- Gmail → Google sign-in
- Google Calendar → typically inherits the Google session
- Notion → Notion sign-in, grant workspace access

### 7. Test run (3 min)
Click **Run now**. Wait 1–3 minutes. Verify all three outputs landed for whichever routine you're testing:

**Daily Brief checks:**
- ✅ Calendar event `☀️ Morning Briefing` for today (window per the client's `CALENDAR_START_TIME` / `CALENDAR_END_TIME`)
- ✅ Email at `CLIENT_EMAIL` with the brief
- ✅ New `Daily Brief — YYYY-MM-DD` page under "Daily Briefs" in Notion
- ✅ Summary shows real numbers (`X need attention, Y filtered out`)

**Weekly Catch-All checks:**
- ✅ Calendar event `📬 Weekly Catch-All` for today (window per the client's `CALENDAR_START_TIME` / `CALENDAR_END_TIME`)
- ✅ Calendar event has a **5-hour-prior reminder** set (so the actual notification fires earlier in the day)
- ✅ Email at `CLIENT_EMAIL` with the catch-all
- ✅ New `Weekly Catch-All — YYYY-MM-DD` page under "Daily Briefs" in Notion (same parent as daily briefs — title pattern distinguishes them)
- ✅ Tiered output (Tier 1 / Tier 2 / Tier 3) is present

If anything is missing, open the run session URL from the routine page and read the log — most failures are connector auth.

### 8. Tomorrow / next-cycle verification
Have the client close their laptop and trust the schedule. The routine fires at the configured time regardless of machine state.
- Daily Brief → tomorrow at 6:05 AM local, calendar event buzzes
- Weekly Catch-All → next Wednesday at 3:30 PM local, calendar reminder buzzes (5h before the 8:30 PM event)

If either notification arrives without their machine on, the autonomous deployment is real.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Repo doesn't appear in routine repo dropdown | GitHub App access not granted to that repo — redo step 3. Also try installing/authorizing from inside the Claude routine creation flow rather than github.com directly, so the link to the client's Claude account is established. |
| Connector auth error mid-run | Re-authenticate at [claude.ai/code/connectors](https://claude.ai/code/connectors) |
| Notion page not created | Confirm "Daily Briefs" page exists in Notion (exact title) |
| Wrong timezone in calendar event | Check `TIMEZONE` value in the pasted prompt matches client's actual TZ |
| Brief feels generic / misses real follow-ups | Refine `BUSINESS_LANES` — make it more specific to their work |
| Routine fires, no outputs | Open the run session log — look for tool-call errors |
| Brief manufactures urgency on quiet days | Re-check the "do not manufacture urgency" line is still in the prompt; consider Sonnet over Haiku |
| Weekly Catch-All calendar event has no 5-hour reminder | Connector may use a parameter name like `overrideReminders` instead of `reminders.overrides` — both shapes are documented in the prompt; if neither is accepted, fall back to setting Google Calendar's default notification to 300 minutes for that calendar |
| Weekly Catch-All surfaces too many or too few threads | Adjust the `100-thread cap` and tier sizes (5/10) in the prompt's per-client overrides section |
| `notion-create-pages` errors with "expected array" | The `pages` parameter must be a JSON array of one object — never a plain string. The corrected shape is documented inline in step 9c of the Weekly Catch-All template. |

## Iteration after deploy

- The client can edit the routine prompt anytime in the Claude dashboard. Encourage it — small tweaks compound.
- Check in mid-week of week 1. Most prompts need one small refinement after the client sees real outputs.
- For substantive changes (new sections, weekly digest variant, tone shifts), pair-edit with them.
- When you improve the universal template in this repo, manually push the change into each client's prompt — there's no auto-broadcast in this lightweight architecture (by design).

## Offboarding (when an engagement ends)

- Client retains everything: their repo, their routine, their prompt, their Notion archive.
- They can keep using it as-is forever. No dependency on you.
- If they want to deactivate, they delete the routine from the Claude dashboard.
