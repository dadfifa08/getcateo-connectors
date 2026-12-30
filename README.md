<img src="assets/getcateo.svg" alt="GetCateo" width="72">

# GetCateo

**Free service request drafting in English and Spanish from Tira Palos LLC.** Start with a job description. Check which facts a provider would need and get a private, nonbinding draft or a list of questions. The customer decides what happens next.

[Add to Kiro](https://kiro.dev/launch/mcp/add?name=getcateo&config=%7B%22url%22%3A%22https%3A%2F%2Fconnect.getcateo.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D) · [Connector guide](https://connect.getcateo.com) · [Privacy](https://getcateo.com/privacy) · [Support](https://getcateo.com/support) · [Terms](https://docs.getcateo.com/terms)

## Connect an assistant

Add a remote **Streamable HTTP** MCP server named **GetCateo** with no authentication. Use the exact URL below. Leave tool approvals enabled.

```text
https://connect.getcateo.com/mcp
```

For a client with OpenAPI import, use the [three-operation specification](https://connect.getcateo.com/openapi.json). The endpoint needs no access to your workspace, files, credentials or other applications. Check for these three read-only [tools](https://connect.getcateo.com/tools.json) before first use.

| Tool | What you get |
| --- | --- |
| `gateway_get_service_taxonomy` | Six categories and their availability limits |
| `brief_get_schema` | Required fields, supported markets and special requirements |
| `brief_draft_service_request` | A draft for review, questions about missing details or a safety hold |

## What changed in the 1.0.4 connector package

The assistant now checks trade identifiers, carries exclusions through revisions and separates a requested schedule from an appointment. Logistics remains a preview. The same three public tools and endpoint work with existing configurations. The hosted service reports its own version independently of this package.

### A recurring visit in two languages

Try “Draft a bilingual request for weekly residential pool cleaning in Dallas, US, ZIP 75201. Routine urgency. Exclude repairs.” Then change weekly to every two weeks. The revised draft should preserve the exclusion and show the returned revision. No visit is scheduled.

En español, prueba “Prepara un borrador para limpiar una piscina residencial cada semana en Dallas, EE. UU., código postal 75201. Es un servicio de rutina. Excluye las reparaciones.” Cambia la frecuencia a cada dos semanas y comprueba que el borrador conserva la exclusión.

Use this [fictional request body](examples/recurring-cleaning.json) as the draft tool's arguments or with the [public API](https://connect.getcateo.com/openapi.json). For an incomplete request, ask for the missing facts. Never replace a missing urgency or a service ZIP with an estimate.

## Try a fictional example

- “What information do I need for a calibration request?”
- “Draft a private CNC milling request for five aluminum 6061 brackets in Dallas, US. Use millimeters and fictional drawing B-013 revision C. Show the revision ID.”
- “Prepara una solicitud de servicio para un auto en Monterrey, México. ¿Qué datos faltan?”

English, Spanish and paired labels are supported. The connector covers automotive repair, manufacturing, calibration, industrial parts, home services and a gated logistics preview. Market restrictions apply. A draft does not confirm service coverage, engineering suitability, availability or pricing.

## Installation files

For manual configuration, merge the relevant entry into your client's existing configuration. Keep your other servers and permissions. Client versions, plan eligibility and administrator policies vary. These files support direct installation independently of directory review.

| Client | Configuration |
| --- | --- |
| Cursor | [cursor-mcp.json](clients/cursor-mcp.json) |
| Grok Build | [grok-build-mcp.json](clients/grok-build-mcp.json) |
| Grok CLI | [grok-cli-mcp.toml](clients/grok-cli-mcp.toml) |
| Claude Code | [claude-code.mcp.json](clients/claude-code.mcp.json) |
| Gemini CLI | [gemini-cli-settings.json](clients/gemini-cli-settings.json) |
| VS Code / Copilot | [copilot-mcp.json](clients/copilot-mcp.json) |
| Copilot CLI | [copilot-cli-mcp.json](clients/copilot-cli-mcp.json) |
| Codex CLI | [codex-mcp.toml](clients/codex-mcp.toml) |
| Mistral Vibe | [mistral-vibe.toml](clients/mistral-vibe.toml) |
| Kiro | [kiro-mcp.json](clients/kiro-mcp.json) |
| Windsurf | [windsurf-mcp.json](clients/windsurf-mcp.json) |
| Google Antigravity | [antigravity-mcp.json](clients/antigravity-mcp.json) |
| Amazon Q CLI | [amazon-q-mcp.json](clients/amazon-q-mcp.json) |
| JetBrains | [jetbrains-mcp.json](clients/jetbrains-mcp.json) |
| Cline | [cline-mcp.json](clients/cline-mcp.json) |
| Roo Code | [roo-mcp.json](clients/roo-mcp.json) |
| Zed | [zed-settings.json](clients/zed-settings.json) |
| ZCode | [zcode-mcp.json](clients/zcode-mcp.json) |
| Continue | [continue-mcp.yaml](clients/continue-mcp.yaml) |
| OpenCode v2 | [opencode.json](clients/opencode.json) |
| Qwen Code | [qwen-code-settings.json](clients/qwen-code-settings.json) |
| Kimi Code | [kimi-code-mcp.json](clients/kimi-code-mcp.json) |
| Warp | [warp-mcp.json](clients/warp-mcp.json) |
| Kilo Code | [kilo.json](clients/kilo.json) |
| Factory Droid | [factory-mcp.json](clients/factory-mcp.json) |
| OpenHands SDK | [openhands-sdk.json](clients/openhands-sdk.json) |
| Goose | [goose-config.yaml](clients/goose-config.yaml) |

## More ways to connect

- Search the [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=getcateo) for `io.github.dadfifa08/getcateo`. Verify the server URL above.
- In Qwen Code, merge the entry under `mcpServers` in settings. In Kimi Code, use `mcp.json`. In Warp, use the JSON import option. Kilo uses a top-level `mcp` entry in its own configuration.
- In Factory Droid, use the configuration above or run `droid mcp add getcateo https://connect.getcateo.com/mcp --type http` and check with `droid mcp list`.
- In OpenHands, use the JSON object as the SDK's `mcp_config`. In Agent Canvas, select SHTTP and no authentication. In Goose, merge the extension entry in your existing YAML configuration.
- For other remote MCP clients with an add-server dialog, choose Streamable HTTP and no sign-in. If the client requires credentials, leave the connection disabled. Never add personal tokens or an admin key.

## Privacy and limits

Use non-sensitive service details only. Omit exact addresses, names, phone numbers, email, VINs, payment credentials and restricted information. This connector processes drafts in memory without saving them. Your host may retain the conversation according to its own policy. No file uploads, provider outreach, booking, payments, fulfillment or account tools are exposed. Professional review is necessary before using technical specifications.

**En español** · El borrador es privado y no vinculante. Evita datos personales, direcciones exactas y documentos confidenciales. El conector no contacta a proveedores ni procesa pagos. Revisa los requisitos técnicos con un profesional.

[Get help](https://getcateo.com/support) · [Privacy policy](https://getcateo.com/privacy) · [Terms of use](https://docs.getcateo.com/terms)

## License scope

The [MIT License](LICENSE) covers the public connector configuration and manifests, skill, documentation and publication workflow in this repository only. Tira Palos LLC retains the GetCateo name, trademarks, logos and other brand assets. No rights to those assets, hosted services, private backend software or user data are granted by this license.
