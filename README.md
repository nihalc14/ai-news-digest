# AI News Digest

Automatically summarize newsletters from a Gmail label into a live sidebar digest and a scheduled email draft.

## Overview

This plugin gives you two ways to stay on top of your newsletters without having to open each one:

- **Live Digest** — a sidebar panel that fetches your newsletters on demand, groups them by sender, and generates a TL;DR for each source using AI.
- **Scheduled Digest** — a task that runs on your chosen schedule, summarizes new newsletters, and drops a clean email draft in your Gmail Drafts so it's waiting for you.

## Components

| Component | Name | Purpose |
|-----------|------|---------|
| Skill | `newsletter-digest` | Set up, view, or reconfigure the newsletter digest |

## Setup

1. Install the plugin in Cowork.
2. Make sure your Gmail account is connected (via the Gmail MCP connector).
3. Create a Gmail filter/label that routes your newsletters to a specific label.
4. Say: **"Set up my newsletter digest"** — Claude will walk you through configuration.

## Usage

| What to say | What happens |
|-------------|--------------|
| "Set up newsletter digest" | Configures label, schedule, and creates both the artifact and scheduled task |
| "Show my newsletter digest" | Opens the live digest sidebar panel |
| "Open my AI news digest" | Same as above |
| "Rebuild my newsletter digest" | Recreates the artifact (useful if it was lost) |
| "Reconfigure newsletter digest" | Change label, schedule, or email address |

## Configuration

During setup, you'll be asked for:

- **Gmail label** — the label where your newsletter filter sends emails (e.g. `Free Time AI News`)
- **Frequency** — how often to receive the email digest (daily, every 2 days, or weekly)
- **Time** — what time of day to receive it (default: 8 AM)
- **Email** — your Gmail address for receiving draft digests

## Requirements

- Gmail connected via the Gmail MCP connector in Cowork
