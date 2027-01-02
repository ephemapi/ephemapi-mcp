# EphemAPI MCP connector

A small client-only connector for EphemAPI's remote MCP service at **https://api.ephemapi.com/mcp**. It contains native configuration for Gemini CLI extensions, Claude Code plugins, and the Grok Build / Cursor Agents Window plugin format, plus one shared usage skill.

The repository contains no calculation engine, backend source, bundled server, install script, shell hook, API key or static OAuth credential. The remote service is separately operated and governed by its own access requirements and terms.

## Client formats

| Client | Files it reads | Remote transport |
| --- | --- | --- |
| Gemini CLI | `gemini-extension.json`, `GEMINI.md`, `skills/` | Streamable HTTP through `url` with `type: http`, recommended by Gemini CLI 0.74.1 |
| Claude Code | `.claude-plugin/plugin.json`, `.mcp.json`, `skills/` | `type: http` plus `url` |
| Grok Build / Cursor Agents Window | `.cursor-plugin/plugin.json`, `mcp.json`, `skills/` | Remote `url`, using the client's transport detection |

Each native MCP configuration defines the same `ephemapi` service. Keep the filenames intact; these clients do not use the same transport field. Default component discovery loads the shared skill, so no duplicate inline MCP declarations are needed.

## Authentication and data

The manifests rely on the clients' documented OAuth discovery and authorization flow. No secret belongs in this repository. A usable EphemAPI account or service entitlement may be required. Review the requested access in the client and finish authentication in your browser.

When you request a calculation or report, the MCP client sends the relevant tool inputs to EphemAPI. These may include date, time and location, or the two sets of inputs required for a comparison. Only provide data needed for that request. The local repository itself has no storage or telemetry code. The client's behavior and the remote service's data handling are separate.

- [Service documentation](https://ephemapi.com/docs)
- [Zero-AGPL commercial & white-label license policy](https://ephemapi.com/policy/license)
- [No-login white-label PDF sample gallery (9 reports)](https://ephemapi.com/reports)
- [Privacy policy](https://ephemapi.com/privacy)
- [Terms of service](https://ephemapi.com/terms)
- Support: support@ephemapi.com

## Capabilities, observed languages & classical attribution

The five remote tools provide city lookup, calculations, relationship comparisons, SVG charts and PDF reports. The live `tools/list` response checked on **2027-01-02 UTC** advertises the following language enums:

| Tool | Advertised `lang` values |
| --- | --- |
| `search_historical_cities` | No `lang` parameter |
| `calculate_ephemeris_and_systems` | `en`, `es`, `pt`, `de`, `fr`, `zh-hant`, `zh-hans` |
| `calculate_dual_synastry` | `en`, `es`, `pt`, `de`, `fr`, `zh-hant`, `zh-hans` |
| `render_vector_chart_svg` | `en`, `es`, `pt`, `de`, `fr` |
| `create_white_label_pdf` | `en`, `es`, `pt`, `de`, `fr`, `zh-Hans`, `zh-Hant` |

The canonical seven-language identifiers are `en`, `es`, `pt`, `de`, `fr`, `zh-hant`, `zh-hans`. The PDF schema currently spells its Chinese enum values `zh-Hans` and `zh-Hant`; pass the values in each tool's live schema. The SVG schema still advertises five languages, so this connector does not claim seven-language SVG support.

[The retained remote schema snapshot](schemas/remote-tools-list.json) records the actual tool descriptions and input enums. It is documentation, not executable server code or proof of translated output. [server.json](server.json) contains Registry metadata for version 1.1.0; changing it does not deploy the remote service.

- Classical source separation in `calculate_dual_synastry`:
  - **36-Guna Ashtakoota & Nadi Parihara (cancellations)** cite *Muhurta Chintamani* Chapter 6 (`6.21, 6.24, 6.34-35, 6.37`) and return both subjects' exact sidereal Moon longitudes (DMS, Rashi, Nakshatra, Pada).
  - **Mangala / Kuja Dosha & traditional cancellation checks** are strictly separated and attributed to *Brihat Parashara Hora Shastra (BPHS)* `80.47-49` and *Jataka Parijata* `14.34`, using non-fatalistic, non-diagnostic astronomical framing.

## Official EphemAPI ecosystem & SDKs

| Resource | Purpose | Link |
| --- | --- | --- |
| Commercial & White-Label License | Zero-AGPL stack breakdown & resale rights | [ephemapi.com/policy/license](https://ephemapi.com/policy/license) |
| White-Label PDF Samples | 9 no-login multi-language sample PDFs | [ephemapi.com/reports](https://ephemapi.com/reports) |
| Python SDK (`ephemapi`) | Zero-dependency MIT Python 3.9+ SDK & DST guard | [ephemapi/ephemapi-python](https://github.com/ephemapi/ephemapi-python) |
| TypeScript / JS SDK (`@ephemapi/sdk`) | Zero-runtime-dependency ESM/CJS SDK & MCP config helper | [ephemapi/ephemapi-js](https://github.com/ephemapi/ephemapi-js) |
| PHP SDK (`ephemapi/sdk`) | Strict PHP 8.1+ zero-AGPL SDK for WooCommerce & PHP | [ephemapi/sdk-php](https://github.com/ephemapi/sdk-php) |
| Open Ephemeris Benchmark | 50 reproducible MIT boundary fixtures (DE440s + IANA DST) | [ephemapi/astrology-ephemeris-benchmark-2027](https://github.com/ephemapi/astrology-ephemeris-benchmark-2027) |

### Official SDK installation

The public package indexes returned version **1.1.0** for all three SDKs on **2027-01-02 UTC**. These SDKs call the REST API; installing one is separate from installing this MCP connector.

```bash
# Python
pip install ephemapi

# Node.js / TypeScript
npm install @ephemapi/sdk

# PHP
composer require ephemapi/sdk
```

- Python package: https://pypi.org/project/ephemapi/
- Node.js package: https://www.npmjs.com/package/@ephemapi/sdk
- PHP package: https://packagist.org/packages/ephemapi/sdk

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

This is client-package version **1.1.0**. On **2027-01-02 UTC**, the public remote endpoint returned all five tool schemas through `tools/list`, and the three public SDK package indexes returned version 1.1.0. No calculation or PDF job was created for this metadata check. The observations above describe advertised inputs, not a fresh end-to-end result in every language.

### Historical client verification

The following checks were performed on **2026-12-31 UTC** using client-package **1.0.1**; the remote server reported version **1.0.0** at that time. They have not been rerun for this documentation release.

| Check | Observed result |
| --- | --- |
| Public package | Exactly 11 client files; JSON, layout, endpoint, local-path and credential checks passed. No backend implementation, executable hook or credential is included. |
| Gemini CLI validation | Official `@google/gemini-cli` **0.74.1**, `extensions validate .`: **exit 0, no warnings**. The manifest uses the current `type: http` and `url` configuration. This is validation, not a Gemini installation or in-app tool test. |
| Real MCP client | Official `@modelcontextprotocol/sdk` **1.32.3**, Streamable HTTP, **09:11:02–09:12:42 UTC**. OAuth metadata 200; public dynamic registration 201; browser approval with PKCE S256; token exchange 200; scope `ephem:read`; initialization and full one-page **5-tool** list passed. |
| Actual tool call | One successful `search_historical_cities` call with `{"q":"London","country_code":"GB","limit":1}` returned HTTP **200**, `isError=false`, city **London**, IANA zone **Europe/London**, coordinates **51.5085, -0.1257**. The live schema marks this lookup as zero quota cost. No calculation or PDF job was created. |
| Non-browser access | After a narrowly scoped Cloudflare Browser Integrity Check exception, three rounds across seven UA strings (six client families, with node-fetch and undici separately) returned **200 JSON** on both API discovery endpoints and **405 / Allow: POST** on GET `/mcp`. All seven anonymous initializations returned 200; all seven unauthenticated protected calls returned **401** with `WWW-Authenticate` pointing to resource metadata. **Zero API-host 403s** in these checks. |

The default Python urllib UA still receives Cloudflare 1010 / HTTP 403 on the separate `ephemapi.com` authorization discovery host. The applied exception covers only `api.ephemapi.com` and the specified MCP/API/OAuth/discovery paths. The successful SDK OAuth test used its normal Node HTTP transport; this does not establish that all OAuth clients or networks work. Earlier invalid-credential and network failures remain distinct from the later successful OAuth session.

OAuth discovery advertises authorization-code and refresh-token grants, PKCE S256, dynamic client registration (DCR) and client ID metadata documents (CIMD). **DCR plus PKCE was tested; CIMD and refresh-token paths were not tested.** Tokens and PKCE secrets were held only in memory; the test client and loopback callback listener were closed afterward.

The current advertised language enums are listed above. Seven-language PDF output and SVG output in Chinese were not generated during the 2027-01-02 metadata check.

Grok Build, Cursor and Claude application installation/authentication have **not** been verified. SDK success does not justify a marketplace's “tested locally and in-app” declaration. Marketplace acceptance and account eligibility remain separate from these checks.

The [Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0/servers/com.ephemapi%2Fephemapi/versions/latest) was updated to **1.1.0** at **19:15:01 UTC on 2027-01-02** and independently read back as **active / latest**. The published metadata matches [server.json](server.json), including the two seven-language calculation enums, the five-language SVG enum and the PDF enum's original capitalization. Its language tables are a static publication snapshot, independent of the remote server code. GitHub MCP curation, Gemini Gallery discovery and Grok/Cursor marketplace acceptance are separate outcomes and are not claimed here.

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
