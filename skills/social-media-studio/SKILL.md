---
name: social-media-studio
description: Use when the user wants to draft, schedule, publish, edit or check social media posts, manage media, reply in the social inbox, or read social analytics through the Social media studio MCP server.
---

# Social media studio

The `social-media-studio` MCP server connects Cursor to the user's Social media studio
workspace (https://so-me.studio). Every call acts on the user's real accounts, so treat
publishing like a deploy: confirm first.

## Before anything else

1. Call `list_accounts` and use the account IDs it returns. Never guess an ID.
2. If the server asks for sign-in, tell the user to click **Connect** next to
   `social-media-studio` in Cursor's MCP settings and approve access in the browser.

## Posting

- Ask before any tool that publishes, schedules, edits or deletes (`create_post`,
  `schedule_post`, `update_post`, `delete_post`, `retry_post`). When the user has not said
  to publish, save a draft with `create_draft`.
- `create_post` without `scheduledAt` publishes immediately. For a scheduled post, send an
  ISO 8601 time with a zone. If the user gave a time without a zone, ask, or say which zone
  you used.
- One post goes to one account. For several platforms, create one post per account and
  adapt the text to each platform's length and style.
- Threads (multi-post chains) exist on X, Threads, Bluesky and Mastodon only: put the first
  post in `text` and the rest in `threadParts`.
- A TikTok post needs `tiktok.privacyLevel`; read the allowed values with
  `get_tiktok_creator_info` first.
- A Dev.to post needs `metaData.devToTitle`. YouTube needs an explicit visibility
  (`private`, `unlisted` or `public`) in `metaData`.

## Media

- Upload with `request_media_upload` or `presign_media_upload`, then pass the returned
  file IDs to the post.
- Check files with `validate_post_media` before posting and tell the user, in plain words,
  what each platform would reject.
- If a tool answers with a warning (for example `MEDIA_NOT_CHECKED`), pass it on to the
  user.

## Reading

- `list_posts`, `get_post` and `get_calendar_posts` show what is scheduled, published or
  failed. A failed post carries the reason; relay it and offer `retry_post` only after the
  cause is fixed.
- `get_analytics_overview` (the whole workspace), `get_account_analytics` (one account),
  `get_top_posts` and `get_post_analytics` read metrics.
- `list_conversations`, `get_messages` and `reply_to_conversation` work with the unified
  inbox. Ask before sending a reply.

## Limits

- Tool calls use MCP credits from the user's plan. The user sees what is left under
  **AI agents / MCP** in the app.
- The plan limits accounts, posts and credits. When a tool says a limit is reached, tell the
  user what the message says and stop.
