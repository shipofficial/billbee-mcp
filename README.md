# Billbee MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-shipofficial-billbee-mcp-0e2d28c0/badge.svg)](https://www.tensorblock.co/mcp/servers/github-shipofficial-billbee-mcp-0e2d28c0)
[![shipofficial/billbee-mcp MCP server](https://glama.ai/mcp/servers/shipofficial/billbee-mcp/badges/score.svg)](https://glama.ai/mcp/servers/shipofficial/billbee-mcp)

> Unofficial reference server. Not affiliated with or endorsed by Billbee GmbH.

Curated [Model Context Protocol](https://modelcontextprotocol.io) server for the Billbee API: **21 task-level tools** (from 88 raw API operations), compact schemas, safety annotations on every tool, retries with backoff, and structured errors an agent can act on.

**Safe by default:** the server starts read-only. Set `BILLBEE_ENABLE_WRITES=1` to expose write tools, and additionally `BILLBEE_ENABLE_DESTRUCTIVE=1` for destructive ones.

## Tools
| Tool | Tier | What it does |
|---|---|---|
| `billbee_list_orders` | read | List orders |
| `billbee_get_order` | read | Get one order by its Billbee internal id, including items, buyer, addresses, payment and s |
| `billbee_find_order_by_external_ref` | read | Find one order by its external order number (the marketplace or shop order number a custom |
| `billbee_list_invoices` | read | List invoices with optional invoice-date, pay-date, shop, state and tag filters. |
| `billbee_search` | read | Full-text search across products, customers and orders |
| `billbee_list_products` | read | List products (articles) with pagination; optionally only those created after a date. |
| `billbee_get_product` | read | Get one product by Billbee id, SKU or EAN (set lookup_by accordingly), including stock and |
| `billbee_list_customers` | read | List customers (name, email, number, addresses summary) page by page. |
| `billbee_get_customer` | read | Get one customer by Billbee customer id, including contact details and metadata. |
| `billbee_list_customer_orders` | read | List the orders placed by one customer (by Billbee customer id), paginated. |
| `billbee_list_shipments` | read | List shipments, filtered by creation date range, order id or shipping provider. |
| `billbee_list_shipping_providers` | read | List the shipping providers and their products configured in this Billbee account. |
| `billbee_list_order_states` | read | List all order states (numeric id to name) |
| `billbee_list_events` | read | List account events (order state changes, imports, etc.), optionally filtered by date, typ |
| `billbee_list_webhooks` | read | List the webhooks registered for this Billbee account. |
| `billbee_update_order_state` | write | Change the main state of one order (for example to shipped or paid) |
| `billbee_add_order_tags` | write | Attach one or more tags to an order without removing existing tags |
| `billbee_add_order_shipment` | write | Record a shipment (tracking number, provider, carrier) on an existing order |
| `billbee_create_webhook` | write | Register a webhook URL that Billbee calls on account events |
| `billbee_update_product_stock` | destructive | Set or adjust the stock quantity of one product (by SKU or Billbee id) in a stock location |
| `billbee_delete_webhook` | destructive | Permanently delete one webhook registration by id |

## Install

### Claude Desktop
Add to `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "billbee-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/shipofficial/billbee-mcp",
        "billbee-mcp"
      ],
      "env": {
        "BILLBEE_USERNAME": "...",
        "BILLBEE_API_PASSWORD": "...",
        "BILLBEE_API_KEY": "..."
      }
    }
  }
}
```

### Cursor
Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):
```json
{
  "mcpServers": {
    "billbee-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/shipofficial/billbee-mcp",
        "billbee-mcp"
      ],
      "env": {
        "BILLBEE_USERNAME": "...",
        "BILLBEE_API_PASSWORD": "...",
        "BILLBEE_API_KEY": "..."
      }
    }
  }
}
```

### Windsurf
Add to `~/.codeium/windsurf/mcp_config.json`:
```json
{
  "mcpServers": {
    "billbee-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/shipofficial/billbee-mcp",
        "billbee-mcp"
      ],
      "env": {
        "BILLBEE_USERNAME": "...",
        "BILLBEE_API_PASSWORD": "...",
        "BILLBEE_API_KEY": "..."
      }
    }
  }
}
```

### Remote (Streamable HTTP) / Docker
```bash
docker build -t billbee-mcp . && docker run -p 8000:8000 --env-file .env billbee-mcp
# MCP endpoint: http://localhost:8000/mcp   health: /healthz
```
Or locally: `billbee-mcp --transport http --port 8000`.

## Configuration
| Variable | Purpose |
|---|---|
| `BILLBEE_USERNAME` | basic credential |
| `BILLBEE_API_PASSWORD` | basic credential |
| `BILLBEE_API_KEY` | apiKey credential |
| `BILLBEE_BASE_URL` | Override API base URL (default https://app.billbee.io) |
| `BILLBEE_ENABLE_WRITES` | 1 = expose write tools (default 0: read-only) |
| `BILLBEE_ENABLE_DESTRUCTIVE` | 1 = also expose destructive tools (requires ENABLE_WRITES=1) |
| `BILLBEE_TIMEOUT_S` | Upstream request timeout seconds (default 30) |
| `BILLBEE_MAX_RETRIES` | Retries on 429/5xx with exponential backoff (default 3) |
| `BILLBEE_RATE_LIMIT_RPS` | Client-side rate limit (default 2) |
| `BILLBEE_HTTP_BEARER_TOKEN` | HTTP mode: require this bearer token from MCP clients |
| `BILLBEE_CREDENTIAL_PASSTHROUGH` | HTTP mode: 1 = read upstream creds per request from X-Upstream-<ENV-NAME> headers |

## Reliability
- Exponential backoff with jitter on 429/5xx, honoring `Retry-After`; non-idempotent writes are only retried on 429.
- Request timeouts, optional client-side rate limit, response pruning (nulls removed, long lists capped, size limit).
- Errors are returned as JSON: `{"error": {"type", "message", "status", "hint", "retryable"}}`.

## Provenance
Generated by mcpgen 0.1.0 from spec `Billbee API` vV1 (sha256 `8dbfe5092b65…`). See `QUALITY.md` for the latest test scorecard.

## Development and tests

```bash
pip install -e . pytest pyyaml
pytest -q tests                                   # smoke test
PYTHONPATH=. python harness/run.py --server-dir . --spec spec/billbee_live_swagger_2026-12-11.json --out reports   # full mock-API harness + scorecard
```

The harness starts a local mock API generated from the pinned OpenAPI spec snapshot in `spec/`, drives this server over
stdio and Streamable HTTP, invokes every tool, and checks safety, schema and packaging rules. It uses no vendor keys.
`harness/`, `mcpgen/` and `monitor/specdiff.py` are the ShipOfficial toolchain (see https://github.com/shipofficial/mcpgen).
CI (`.github/workflows/ci.yml`) runs the same checks on Python 3.11-3.13.

## Glama listing

This server is listed on Glama: [shipofficial/billbee-mcp on Glama](https://glama.ai/mcp/servers/shipofficial/billbee-mcp). The listing shows the server's tools and its Glama quality score, and lets you test the server online with [MCP Inspector](https://glama.ai/mcp/inspector). The hosted remote endpoint is listed as a Glama connector: [dev.shipofficial/billbee](https://glama.ai/mcp/connectors/dev.shipofficial/billbee).

## Maintainer
Maintained by [ShipOfficial](https://shipofficial.dev) · repository: https://github.com/shipofficial/billbee-mcp · registry name: `dev.shipofficial/billbee` · hosted endpoint: `https://mcp.shipofficial.dev/billbee/mcp`

