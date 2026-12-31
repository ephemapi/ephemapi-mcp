# EphemAPI MCP connector

A small client-only connector for EphemAPI's remote MCP service at **https://api.ephemapi.com/mcp**. It contains native configuration for Gemini CLI extensions, Claude Code plugins, and the Grok Build / Cursor Agents Window plugin format, plus one shared usage skill.

The repository contains no calculation engine, backend source, bundled server, install script, shell hook, API key or static OAuth credential. The remote service is separately operated and governed by its own access requirements and terms.

## Client formats

| Client | Files it reads | Remote transport |
| --- | --- | --- |
| Gemini CLI | `gemini-extension.json`, `GEMINI.md`, `skills/` | Streamable HTTP through `httpUrl` |
| Claude Code | `.claude-plugin/plugin.json`, `.mcp.json`, `skills/` | `type: http` plus `url` |
| Grok Build / Cursor Agents Window | `.cursor-plugin/plugin.json`, `mcp.json`, `skills/` | Remote `url`, using the client's transport detection |

Each native MCP configuration defines the same `ephemapi` service. Keep the filenames intact; these clients do not use the same transport field. Default component discovery loads the shared skill, so no duplicate inline MCP declarations are needed.

## Authentication and data

The manifests rely on the clients' documented OAuth discovery and authorization flow. No secret belongs in this repository. A usable EphemAPI account or service entitlement may be required. Review the requested access in the client and finish authentication in your browser.

When you request a calculation or report, the MCP client sends the relevant tool inputs to EphemAPI. These may include date, time and location, or the two sets of inputs required for a comparison. Only provide data needed for that request. The local repository itself has no storage or telemetry code. The client's behavior and the remote service's data handling are separate.

- [Service documentation](https://ephemapi.com/docs)
- [Privacy policy](https://ephemapi.com/privacy)
- [Terms of service](https://ephemapi.com/terms)
- Support: support@ephemapi.com

## Local use and verification

For Gemini CLI, from this repository's root, the documented local workflow is:

```text
gemini extensions validate .
gemini extensions install .
```

Installation is an explicit user action and changes the client's installed extensions. After restarting Gemini CLI, use its MCP status and authentication controls to connect. The extension name is `ephemapi-mcp`, matching the public repository [ephemapi/ephemapi-mcp](https://github.com/ephemapi/ephemapi-mcp). The MCP server identifier stays `ephemapi`. Install the published extension with `gemini extensions install https://github.com/ephemapi/ephemapi-mcp`.

The Claude Code compatibility files can be statically checked with `claude plugin validate . --strict`. They are retained for compatibility only; Claude directory submission is currently paused. This package is not a claude.ai Connectors Directory approval or a desktop extension bundle.

For Grok Build / Cursor Agents Window, follow the current official [local plugin testing guide](https://docs.grok.com/build/agents-window/plugins#test-plugins-locally) and [plugin reference](https://docs.grok.com/build/agents-window/reference/plugins). This repository uses the documented `.cursor-plugin` format. It does not establish availability in consumer Grok, Grok Bot, a Terminal UI, hosted agents or any marketplace.

Before saying a client works, verify an actual import, OAuth login, tool discovery and a user-authorized tool call inside that client. PDF job creation needs a separate user request and appropriate service access. Do not check a submission form's “tested locally and in-app” declaration until those tests have actually passed.

## Validation status

Checked on **2026-12-31 UTC**. This is client-package version **1.0.1**; the remote server currently reports version **1.0.0**.

- Static JSON, file layout, endpoint consistency, local path and credential checks were performed on the 11-file package.
- The official **MCP TypeScript SDK 1.32.3** connected using Streamable HTTP, completed initialization and retrieved the full tool list: one page, **5 tools**, at **09:06:04 UTC**. The server permits anonymous initialization and discovery; these successes do not establish authentication.
- An earlier attempt to call `search_historical_cities` with an existing test credential was rejected with **HTTP 401 / INVALID_API_KEY**. No successful tool invocation or browser OAuth authorization is claimed yet. No calculation or PDF job was created.
- Repeated non-browser probes identified HTTP 403 / Cloudflare 1010 for the default Python urllib user agent. A narrowly scoped Browser Integrity Check exception has been applied to the API host's MCP, OAuth, API and discovery paths; post-change multi-client checks are in progress. The separate authorization-server host is outside that rule.
- Gemini CLI, Grok Build and Cursor application installation/authentication have **not** been verified. SDK protocol evidence does not replace in-app plugin tests or justify a marketplace's in-app “Tested” declaration.

The remote tools are `search_historical_cities`, `calculate_ephemeris_and_systems`, `calculate_dual_synastry`, `render_vector_chart_svg` and `create_white_label_pdf`. The live PDF schema advertises **en, es, pt, de, fr, zh-Hans, zh-Hant**; the calculation and SVG language parameters still advertise five languages. Seven-language output generation has not been tested in this check.

OAuth discovery advertises authorization-code and refresh-token grants, PKCE S256, dynamic client registration and client ID metadata documents. These declarations are not evidence that both authorization paths have been tested end to end.

Marketplace acceptance and account eligibility remain separate from package validation.

## Gemini extension gallery

The official [release guide](https://geminicli.com/docs/extensions/releasing/) says a gallery candidate must have:

1. A public GitHub repository.
2. The `gemini-cli-extension` topic in its About section.
3. `gemini-extension.json` at the repository root.

The gallery crawls tagged repositories daily and lists extensions that pass validation. GitHub Code Search indexing can delay discovery. The guide discusses checking indexing after 24–48 hours; it does not guarantee listing within 1–3 days. Publishing a Gemini CLI extension does not submit a Google Connected Apps preview application.

## Source references

- [Gemini extension reference](https://geminicli.com/docs/extensions/reference/)
- [Gemini MCP transport and OAuth](https://geminicli.com/docs/tools/mcp-server/)
- [Claude plugin manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference)
- [Claude MCP reference](https://code.claude.com/docs/en/mcp)
- [Grok Build plugin reference](https://docs.grok.com/build/agents-window/reference/plugins)
- [Grok Build MCP reference](https://docs.grok.com/build/agents-window/mcp)

## License

The client configuration and documentation are MIT licensed; see [LICENSE](LICENSE). This license does not include EphemAPI's remote server, backend source or service access. It does not grant rights to use EphemAPI branding to imply endorsement. `assets/logo.svg` is EphemAPI branding supplied with the connector.
