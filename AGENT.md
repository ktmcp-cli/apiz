# AGENT.md — eBay Finances CLI for AI Agents

This document explains how to use the eBay Finances CLI as an AI agent.

## Overview

The `apiz` CLI provides command-line access to the eBay Finances API.

## Prerequisites

```bash
apiz config set --api-key <key>
```

## All Commands

### Config

```bash
apiz config set --api-key <key>
apiz config set --base-url <url>
apiz config show
```

### Info

```bash
apiz info              # Get API information
apiz info --json       # JSON output
```

### Resources

```bash
apiz list              # List all resources
apiz list --json       # JSON output
apiz get <id>          # Get specific resource
apiz get <id> --json
```

## Tips for Agents

1. Always use `--json` when parsing results programmatically
2. Check configuration with `apiz config show` before making API calls
3. Use `apiz list --json` to get structured data for parsing
4. The API requires an API key - ensure it's configured before use
