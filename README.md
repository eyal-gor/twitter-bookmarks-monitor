# Twitter Bookmarks Monitor

A Claude Code skill that watches your Twitter/X bookmarks and emails you when something interesting pops up.

## Setup

1. Clone this repo
2. Make sure you have [Claude Code](https://claude.com/claude-code) installed
3. Have Chrome open and logged into x.com
4. Have Gmail MCP connected in Claude Code

## Usage

```bash
cd twitter-bookmarks-monitor

# One-off check
/check-bookmarks I'm interested in AI, startups, and programming

# Recurring check every hour
/loop 1h /check-bookmarks I'm interested in AI, startups, and programming

# Or schedule it
/schedule
```

The agent will:
1. Open your Twitter bookmarks in Chrome via CDP
2. Scrape new bookmarks you haven't seen before
3. Use AI to figure out which ones are actually interesting to you
4. Create a Gmail draft with a digest of the good stuff

## How it works

- **Browser**: Uses steady-steady (Chrome CDP) to read your bookmarks page — no API keys or tokens needed, just be logged in
- **Analysis**: Claude reads the new bookmarks and filters for what matches your interests
- **Email**: Creates a Gmail draft via the Gmail MCP integration
- **State**: Tracks seen bookmarks in `data/seen.json` so you only get notified once
