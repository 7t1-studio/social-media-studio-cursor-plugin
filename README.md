# Social media studio for Cursor

A [Cursor](https://cursor.com) plugin that connects Cursor's agent to
[Social media studio](https://so-me.studio), so you can draft, schedule and publish social
posts, manage media, reply from the unified inbox and read analytics without leaving your
editor.

The plugin adds two things:

- **MCP server** (`mcp.json`): Social media studio's hosted server,
  `https://api.so-me.studio/mcp/assistant` (Streamable HTTP, OAuth 2.1 with PKCE), with 79 tools for
  posts, drafts, media, approvals, analytics, the inbox and comments.
- **Skill** (`skills/social-media-studio/SKILL.md`): tells the agent how to use the tools
  safely: list accounts first, ask before publishing, check media before posting.

## Install

Install **Social media studio** from the Cursor Marketplace, or add this repository as a
plugin source.

Then open **Cursor Settings → MCP**, click **Connect** next to `social-media-studio`, and
approve access on the Social media studio page that opens in your browser. No API key is
needed.

### Use an API key instead

If you prefer an API key (`sk_live_...`, created under **Settings → API keys** in the app, on
a plan with API access), add the server to `~/.cursor/mcp.json` yourself:

```json
{
  "mcpServers": {
    "social-media-studio": {
      "url": "https://api.so-me.studio/mcp/assistant",
      "headers": { "X-API-Key": "sk_live_your_key" }
    }
  }
}
```

Keep the key out of any `mcp.json` you commit to a repository.

## What you need

- A Social media studio account on a paid plan; a new workspace can start with a 7-day trial.
  Tool calls use MCP credits from the plan.
- At least one social account connected in Social media studio.

## Example prompts

- "List my connected social accounts."
- "Turn the changelog in CHANGELOG.md into a LinkedIn post and save it as a draft."
- "Write a five-part X thread about this release and schedule it for tomorrow at 15:00 UTC."
- "Check whether demo.mp4 works as a TikTok and an Instagram Reel before I post it."
- "Which of last week's posts failed, and why?"
- "How did my Instagram account do over the last 30 days?"

## Platforms

Publishing: X, LinkedIn (profiles and Pages), Instagram, Facebook, TikTok, YouTube, Threads,
Pinterest, Bluesky, Mastodon, Google Business Profile, WordPress, Dev.to, Dribbble, Discord
and Slack. WhatsApp (template messages) and Telegram (inbox) connect too.

## Links

- Docs: https://docs.so-me.studio/mcp/overview
- Cursor setup guide: https://docs.so-me.studio/mcp/cursor
- Privacy: https://so-me.studio/privacy-policy
- Terms: https://so-me.studio/terms-and-conditions
- Support: support@so-me.studio

## License

MIT. See [LICENSE](LICENSE).
