![Banner](https://raw.githubusercontent.com/ktmcp-cli/apiz/main/banner.svg)

> "Six months ago, everyone was talking about MCPs. And I was like, screw MCPs. Every MCP would be better as a CLI."
>
> — [Peter Steinberger](https://twitter.com/steipete), Founder of OpenClaw
> [Watch on YouTube (~2:39:00)](https://www.youtube.com/@lexfridman) | [Lex Fridman Podcast #491](https://lexfridman.com/peter-steinberger/)

# eBay Finances CLI

> **⚠️ Unofficial CLI** - Not officially sponsored or affiliated with eBay Finances.

Production-ready CLI for eBay Finances API - retrieve seller payouts and monetary transaction details.

## Features

- *Seller Payouts* — Access payout information
- *Transactions* — View transaction details
- *Financial Reports* — Generate financial reports
- *Payout History* — Track historical payouts
- *JSON output* — All commands support --json for scripting

## Installation

```bash
npm install -g @ktmcp-cli/apiz
```

## Quick Start

```bash
# Configure API key
apiz config set --api-key YOUR_API_KEY

# Show configuration
apiz config show

# Get info
apiz info

# List resources
apiz list

# Get a specific resource
apiz get <id>
```

## Commands

### Config

```bash
apiz config set --api-key <key>
apiz config set --base-url <url>
apiz config show
```

### Info

```bash
apiz info
apiz info --json
```

### Resources

```bash
apiz list
apiz list --json
apiz get <id>
apiz get <id> --json
```

## JSON Output

All commands support `--json` for structured output:

```bash
apiz list --json | jq '.'
apiz info --json | jq '.version'
```

## Why CLI > MCP?

No server to run. No protocol overhead. Just install and go.

- *Simpler* — Just a binary you call directly
- *Composable* — Pipe to `jq`, `grep`, `awk`
- *Scriptable* — Works in cron jobs, CI/CD, shell scripts

## License

MIT — Part of the [Kill The MCP](https://killthemcp.com) project.


---

## Support KTMCP

If you find this CLI useful, we'd greatly appreciate your support! Share your experience on:
- Reddit
- Twitter/X
- Hacker News

**Incentive:** Users who can demonstrate that their support/advocacy helped advance KTMCP will have their feature requests and issues prioritized.

Just be mindful - these are real accounts and real communities. Authentic mentions and genuine recommendations go a long way!

## Support This Project

If you find this CLI useful, we'd appreciate support across Reddit, Twitter, Hacker News, or Moltbook. Please be mindful - these are real community accounts. Contributors who can demonstrate their support helped advance KTMCP will have their PRs and feature requests prioritized.
