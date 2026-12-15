# Submission checklist

## Before submitting (owner)
- [ ] Create public GitHub repo `neioai/alrebro-plugins` and push this folder.
- [ ] Confirm https://alrebro.com/privacy and /terms are live and mention MCP/plugin data use.
- [ ] Test install from the marketplace in Claude Code; test MCP connect in ChatGPT/Codex.
- [ ] Prepare screenshots (scan result, weekly summary, competitor table) — no fake data.

## ChatGPT / Codex — platform.openai.com/plugins
- [ ] Sign in, complete identity verification (individual or business) — owner only.
- [ ] Verify domain alrebro.com: portal gives a token; publish it at
      `https://alrebro.com/.well-known/openai-apps-challenge` (agent can add the
      route once owner pastes the token value — token is not a secret).
- [ ] Create plugin from `chatgpt-codex/` package (plugin.json + .mcp.json + skill),
      paste listing copy from LISTING.md, upload logo/screenshots.
- [ ] Add test cases from TEST-CASES.md; submit for review.
- [ ] Note: ChatGPT directory review can take days–weeks; Codex marketplace
      install works immediately from the GitHub repo.

## Claude — claude.ai/directory/manage (plugin directory)
- [ ] Needs a paid Claude plan (Pro/Max/Team) on the submitting account — owner.
- [ ] Submit marketplace repo URL (this repo) + listing copy + screenshots.
- [ ] Review checks: working MCP endpoint, tool annotations (ANNOTATIONS.md),
      privacy policy, no deceptive claims.

## Already done by agent
- Marketplace + plugin manifests, .mcp.json → https://mcp.alrebro.com/mcp
- Skill workflows, listing copy, test cases, annotations mirrored from server
- Server `tools/list` annotations corrected per tool (destructive/openWorld/idempotent)
