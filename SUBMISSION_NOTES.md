# Marketplace Submission Notes

## MCP Market

MCP Market asks for the full URL to a public GitHub repository. Push this folder as a standalone public repo, then submit that GitHub URL here:

https://mcpmarket.com/submit

Recommended repo name:

- `pixelixe-mcp`

## PulseMCP

PulseMCP ingests the official MCP Registry daily and processes entries weekly:

https://www.pulsemcp.com/submit

Because `com.pixelixe/pixelixe-mcp` is already live in the official registry, the first step is to wait for ingestion through April 2, 2026.

If Pixelixe is still missing from PulseMCP after April 2, 2026, contact:

- `hello@pulsemcp.com`

Include:

- the official registry name `com.pixelixe/pixelixe-mcp`
- the registry search URL
- the marketing page `https://pixelixe.com/mcp-server/`
- the endpoint `https://studio.pixelixe.com/api/mcp/v1`

## After the GitHub repo is live

Update the official registry `server.json` to add a `repository` block, then republish as `1.0.2`.

Suggested shape:

```json
"repository": {
  "source": "github",
  "url": "https://github.com/<owner>/<repo>"
}
```
