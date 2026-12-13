# Quality Scorecard: Billbee MCP Server

Generated 2026-12-13 21:45 IST by mcp-harness against a local mock API built from the vendor's OpenAPI spec (no vendor keys used).

**Readiness: 100.0/100**  |  Tests: **98/98 passed**  |  Tools: **21** ({'read': 15, 'write': 4, 'destructive': 2})  |  Annotation coverage: **100.0%**

| Metric | Value |
|---|---|
| Spec | Billbee API V1 (swagger-2.0, 88 operations, sha256 `8dbfe5092b65…`) |
| Avg tool definition size (est. tokens) | 192.2 |
| Largest tool definition (est. tokens) | 442 |
| All tool definitions (bytes) | 17694 |

## Score components
| Component | Points |
|---|---|
| tests_pass_rate (40) | 40.0 |
| annotation_coverage (15) | 15.0 |
| schema_compactness (15) | 15.0 |
| description_quality (10) | 10.0 |
| tool_count_in_10_25 (5) | 5 |
| packaging (15) | 15.0 |

## Tests by category
| Category | Passed | Failed |
|---|---|---|
| packaging | 14 | 0 |
| safety | 4 | 0 |
| schema | 23 | 0 |
| invoke | 42 | 0 |
| reliability | 8 | 0 |
| validation | 2 | 0 |
| auth | 2 | 0 |
| transport | 3 | 0 |

## All tests
| Result | Category | Test |
|---|---|---|
| PASS | packaging | pyproject.toml present |
| PASS | packaging | Dockerfile present |
| PASS | packaging | server.json present |
| PASS | packaging | .env.example present |
| PASS | packaging | README.md present |
| PASS | packaging | LICENSE present |
| PASS | packaging | mcpgen.lock.json present |
| PASS | packaging | server.json registry metadata valid |
| PASS | packaging | README has Claude Desktop snippet |
| PASS | packaging | README has Cursor snippet |
| PASS | packaging | README has Windsurf snippet |
| PASS | packaging | README has Docker snippet |
| PASS | packaging | Dockerfile runs non-root HTTP transport w/ healthcheck |
| PASS | packaging | .env.example lists all credential vars |
| PASS | safety | default mode exposes only read-only tools |
| PASS | safety | every default-mode tool has readOnlyHint=true |
| PASS | safety | ENABLE_WRITES exposes writes but not destructive |
| PASS | schema | all manifest tools listed in full mode |
| PASS | schema | tool names unique |
| PASS | schema | billbee_list_orders: name/schema/annotations/description |
| PASS | schema | billbee_get_order: name/schema/annotations/description |
| PASS | schema | billbee_find_order_by_external_ref: name/schema/annotations/description |
| PASS | schema | billbee_list_invoices: name/schema/annotations/description |
| PASS | schema | billbee_search: name/schema/annotations/description |
| PASS | schema | billbee_list_products: name/schema/annotations/description |
| PASS | schema | billbee_get_product: name/schema/annotations/description |
| PASS | schema | billbee_list_customers: name/schema/annotations/description |
| PASS | schema | billbee_get_customer: name/schema/annotations/description |
| PASS | schema | billbee_list_customer_orders: name/schema/annotations/description |
| PASS | schema | billbee_list_shipments: name/schema/annotations/description |
| PASS | schema | billbee_list_shipping_providers: name/schema/annotations/description |
| PASS | schema | billbee_list_order_states: name/schema/annotations/description |
| PASS | schema | billbee_list_events: name/schema/annotations/description |
| PASS | schema | billbee_list_webhooks: name/schema/annotations/description |
| PASS | schema | billbee_update_order_state: name/schema/annotations/description |
| PASS | schema | billbee_add_order_tags: name/schema/annotations/description |
| PASS | schema | billbee_add_order_shipment: name/schema/annotations/description |
| PASS | schema | billbee_create_webhook: name/schema/annotations/description |
| PASS | schema | billbee_update_product_stock: name/schema/annotations/description |
| PASS | schema | billbee_delete_webhook: name/schema/annotations/description |
| PASS | invoke | billbee_list_orders (required args) -> GET /api/v1/orders |
| PASS | invoke | billbee_list_orders (full args) -> GET /api/v1/orders |
| PASS | invoke | billbee_get_order (required args) -> GET /api/v1/orders/{id} |
| PASS | invoke | billbee_get_order (full args) -> GET /api/v1/orders/{id} |
| PASS | invoke | billbee_find_order_by_external_ref (required args) -> GET /api/v1/orders/findbyextref/{extRef} |
| PASS | invoke | billbee_find_order_by_external_ref (full args) -> GET /api/v1/orders/findbyextref/{extRef} |
| PASS | invoke | billbee_list_invoices (required args) -> GET /api/v1/orders/invoices |
| PASS | invoke | billbee_list_invoices (full args) -> GET /api/v1/orders/invoices |
| PASS | invoke | billbee_search (required args) -> POST /api/v1/search |
| PASS | invoke | billbee_search (full args) -> POST /api/v1/search |
| PASS | invoke | billbee_list_products (required args) -> GET /api/v1/products |
| PASS | invoke | billbee_list_products (full args) -> GET /api/v1/products |
| PASS | invoke | billbee_get_product (required args) -> GET /api/v1/products/{id} |
| PASS | invoke | billbee_get_product (full args) -> GET /api/v1/products/{id} |
| PASS | invoke | billbee_list_customers (required args) -> GET /api/v1/customers |
| PASS | invoke | billbee_list_customers (full args) -> GET /api/v1/customers |
| PASS | invoke | billbee_get_customer (required args) -> GET /api/v1/customers/{id} |
| PASS | invoke | billbee_get_customer (full args) -> GET /api/v1/customers/{id} |
| PASS | invoke | billbee_list_customer_orders (required args) -> GET /api/v1/customers/{id}/orders |
| PASS | invoke | billbee_list_customer_orders (full args) -> GET /api/v1/customers/{id}/orders |
| PASS | invoke | billbee_list_shipments (required args) -> GET /api/v1/shipment/shipments |
| PASS | invoke | billbee_list_shipments (full args) -> GET /api/v1/shipment/shipments |
| PASS | invoke | billbee_list_shipping_providers (required args) -> GET /api/v1/shipment/shippingproviders |
| PASS | invoke | billbee_list_shipping_providers (full args) -> GET /api/v1/shipment/shippingproviders |
| PASS | invoke | billbee_list_order_states (required args) -> GET /api/v1/enums/orderstates |
| PASS | invoke | billbee_list_order_states (full args) -> GET /api/v1/enums/orderstates |
| PASS | invoke | billbee_list_events (required args) -> GET /api/v1/events |
| PASS | invoke | billbee_list_events (full args) -> GET /api/v1/events |
| PASS | invoke | billbee_list_webhooks (required args) -> GET /api/v1/webhooks |
| PASS | invoke | billbee_list_webhooks (full args) -> GET /api/v1/webhooks |
| PASS | invoke | billbee_update_order_state (required args) -> PUT /api/v1/orders/{id}/orderstate |
| PASS | invoke | billbee_update_order_state (full args) -> PUT /api/v1/orders/{id}/orderstate |
| PASS | invoke | billbee_add_order_tags (required args) -> POST /api/v1/orders/{id}/tags |
| PASS | invoke | billbee_add_order_tags (full args) -> POST /api/v1/orders/{id}/tags |
| PASS | invoke | billbee_add_order_shipment (required args) -> POST /api/v1/orders/{id}/shipment |
| PASS | invoke | billbee_add_order_shipment (full args) -> POST /api/v1/orders/{id}/shipment |
| PASS | invoke | billbee_create_webhook (required args) -> POST /api/v1/webhooks |
| PASS | invoke | billbee_create_webhook (full args) -> POST /api/v1/webhooks |
| PASS | invoke | billbee_update_product_stock (required args) -> POST /api/v1/products/updatestock |
| PASS | invoke | billbee_update_product_stock (full args) -> POST /api/v1/products/updatestock |
| PASS | invoke | billbee_delete_webhook (required args) -> DELETE /api/v1/webhooks/{id} |
| PASS | invoke | billbee_delete_webhook (full args) -> DELETE /api/v1/webhooks/{id} |
| PASS | reliability | 429 then success: retried with Retry-After, succeeds |
| PASS | reliability | 503 x2 then success: exponential backoff recovers |
| PASS | reliability | persistent 500: structured upstream_error, retryable, bounded retries |
| PASS | reliability | persistent 429: structured rate_limited error with hint |
| PASS | reliability | 404: structured not_found error, no retry |
| PASS | reliability | non-idempotent write (billbee_add_order_tags) NOT retried on 5xx (no duplicate side effects) |
| PASS | reliability | non-idempotent write retried on 429 (request was rejected) |
| PASS | reliability | slow upstream: request timeout -> structured timeout error |
| PASS | validation | missing required args rejected locally (no upstream call) |
| PASS | validation | unknown args rejected (additionalProperties=false) |
| PASS | auth | bad credentials -> auth_error naming env vars, not retried |
| PASS | auth | missing credentials -> auth_missing before any upstream call |
| PASS | safety | write tool call refused in read-only mode (no upstream call) |
| PASS | transport | HTTP /healthz responds |
| PASS | transport | HTTP /mcp without bearer token -> 401 |
| PASS | transport | Streamable HTTP: initialize + tools/list + tools/call |
