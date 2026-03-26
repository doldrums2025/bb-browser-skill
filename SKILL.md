---
name: bb-browser
version: 0.10.0
source: clawhub:yan5xu/bb-browser
forked_to: doldrums2025/bb-browser-skill
vetter_approved: 2026-03-27
risk_level: MEDIUM
verdict: SAFE
description: "bb-browser sites — The web as CLI. 36 platforms, 103 commands. One-liner structured data from any website using your login state via OpenClaw's built-in browser."
---

# bb-browser — The web as CLI

36 platforms, 103 commands. Structured data from any website using your login state.
All commands use `--openclaw` to run through OpenClaw's browser. No Chrome extension or daemon needed.

## Quick Start

```bash
# First time: pull community adapters
bb-browser site update

# See what's available
bb-browser site list

# Run any adapter via OpenClaw's browser
bb-browser site reddit/hot --openclaw
bb-browser site hackernews/top 5 --openclaw
bb-browser site v2ex/hot --openclaw
```

## IMPORTANT: Always use --openclaw

Every `bb-browser site` command MUST include `--openclaw` to use OpenClaw's browser:

```bash
# ✅ Correct
bb-browser site twitter/search "AI agent" --openclaw
bb-browser site zhihu/hot 10 --openclaw --json
bb-browser site xueqiu/hot-stock 5 --openclaw --jq '.items[] | {name, changePercent}'

# ❌ Wrong (requires separate Chrome extension)
bb-browser site twitter/search "AI agent"
```

## Key Platforms (X, Reddit, YouTube focus)

```bash
# X / Twitter
bb-browser site twitter/search "关键词" --openclaw
bb-browser site twitter/thread <tweet-url> --openclaw
bb-browser site twitter/user <username> --openclaw

# Reddit
bb-browser site reddit/hot --openclaw
bb-browser site reddit/thread <post-url> --openclaw
bb-browser site reddit/posts --openclaw

# YouTube
bb-browser site youtube/search "关键词" --openclaw
bb-browser site youtube/transcript VIDEO_ID --openclaw
bb-browser site youtube/comments VIDEO_ID --openclaw
bb-browser site youtube/feed --openclaw
```

## Data Extraction with --jq

```bash
# Filter specific fields
bb-browser site reddit/hot --openclaw --jq '.posts[] | {title, score}'
bb-browser site youtube/search "openclaw" --openclaw --jq '.[].title'
bb-browser site twitter/search "ecommerce" --openclaw --jq '.[].text'
```

## Login State

Adapters run inside OpenClaw's browser tabs. If a site requires login:

```bash
# Open site in OpenClaw's browser to log in manually
openclaw browser open https://twitter.com
openclaw browser open https://reddit.com
openclaw browser open https://youtube.com
# Complete login, then retry the command
```

## All 36 Platforms

| Category | Platforms |
|----------|-----------|
| Search | Google, Baidu, Bing, DuckDuckGo, Sogou WeChat |
| Social | Twitter/X, Reddit, Weibo, Xiaohongshu, Jike, LinkedIn, Hupu |
| News | BBC, Reuters, 36kr, Toutiao, Eastmoney |
| Dev | GitHub, StackOverflow, HackerNews, CSDN, cnblogs, V2EX, Dev.to, npm, PyPI, arXiv |
| Video | YouTube, Bilibili |
| Entertainment | Douban, IMDb, Genius, Qidian |
| Finance | Xueqiu, Eastmoney, Yahoo Finance |
| Jobs | BOSS Zhipin, LinkedIn |
| Knowledge | Wikipedia, Zhihu, Open Library |
| Shopping | SMZDM |
| Tools | Youdao, GSMArena, Product Hunt, Ctrip |

## Creating New Adapters

```bash
# Read the guide
bb-browser guide

# Or tell the agent: "turn notion.so into a bb-browser adapter"
# The agent will reverse-engineer the API, write the adapter, test it, and submit a PR.
```
