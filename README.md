# posttab-mcp

**Local-first, browser-native social media publishing MCP server for AI agents.**

PostTab gives your AI agent (Claude Code, Claude Desktop, Cursor, Windsurf, and other MCP clients) real browser tabs to draft, schedule, and track posts across **X, LinkedIn, Substack, Reddit, Medium, Threads, Bluesky, YouTube Shorts, TikTok, Instagram, and Facebook** — with **zero social media API keys**.

[Website](https://posttab.app) · [MCP Docs](https://posttab.app/mcp) · [Agent Skill](https://posttab.app/skill) · [Chrome Web Store](https://chromewebstore.google.com/detail/ojocbpdkpjdgldocigehjodijopkifba) · [npm](https://www.npmjs.com/package/posttab-mcp) · [Pricing](https://posttab.app/pricing)

---

## How It Works

`posttab-mcp` runs locally over MCP stdio and bridges to the **PostTab Chrome extension** over loopback WebSocket (`127.0.0.1`). The extension opens each platform's composer in your own signed-in Chrome tabs and pre-fills your content, images, or video. By default it operates in **draft mode** so you review and click Post yourself.

```text
AI Agent ──MCP stdio──▶ posttab-mcp ──ws://127.0.0.1:19428──▶ PostTab Extension ──▶ Composer Tabs
                             │                                         │
                             └──── ~/.posttab/posttab.db (SQLite) ◀────┴── Published URLs & Metrics
```

- **Draft-first by default:** Composer tabs are pre-filled for human review; nothing is published unless you click Post (or explicitly pass `mode: "auto_publish"`).
- **Zero API keys:** Uses your existing logged-in browser sessions.
- **Local SQLite ledger:** Tracks drafts, scheduled posts, published URLs, campaigns, and engagement metrics at `~/.posttab/posttab.db`.
- **Multi-client ready:** Run multiple MCP clients at once (e.g., Claude Code + Cursor). The first `posttab-mcp` process becomes the local bridge hub and others relay through it automatically.

---

## Prerequisites

- **Node.js 22.13 or later** (uses Node's built-in `node:sqlite`; check with `node -v`)
- **Chrome or Edge 116+** with the [PostTab Chrome extension](https://chromewebstore.google.com/detail/ojocbpdkpjdgldocigehjodijopkifba) installed

---

## Quick Start

### 1. Install the Chrome Extension

1. Install [PostTab from the Chrome Web Store](https://chromewebstore.google.com/detail/ojocbpdkpjdgldocigehjodijopkifba).
2. In that same Chrome profile, sign in to the platforms you want to publish to (X, LinkedIn, Substack, Reddit, Medium, Threads, Bluesky, YouTube, TikTok, Instagram, Facebook).

### 2. Add `posttab-mcp` to Your MCP Client

#### Claude Code

```bash
claude mcp add posttab -- npx -y posttab-mcp
```

#### Claude Desktop, Cursor, Windsurf, and other JSON-configured clients

```json
{
  "mcpServers": {
    "posttab": {
      "command": "npx",
      "args": ["-y", "posttab-mcp"]
    }
  }
}
```

Where to put the config:

- **Claude Desktop:** Settings → Developer → Edit Config (`~/Library/Application Support/Claude/claude_desktop_config.json` on macOS, `%APPDATA%\Claude\claude_desktop_config.json` on Windows), then restart Claude Desktop.
- **Cursor:** `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project), then enable `posttab` under Settings → MCP.
- **Windsurf:** `~/.codeium/windsurf/mcp_config.json` (or Settings → Cascade → MCP servers → View raw config), then refresh the server list.

### 3. Verify the Connection

Ask your AI agent:

> "Call PostTab `list_platforms`."

You should see `extensionConnected: true`, your active plan, and the platforms you're signed in to. Clicking the PostTab toolbar icon in Chrome should also show **MCP Connected**.

### 4. Activate Pro (Optional)

If you have a Pro or Lifetime license (`pt_live_...`), click the PostTab toolbar icon → **Settings & MCP** → paste your license key into **PostTab Pro License Key** → **Save & Verify**.

---

## Supported Platforms

Pass these platform IDs in `platforms`:

| ID | Platform | Content Kinds | Scheduling | Metrics Readback |
| --- | --- | --- | --- | --- |
| `x` | X (Twitter) | `post`, `article`, `video` | Native (Pro) / Local queue | Yes |
| `linkedin` | LinkedIn | `post`, `article`, `video` | Native (Pro) / Local queue | Yes |
| `reddit` | Reddit | `post` | Local queue | Yes |
| `substack` | Substack | `post`, `article` | Native (Pro) / Local queue | Yes |
| `medium` | Medium | `article` | Local queue | Yes |
| `threads` | Threads | `post` | Local queue | Yes |
| `bluesky` | Bluesky | `post` | Local queue | Yes |
| `youtube` | YouTube Shorts | `video` | Native (Pro) / Local queue | Yes |
| `tiktok` | TikTok | `video` | Native (Pro) / Local queue | Yes |
| `instagram` | Instagram | `post`, `video` | Local queue | Yes |
| `facebook` | Facebook | `post`, `video` | Local queue | Yes |

---

## MCP Tools

| Tool | Description |
| --- | --- |
| `list_platforms` | Check extension connection, active plan/features, signed-in browser accounts, and platform capabilities. |
| `publish_post` | Draft, schedule, or publish a short social post (`text`, optional `title`, `subreddit`, up to 4 `images`, `scheduleAt`, `campaignId`, `mode`). |
| `publish_article` | Draft, schedule, or publish a long-form Markdown article (`title`, `markdown`, optional `subtitle`, `coverImage`, up to 5 `tags`, `canonicalUrl`, `sourcePath`, `scheduleAt`, `campaignId`, `mode`). |
| `publish_video` | Upload and pre-fill a short video (`video`, `title`, optional `description`, up to 10 `tags`, `coverImage`, `scheduleAt`, `campaignId`, `mode`). |
| `extract_article` | Open a URL in your browser (using your existing sessions) and return clean Markdown, title, and image URLs *(Pro)*. |
| `list_posts` | Query the local SQLite ledger by `status`, `platform`, `campaignId`, `fromDate`/`toDate`, or `search`. Works offline. |
| `manage_schedule` | Plan multi-day campaigns without opening tabs (`upsert`), `reschedule`, `cancel`, or open composer tabs when ready (`push_to_tabs`). |
| `update_post_record` | Manually update a delivery's `status`, `publishedUrl`, `publishedAt`, `scheduledFor`, or `notes` in the ledger. |
| `get_post_metrics` | Read views, likes, replies, reposts, and bookmarks from the ledger with top performers. Set `refresh: true` *(Pro)* to re-read up to 10 live posts in a background tab (15-min cooldown per platform). |
| `export_ledger` | Export the publishing ledger as `markdown` or `json` to a local file. |

### Publishing Modes & Scheduling

- **`mode: "draft"` (default):** Pre-fills the platform composer so you review and click Post/Schedule yourself.
- **`mode: "auto_publish"`:** Also clicks Post/Schedule. Only use when explicitly desired.
- **`scheduleAt`:** Future ISO 8601 timestamp with timezone offset (e.g. `2027-01-05T09:00:00-05:00` or `2027-01-05T14:00:00Z`). On Pro, platforms with native scheduling get their schedule picker pre-filled; other platforms (and Free plans) are queued locally and the extension notifies you when they are due.

### Media Inputs

Media attachments (`images`, `coverImage`, `video`) take `{ "source": "<path or https URL>", "altText?": "..." }`:

- **Local files:** absolute paths, `~/...`, or paths relative to the agent's working directory (**max 50 MB**).
- **Remote URLs:** `https://` URLs (**max 20 MB**).

### Delivery Statuses

Each platform in a post is tracked as a delivery:

`queued` → `draft_ready` → `scheduled` / `published` (plus `login_required`, `failed`, `canceled`).

---

## Example Prompts

- **Plan a launch week:**
  > "Read `CHANGELOG.md` and plan a 5-day launch campaign called 'v2 launch' with PostTab: one X post and one LinkedIn post per day at 9:00 New York time, plus a Substack article on day 3. Use `manage_schedule` (`upsert`) first and show me the plan before pushing anything to tabs."
- **Repurpose a blog post:**
  > "Turn `docs/blog/local-first.md` into an X Article and a Medium article with `publish_article` in draft mode, keeping the canonical URL. Then draft 3 short posts for X, Threads, and Bluesky linking to it."
- **Learn from what performed well:**
  > "Call `get_post_metrics` for the last 14 days sorted by replies. Tell me which hooks worked best, check `list_posts` for what's already scheduled, and queue 3 follow-up posts for next week."

---

## Configuration (Optional)

Environment variables supported by `posttab-mcp`:

| Variable | Default | Purpose |
| --- | --- | --- |
| `POSTTAB_BRIDGE_PORT` | `19428` | Loopback WebSocket port. Must match the port set in the extension's **Settings & MCP** tab. |
| `POSTTAB_BRIDGE_TOKEN` | *(unset)* | Optional shared secret. Set the same token in the extension's **Settings & MCP** tab. |
| `POSTTAB_DB_PATH` | `~/.posttab/posttab.db` | Custom path for the local SQLite ledger. |
| `POSTTAB_CONNECT_WAIT_MS` | `12000` | How long a tool call waits for the extension to connect before falling back to `queued`. |

Example with Claude Code:

```bash
claude mcp add posttab \
  -e POSTTAB_BRIDGE_PORT=19428 \
  -e POSTTAB_BRIDGE_TOKEN=choose-a-long-random-string \
  -- npx -y posttab-mcp
```

Example in JSON config:

```json
{
  "mcpServers": {
    "posttab": {
      "command": "npx",
      "args": ["-y", "posttab-mcp"],
      "env": {
        "POSTTAB_BRIDGE_PORT": "19428",
        "POSTTAB_BRIDGE_TOKEN": "choose-a-long-random-string",
        "POSTTAB_DB_PATH": "/Users/you/.posttab/posttab.db"
      }
    }
  }
}
```

---

## Free vs. Pro

| Feature | Free | Pro |
| --- | --- | --- |
| Publishing to all 11 platforms | Unlimited | Unlimited |
| Daily publish runs & platforms per batch | Unlimited | Unlimited |
| Threads, per-platform variants & first comments | ✓ | ✓ |
| Standalone Compose, Live Preview & Preflight | ✓ | ✓ |
| Social Search & Engage (`search_posts`, `read_thread`, comments, replies) | — | ✓ |
| Analytics & metrics readback (refresh, passive capture, trends) | — | ✓ |
| Content Management (scheduling, Brand Voice, Swipe File, history import, `extract_article`, visual cards, export) | — | ✓ |
| Publishing ledger history | 7 days | Unlimited |

See [posttab.app/pricing](https://posttab.app/pricing) for details.

---

## Privacy & Security

- **Localhost only:** The WebSocket bridge binds exclusively to `127.0.0.1`, rejects web origins, and only accepts the PostTab extension.
- **Data stays local:** Drafts, post content, media, and metrics stay on your machine in `~/.posttab/posttab.db`.
- **No credential collection:** PostTab never reads or transmits your cookies, passwords, or session tokens. The only network request to `posttab.app` is license key verification from the extension.

---

## Troubleshooting

- **`EXTENSION_OFFLINE` / "Extension not connected":** Ensure Chrome is running with the PostTab extension enabled, open the extension toolbar popup/Workspace, and check that it says **MCP Connected** (click **Reconnect** if needed). Queued posts can be opened later with `manage_schedule` (`action: "push_to_tabs"`).
- **Port in use:** If another program uses port `19428`, set `POSTTAB_BRIDGE_PORT` in your MCP config and update the port in the extension's **Settings & MCP** tab.
- **`login_required`:** Sign in to that platform in the same Chrome profile and retry (or call `manage_schedule` with `push_to_tabs`).
- **`PLAN_REQUIRED` / `QUOTA_EXCEEDED`:** You reached a Free plan limit or invoked a Pro-only feature. The post remains safely queued in your local ledger.

Need help? Check the [MCP docs](https://posttab.app/mcp), [Agent Skill guide](https://posttab.app/skill), or email [support@posttab.app](mailto:support@posttab.app).

---

## License

Proprietary. © PostTab ([posttab.app](https://posttab.app)).
