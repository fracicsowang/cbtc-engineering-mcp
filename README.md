# CBTC Engineering Tools

Look up communications-based train control (CBTC) projects and published prices, compare metro upgrades and test service assumptions. This repository distributes connection settings for a free, read-only remote MCP service maintained by [Chunjun Wang](https://cbtcbook.com/about.html). It requires no API key or local server.

**Streamable HTTP** · `https://mcp.cbtcbook.com/mcp`

[Connection guide](https://cbtcbook.com/mcp/) · [Official registry record](https://registry.modelcontextprotocol.io/v0.1/servers/com.cbtcbook.mcp%2Fengineering/versions/latest) · [Privacy](https://mcp.cbtcbook.com/privacy) · [Terms](https://mcp.cbtcbook.com/terms)

## Try it

> Compare 90 and 120 seconds between trains. Each train has eight cars rated for 150 people each at 85% load. Show the formula and hourly capacity per direction.

The [capacity calculator](https://cbtcbook.com/calculators/capacity/) gives 40,800 and 30,600 passengers per hour per direction. The difference assumes uniform operation and identical loading. It does not establish whether the shorter interval is feasible.

> Find the signalling contract for Beijing Line 10. Show the procurement scope, original currency, price basis and source.

> 比较杭州地铁 10 号线和德清项目的信号采购范围，共享金额只列一次。请给出原始公告。

| Tool | What it returns |
|---|---|
| `search_cbtc_projects` | [Project map](https://cbtcbook.com/resources/cbtc-map/) records, evidence status, city coordinates, milestones and source links |
| `search_contract_costs` | [Published prices](https://cbtcbook.com/resources/cbtc-cost-database/), currency, scope and price basis |
| `compare_cbtc_projects` | Two to five project IDs with shared prices listed once |
| `calculate_headway` | [Planning interval](https://cbtcbook.com/calculators/headway/), binding constraint and trains per hour |
| `calculate_capacity` | Passenger throughput per direction and the full-load estimate |

## Connect

Choose one method per client. For remote MCP clients, paste the HTTPS endpoint above and select no authentication. Review permissions before enabling the tools.

### Gemini CLI

```sh
gemini extensions install https://github.com/fracicsowang/cbtc-engineering-mcp
```

### Claude Code

```sh
claude mcp add --transport http cbtc https://mcp.cbtcbook.com/mcp
```

Alternatively, in Claude Code run `/plugin marketplace add fracicsowang/cbtc-engineering-mcp` and `/plugin install cbtc-engineering@cbtcbook`.

### Codex

```sh
codex mcp add cbtc --url https://mcp.cbtcbook.com/mcp
```

### VS Code and GitHub Copilot

Merge this entry into `.vscode/mcp.json`.

```json
{"servers":{"cbtc":{"type":"http","url":"https://mcp.cbtcbook.com/mcp"}}}
```

### Cline CLI

```sh
cline mcp install --transport streamable-http cbtc https://mcp.cbtcbook.com/mcp --yes
```

Cline uses the hosted server directly. No local build or environment variables are needed. If the server is unavailable, check [service status](https://mcp.cbtcbook.com/health), confirm the URL ends in `/mcp` and use Streamable HTTP. For HTTP 429, wait a minute before retrying.

### Cursor

Merge the `cbtc` entry from [.mcp.json](.mcp.json) into your Cursor MCP configuration.

## Data limits

Use the returned snapshot date and original documents. The sample is selective. A procurement award alone does not establish passenger service. Prices may represent supplier shares, bids or broader infrastructure packages. Avoid adding overlapping awards or comparing unrelated scopes. Calculations support teaching and preliminary planning. Keep personal information and confidential project data out of tool calls.

[Sample methodology](https://cbtcbook.com/resources/cbtc-industry-report-2026/) · [Report a correction](https://cbtcbook.com/contact.html)
