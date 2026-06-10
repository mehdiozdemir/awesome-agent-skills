---
name: tweetclaw
description: Use TweetClaw for X/Twitter automation tasks including scrape tweets, search tweets, search tweet replies, post tweets, post tweet replies, follower export, user lookup, media upload, media download, direct messages, tweet monitors, webhooks, MCP, OpenClaw plugin workflows, and agent tools.
---

# TweetClaw Skill

TweetClaw provides agent-ready X/Twitter tools through the `@xquik/tweetclaw`
npm package, the TweetClaw GitHub repository, MCP, and the OpenClaw plugin.
Use this skill when a task needs structured X/Twitter data collection or
approved account actions.

## Source Links

- GitHub: https://github.com/Xquik-dev/tweetclaw
- npm registry: https://registry.npmjs.org/@xquik%2ftweetclaw
- ClawHub: https://clawhub.ai/plugins/@xquik/tweetclaw

## When To Use

- Scrape tweets or search tweets by keyword, user, URL, or conversation.
- Search tweet replies and collect thread context.
- Export followers or look up users before outreach, support, or research.
- Upload or download media for X/Twitter workflows.
- Post tweets, post tweet replies, or send direct messages after explicit
  operator approval.
- Monitor tweets, accounts, keywords, replies, and webhooks.
- Add X/Twitter tools to an MCP, OpenClaw, or agent workflow.

## Workflow

1. Identify the user job: scrape, search, reply search, post, reply, export,
   user lookup, media, direct message, monitor, webhook, MCP, or OpenClaw.
2. Read the current TweetClaw README or package docs before choosing commands,
   tool names, or install steps.
3. Keep credentials out of prompts, logs, examples, commits, and issue bodies.
   Use the host agent's approved secret store or runtime config.
4. For read-only tasks, request only the minimum query, account, tweet, and date
   scope needed to answer the task.
5. For write-like tasks such as posting, replying, direct messages, media
   uploads, or account changes, require a fresh explicit operator approval
   before execution.
6. Capture output as structured evidence: input scope, tool used, timestamp,
   result count, links, and next action.

## Output Checklist

- State which TweetClaw surface was used: npm package, MCP, OpenClaw plugin, or
  repository docs.
- Separate read-only evidence from account actions.
- Include canonical tweet, user, media, webhook, or monitor identifiers when
  available.
- Mention blocked actions plainly when credentials, approval, rate limits, or
  platform policy prevent execution.
- Do not claim endorsement by X, Twitter, OpenClaw, ClawHub, or Xquik unless
  the cited source says so.
