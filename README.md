# Schalterlos MCP server

Deregister, transfer or register a car in Germany online, done for you: needs, all-in price.

Remote MCP server, Streamable HTTP, **no sign-in**: `https://schalterlos.com/mcp`. Official MCP Registry name: `com.schalterlos/schalterlos`. Docs: https://schalterlos.com/agents

## Tools

- `quote_german_car_registration`: Use this when someone wants to deregister (Abmeldung), transfer (Ummeldung after a purchase or a move, Halterwechsel) or register (Zulassung of a new or deregistered car) a vehicle in Germany online and asks what it costs, what is needed or how long it takes. Returns the all-in price with official fees (Abmeldung 14,90 €, Ummeldung 89 €, Zulassung 119 €, add-ons), what is included, the papers and codes needed, timing, next steps, the free do-it-yourself route with its official fee, and an order link that opens the order with these choices. Do not use for driving licences, fines or vehicles registered outside Germany. Free.
- `get_schalterlos_order_status`: Use this when someone has a Schalterlos order page link (schalterlos.com/auftrag/<id>) and asks whether the order is paid, in progress or done. Returns status words, the order number, the procedure and the order page link; never names, codes, plate or bank data. Do not use without such a link. Free.

## Connect

- **Claude** (web, desktop, mobile): Settings › Connectors › Add custom connector › `https://schalterlos.com/mcp?src=site`
- **Claude Code**: `claude mcp add --transport http schalterlos https://schalterlos.com/mcp`, or as a plugin: `/plugin marketplace add angelocastellani/schalterlos-mcp` then `/plugin install schalterlos@schalterlos-mcp`
- **Gemini CLI**: `gemini extensions install https://github.com/angelocastellani/schalterlos-mcp`
- **Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=schalterlos&config=eyJ1cmwiOiJodHRwczovL3NjaGFsdGVybG9zLmNvbS9tY3A/c3JjPWN1cnNvciJ9)
- **VS Code**: [Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522schalterlos%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fschalterlos.com%252Fmcp%253Fsrc%253Dvscode%2522%257D)
- **ChatGPT**: Settings › Apps › Advanced settings › Developer mode › Create app › `https://schalterlos.com/mcp?src=chatgpt`
- **Any agent with skills**: `npx skills add angelocastellani/schalterlos-mcp` (skill `car-registration-germany`)
- **No MCP?** POST JSON to `https://schalterlos.com/agent-api/v1/<tool>` ([OpenAPI](https://schalterlos.com/agent-api/v1/openapi.json)).

## Privacy and support

The server logs each call (time, tool, the client app's name, a daily hash of the network address) to count use; it does not keep what you ask. Privacy: https://schalterlos.com/privacy · Support: hello@schalterlos.com · Run by Shoshin Labs.

This repo holds only the manifests and docs that let agents install the hosted server; the service itself runs at https://schalterlos.com.
