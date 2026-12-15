# Alrebro AI Visibility — plugins

See whether ChatGPT, Perplexity and Gemini recommend your business, who they
recommend instead, which sources they cite, and what to fix first — from inside
Claude, ChatGPT or Codex.

- Website: https://alrebro.com
- MCP server: https://mcp.alrebro.com/mcp
- Support: contact@alrebro.com
- Privacy: https://alrebro.com/privacy · Terms: https://alrebro.com/terms

## Claude (plugin marketplace)
```
/plugin marketplace add neioai/alrebro-plugins
/plugin install alrebro@alrebro
```
Then ask: "Scan my website for AI visibility" (free, no account) or connect
your Alrebro account for weekly tracking.

## ChatGPT / Codex
The `chatgpt-codex/` folder is the submission package (plugin.json + .mcp.json
+ skill). In Codex, add this repo as a plugin marketplace, or connect the MCP
server directly: `https://mcp.alrebro.com/mcp`.

## What it does
- Free AI visibility scan for any website (results by email, no account)
- Weekly visibility score, share of voice, per-engine breakdown
- Competitor ranking and citation gaps with real stored AI answers
- Ranked fix tasks, site health, content briefs, schema/llms.txt/FAQ generators
- Product help from the Alrebro AI knowledge base

Alrebro never guarantees rankings or AI mentions. It shows real answers and
honest progress.

## Auth
Public tools need no account. Account tools use OAuth 2.1 (PKCE) or an Alrebro
API key, are plan-gated, and only ever access the connected user's own data.
Tool safety annotations: see [ANNOTATIONS.md](ANNOTATIONS.md).

## License
MIT — see [LICENSE](LICENSE). The Alrebro service itself is governed by the
terms at https://alrebro.com/terms.
