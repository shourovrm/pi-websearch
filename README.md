# pi-websearch

Web search via [Brave Search API](https://brave.com/search/api/) for pi.

Registers the `web_search` tool — use one search per call from a query string, exact phrases, exclusions, and optional site restriction.

## Setup

Requires a Brave Search API key. Add it to `~/.pi/agent/auth.json`:

```json
"brave": { "type": "api_key", "key": "BSA..." }
```

Or set `BRAVE_API_KEY` in your environment.

## Install

```bash
pi install git:github.com/shourovrm/pi-websearch
```

## Tool: `web_search`

Search the web via Brave Search API. Returns title, URL, snippet, and optionally page content as markdown.

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | string | Base search query |
| `exactPhrases` | string[] | Exact phrases to match |
| `excludeTerms` | string[] | Terms to exclude |
| `site` | string | Domain restriction |
| `count` | number | Results (1-20, default 5) |
| `freshness` | string | `pd`/`pw`/`pm`/`py` or date range |
| `country` | string | Two-letter country code |
| `includeContent` | boolean | Fetch page content |
