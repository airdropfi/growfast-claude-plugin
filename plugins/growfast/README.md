# GrowFast for Claude Code

Find B2B customers for your product from Claude Code with your own [GrowFast](https://growfast.sh) account: scan a site for ideal customers and draft first emails to named decision-makers. Nothing is sent: you do that from growfast.sh.

## Install

```text
/plugin marketplace add airdropfi/growfast-claude-plugin
/plugin install growfast@growfast-plugins
```

Then `/reload-plugins`, open `/mcp`, choose `growfast` and Authenticate (OAuth sign-in in your browser; no key to paste). You need a GrowFast account; your plan's limits apply.

## What is inside

- MCP server `growfast` at `https://growfast.sh/api/mcp/claude`: the directory surface of the GrowFast server. It has two tools: `scan_domain` and `draft_outreach_emails`. Neither sends email.
- Command: `/growfast:scan <domain>`.
- Skill: `find-customers`.

## Things to know

- `scan_domain` takes 30 to 60 seconds and saves the scan to your account.
- `draft_outreach_emails` takes up to 10 companies and nothing is sent or saved.
- Drafts are starting points; read them before you send anything. No result is promised.
- Version 1.1.0 removed the Reddit command and skill: GrowFast's search for new Reddit posts is paused and the Claude server no longer has those tools.
- Want the full server (outreach history, autopilot, replies)? Add `https://growfast.sh/api/mcp` yourself; those extra tools can send real email and are not part of this plugin.

Support: support@growfast.sh. Docs: https://growfast.sh/docs. [Privacy](https://growfast.sh/legal/privacy), [terms](https://growfast.sh/legal/terms).

MIT, see [LICENSE](LICENSE).
