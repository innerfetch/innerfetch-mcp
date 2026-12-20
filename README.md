![Innerfetch API](https://innerfetch.com/og.jpg)

# Innerfetch MCP Server

Official remote Model Context Protocol (MCP) server configuration for **[Innerfetch](https://innerfetch.com)** — B2B data enrichment and company intelligence for AI agents and coding assistants.

- **Endpoint:** `https://api.innerfetch.com/mcp`
- **Transport:** Stateless Streamable HTTP
- **Auth:** `X-API-Key: <your-key>` (or `Authorization: Bearer <your-key>`)
- **Get an API key:** [https://app.innerfetch.com/signin](https://app.innerfetch.com/signin)
- **Full guide:** [https://innerfetch.com/agents](https://innerfetch.com/agents)
- **API reference:** [https://api.innerfetch.com/docs/](https://api.innerfetch.com/docs/)

## Setup

### Claude Code

```bash
claude mcp add --transport http innerfetch \
  https://api.innerfetch.com/mcp \
  --header "X-API-Key: $INNERFETCH_API_KEY"
```

### Codex

```bash
codex mcp add innerfetch --url https://api.innerfetch.com/mcp --bearer-token-env-var INNERFETCH_API_KEY
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "innerfetch": {
      "url": "https://api.innerfetch.com/mcp",
      "headers": {
        "X-API-Key": "${env:INNERFETCH_API_KEY}"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "inputs": [
    {
      "id": "innerfetch-api-key",
      "type": "promptString",
      "description": "Innerfetch API key",
      "password": true
    }
  ],
  "servers": {
    "innerfetch": {
      "type": "http",
      "url": "https://api.innerfetch.com/mcp",
      "headers": {
        "X-API-Key": "${input:innerfetch-api-key}"
      }
    }
  }
}
```

## Tools

| Tool | Description |
| --- | --- |
| `company_details` | Company profile: firmographics, technographics, open roles, and executives. |
| `company_customers` | Publicly evidenced customers (and optional partner platforms) with evidence quotes and source URLs. |
| `company_vendors` | Vendors linked to the company with public evidence URLs. |
| `company_used_by` | Companies publicly linked as a partner or integration with the company. |
| `company_people` | Publicly listed staff, executives, investors, advisors, and board members. |
| `company_competitors` | Evidenced competitors and similar companies in the same market. |
| `company_status` | Enrichment status of a domain without starting a crawl (free). |
| `company_batch` | Company details for up to 50 domains in one call. |
| `company_search` | Find enriched companies by plain-words description. |
| `profile_lookup` | Person details from an openly published page. |
| `work_email_lookup` | Find and check a work email without sending email. |
| `credits_balance` | Credit balance split into plan and pay-as-you-go credits (free). |
| `usage` | Request counts and credits charged per UTC day and operation (free). |

See [`https://api.innerfetch.com/llms.txt`](https://api.innerfetch.com/llms.txt) for pricing and full response details, and [`innerfetch/skills`](https://github.com/innerfetch/skills) for the agent skill.

## License

MIT
