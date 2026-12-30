# Dailymotion Video Search MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-dailymotion-video-search/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-dailymotion-video-search) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-dailymotion-video-search%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-dailymotion-video-search&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-dailymotion-video-search)](https://www.npmjs.com/package/@mambalabsdev/mcp-dailymotion-video-search) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-dailymotion-video-search)](https://www.npmjs.com/package/@mambalabsdev/mcp-dailymotion-video-search) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-dailymotion-video-search)](https://github.com/mambalabsdev/mcp-dailymotion-video-search/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-dailymotion-video-search) <a href="https://serverdex.io/server/com-mambabuilt-mcp-dailymotion-video-search?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Dailymotion Video Search: listed on Serverdex" width="123" height="40" loading="lazy"></a>
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mambalabsdev-mcp-dailymotion-video-search-38b152b2/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mambalabsdev-mcp-dailymotion-video-search-38b152b2)


An MCP server for the Mamba Labs Dailymotion Video Search actor on Apify. Dailymotion videos by keyword, channel, or URL, with views and channel data.

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Give search terms, channel names, or video URLs. The actor reads Dailymotion's public Data API and returns one row per video: title, description, views, likes, views per day, like rate, duration, publish date, channel, followers, category, tags, language, country, and links. Each search term is one search; Dailymotion returns at most 1,000 videos per search. Channels list their uploads, newest first by default.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-dailymotion-video-search": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-dailymotion-video-search"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `search_dailymotion_videos` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "Find the most viewed Dailymotion videos about cold email."
- "List the latest uploads from the Dailymotion channel bloomberg."
- "Get views and likes for these Dailymotion video URLs."

## Tool

`search_dailymotion_videos`. One tool. Example arguments:

```json
{
  "search_terms": [
    "cold email"
  ],
  "max_videos_per_search": 50
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `search_terms` | array | no | Keywords to search Dailymotion for, for example cold email or product demo. Each term is one search. One term per line. In Clay, put the column inside a one item list. |
| `channels` | array | no | Dailymotion channel names or channel URLs, for example bloomberg or https://www.dailymotion.com/bloomberg. Each channel lists its public uploads. |
| `video_urls` | array | no | Dailymotion video URLs or video IDs, for example https://www.dailymotion.com/video/x8j2k2k. Each returns that one video. |
| `sort` | string | no | relevance (default) for searches; recent lists the newest first; visited, visited-week, or visited-month lists the most viewed; trending; old lists the oldest first. Channels use recent when relevance is set. |
| `language` | string | no | Only videos in this language, as a two letter code such as en, fr, or es. Applies to searches. |
| `published_after` | string | no | Only videos published on or after this date, YYYY-MM-DD. |
| `published_before` | string | no | Only videos published before this date, YYYY-MM-DD. |
| `max_videos_per_search` | number | no | At most this many videos per search term, up to 1,000 (Dailymotion's limit per search). Default 100. |
| `max_videos_per_channel` | number | no | At most this many videos per channel, up to 10,000. Default 100. |
| `max_charge_usd` | string | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `video-row`, one video | $0.005 | $0.00475 | $0.0045 | $0.00425 |
| `apify-actor-start`, per run start | $0.004 | $0.004 | $0.004 | $0.004 |

Searches and channels with no video, unknown video IDs, repeats across queries, rate limits, API errors, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/dailymotion-video-search](https://apify.com/mambalabs/dailymotion-video-search)

## License

MIT. See [LICENSE](LICENSE).
