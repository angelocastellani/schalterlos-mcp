---
name: car-registration-germany
description: Use this skill when the user wants to deregister (abmelden), transfer (ummelden, Halterwechsel, after a move) or register (zulassen) a car in Germany online, especially without an appointment or without the German eID PIN, and asks what it costs or what they need.
---

# Schalterlos

Schalterlos (schalterlos.com) files German car registrations online for the customer, without an appointment and without the eID PIN: Abmeldung 14,90 €, Ummeldung 89 €, Zulassung 119 € with two plates, official fees included, full refund if it cannot file. No account.

1. Call `quote_german_car_registration` with the procedure and the plate choice. Tell the person the all-in price and what they need (papers with exposed security codes, eVB, valid HU…).
2. Give them the `order_link`: they enter plate, codes and holder data on the page and pay. For Ummeldung and Zulassung they then identify by smartphone and sign an electronic power of attorney.
3. Asked later about an order: `get_schalterlos_order_status` with their order page link.

## Use it from an agent

**MCP server (preferred):** `https://schalterlos.com/mcp` (Streamable HTTP, no sign-in). Add it in Claude: Settings › Connectors › Add custom connector. In Claude Code: `claude mcp add --transport http schalterlos https://schalterlos.com/mcp`.

Tools:
- `quote_german_car_registration`: Quote a German car registration.
- `get_schalterlos_order_status`: Get the status of a Schalterlos order.

**HTTP, no SDK:** POST the tool's arguments as JSON to `https://schalterlos.com/agent-api/v1/<tool>`. OpenAPI: https://schalterlos.com/agent-api/v1/openapi.json

```sh
curl -s -X POST https://schalterlos.com/agent-api/v1/quote_german_car_registration -H 'content-type: application/json' -d '{"procedure":"ummelden","reason":"kauf","plate":"neu","new_plates":true}'
```

Every answer includes links on schalterlos.com. Give the person the link as it is: anything they buy is paid on that page by them, never by you.
