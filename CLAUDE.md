# Twitter Bookmarks Monitor

An AI agent skill for Claude Code that monitors your Twitter/X bookmarks and emails you when something interesting shows up.

## How it works

- `/check-bookmarks` — opens Twitter bookmarks via steady-steady (Chrome CDP), scrapes new bookmarks, analyzes them, and creates a Gmail draft if anything is interesting.
- State is stored in `data/seen.json` (seen bookmark URLs) and `data/log.txt` (run log).
- Pass your interests as arguments: `/check-bookmarks I care about AI, developer tools, and startup fundraising`

## Requirements

- Chrome must be open and logged into x.com/Twitter
- Gmail MCP connection must be set up in Claude Code
- steady-steady skill must be available

## Scheduling

Use `/schedule` or `/loop` to run this periodically:
```
/loop 1h /check-bookmarks I care about AI and startups
```
