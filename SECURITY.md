# Security policy

This repository holds the public listing files for Supaboard's hosted MCP server at `https://prod-api.supaboard.tech/mcp`. The server itself runs on Supaboard's infrastructure, and this policy covers it too.

## Reporting a vulnerability

Please don't open a public GitHub issue for a security problem.

Email **founders@supaboard.cloud** with:

- what you found and where (the endpoint, tool name or OAuth step);
- steps to reproduce it, or a proof of concept;
- what an attacker could do with it;
- how you'd like to be credited, if at all.

We'll acknowledge your report, keep you updated while we investigate, and tell you when it's fixed. Please give us a reasonable time to fix the issue before you disclose it publicly.

## Scope

In scope:

- the MCP endpoint `https://prod-api.supaboard.tech/mcp`;
- its OAuth endpoints and metadata (`/.well-known/oauth-protected-resource`, `/oauth/register` and the sign-in flow);
- how tools enforce the `supaboard:ask_ai` and `supaboard:write` scopes and workspace boundaries.

Out of scope: denial-of-service and volume testing, social engineering, and reports from automated scanners with no demonstrated impact.

Please test only against your own Supaboard account and data.
