<img src="assets/icon.png" width="72" alt="Scanley">

# Scanley MCP

Build go-to-market workflows across AI search, content and sales using the same Marketing Brain. Review a website fix alongside your code, check draft claims against approved notes or turn a CRM follow-up into a meeting agenda.

This repository contains the public configuration for Scanley’s hosted MCP server. The service runs at `https://meetscanley.com/mcp` over Streamable HTTP.

## Kiro

[Add Scanley to Kiro](https://kiro.dev/launch/mcp/add?name=scanley&config=%7B%22url%22%3A%22https%3A%2F%2Fmeetscanley.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

Review the server URL before adding it. The [Kiro configuration](mcp.json) leaves automatic tool approvals empty. For manual setup, merge the scanley entry into your existing MCP servers.

## Gemini CLI

Install the extension from [this public repository](https://github.com/21Rates/scanley-mcp) using Gemini CLI’s [extension installation instructions](https://geminicli.com/docs/extensions/). Review the [manifest](gemini-extension.json), then authenticate the scanley server from the MCP menu.

## Connect your organization

You need a Scanley account with connected AI tools enabled. Sign in through the browser using OAuth, select one company and choose the access level you need. Start with read access. Available tools depend on the features enabled for that company, your role and your consent.

## Try it

- Which approved website fix should I work on first? Show the affected pages and acceptance criteria before editing.
- Compare this draft with approved Marketing Brain notes. Flag claims that need evidence.
- Which CRM deal needs attention next? Draft an agenda from the deal and company notes without saving or sending anything.

## Privacy and support

Scanley receives arguments sent to its tools. Your AI client receives the results. Review tool calls before approving them, especially those that change records or publish content. Revoke connections in Scanley under Settings, Coding agents.

[Setup guide](https://meetscanley.com/coding-agents) · [Privacy Policy](https://meetscanley.com/privacy) · [Terms](https://meetscanley.com/terms) · [Contact support](mailto:hello@meetscanley.com)
