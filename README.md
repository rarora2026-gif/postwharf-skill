# PostWharf skill

An agent skill for publishing and scheduling social media posts with [PostWharf](https://postwharf.com): one post to **Instagram, TikTok, X, LinkedIn, YouTube, Facebook, Threads, Pinterest, Bluesky and Telegram**, fitted to each network's rules, checked before it is queued, and reported back with a delivery receipt from every network.

It works in Claude Code, Codex, OpenClaw, Hermes and any agent that reads `SKILL.md` files. The skill drives PostWharf's hosted MCP server (`https://mcp.postwharf.com/mcp`, OAuth sign-in, no key to paste) and falls back to the `wharf` CLI.

## Install

With the [skills](https://skills.sh) CLI, for any supported agent:

```bash
npx skills add rarora2026-gif/postwharf-skill
```

From ClawHub, for OpenClaw:

```bash
clawhub install postwharf
```

By hand, for Claude Code: copy `SKILL.md` to `~/.claude/skills/postwharf/SKILL.md`.

Then connect the MCP server once. In Claude Code:

```bash
claude mcp add --transport http postwharf https://mcp.postwharf.com/mcp
```

The first tool call opens the PostWharf sign-in page, where you pick the workspace (one workspace is one brand). Setup for other agents is in [SKILL.md](SKILL.md) and in the [MCP server's README](https://github.com/rarora2026-gif/postwharf-mcp).

## What it does

Ask in plain words: "post this launch video to TikTok, Instagram and YouTube tomorrow at 9", "schedule next week's posts from this list", "why did the LinkedIn post fail?". The skill tells the agent to:

1. read the brand, its time zone and its connected channels;
2. read each network's rules (text ceiling, how many pictures, which shapes it takes);
3. write a version per network, upload the media and write alt text;
4. check the post with `validate_post`, which publishes nothing;
5. show you the final post and wait for a clear yes;
6. publish or schedule it, then report each network on its own, with its link.

A post counts as published only when that network's delivery says so. When one fails, `explain_error` says why in plain words, and `retry_post` sends again only to the networks that did not take it.

## Requirements

A PostWharf account. Every account starts on the free plan: 20 posts a month to every network you connect, with no card. Paid plans start at $15 a month and are priced per brand, not per channel: https://postwharf.com/pricing

## Links

- Website: https://postwharf.com
- MCP server guide: https://postwharf.com/mcp
- Developer docs (REST API, MCP server and CLI): https://postwharf.com/developers
- Support: support@postwharf.com

## License

MIT
