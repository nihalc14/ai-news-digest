---
name: newsletter-digest
description: >
  This skill should be used when the user asks to "set up newsletter digest",
  "create AI news digest", "show my newsletter digest", "open newsletter digest",
  "view my AI news", "summarize my newsletters", "what's in my newsletters",
  "schedule newsletter summary", "configure newsletter digest", or "rebuild digest".
  Also triggers when the user wants to set up, view, refresh, or reconfigure a
  live newsletter summary from a Gmail label.
metadata:
  version: "0.1.0"
---

## Newsletter Digest Skill

Manage a live newsletter digest powered by Gmail. Two modes: **Setup** (first time or reconfigure) and **View** (open existing digest).

---

### Mode 1: Setup

Trigger: "set up", "create", "configure", "schedule", or "rebuild" the digest.

**Step 1 — Gather config** (use AskUserQuestion, skip if already known):
- Which Gmail label holds the newsletters? (default: `Free Time AI News`)
- How often should the scheduled digest email arrive? (every day / every 2 days / weekly)
- What time should it run? (default: 8 AM)
- What is the user's Gmail address?

**Step 2 — Create the live artifact**

Read the HTML template from `references/artifact-template.html` and substitute:
- `LABEL_QUERY_PLACEHOLDER` → Gmail-formatted label (spaces → hyphens, e.g. `Free-Time-AI-News`)
- `LABEL_DISPLAY_PLACEHOLDER` → human-readable label name (e.g. `Free Time AI News`)
- `DAYS_PLACEHOLDER` → number of days matching the chosen frequency (1, 2, or 7)

Create the artifact with id `newsletter-digest` using the substituted HTML.

**Step 3 — Create the scheduled task**

Use the frequency-to-cron mapping:
- Daily → `0 8 * * *`
- Every 2 days → `0 8 */2 * *`
- Weekly → `0 8 * * 1`

Use the scheduled task prompt template from `references/scheduled-task-prompt.md`, substituting label name, days, and user email.

**Step 4 — Confirm**

Tell the user:
- The live digest is in their sidebar (hit Reload to refresh)
- An email draft will appear in Gmail Drafts every N days
- They should click "Run now" on the scheduled task once to pre-approve Gmail access

---

### Mode 2: View / Refresh

Trigger: "show", "open", "view", or "refresh" the digest.

Tell the user to open the "newsletter-digest" artifact from the sidebar — it refreshes automatically on open. If the artifact doesn't exist yet, offer to run Setup.

---

### Gmail Label → Query Format

Convert label names to Gmail query format by replacing spaces with hyphens:
- `Free Time AI News` → `label:Free-Time-AI-News`
- `Tech Newsletters` → `label:Tech-Newsletters`

---

### Known Sender Display Names

When building or referencing digests, map these emails to friendly names:

| Email | Display Name |
|-------|-------------|
| dan@tldrnewsletter.com | TLDR Newsletter |
| thecode@mail.joinsuperhuman.ai | The Code · Superhuman |
| news@alphasignal.ai | Alpha Signal |
| ruben@substack.com | Ruben · Substack |
| claudecodefornoncoders@substack.com | Claude Code for Non-Coders |
| aiskilloftheweek@substack.com | AI Skill of the Week |
| newsletter@farnamstreetblog.com | Farnam Street |
| pminterviewprepclub@substack.com | PM Interview Prep Club |
| nextfinancial@substack.com | Next Financial |
| claudedesktop@substack.com | Claude Desktop |

For unknown senders, extract the local part of the email, replace `.` `_` `-` with spaces, and title-case it.
