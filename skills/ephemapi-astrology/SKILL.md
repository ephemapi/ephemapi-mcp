---
name: ephemapi-astrology
description: Use EphemAPI MCP for requested ephemeris calculations, historical city resolution, Vedic and BaZi charts, relationship comparisons, SVG charts and PDF reports. Apply when those remote tools are connected and the user asks for those results.
---

# EphemAPI calculation workflow

The connector points to `https://api.ephemapi.com/mcp`. Use the connected client's live MCP tool list and schemas as the authority for current availability, parameters and results. Tool names can have a client-added namespace.

## Before a calculation

1. Identify the requested result and the inputs its live tool schema requires. Ask for missing inputs instead of inventing dates, locations or times.
2. For ambiguous locations, use `search_historical_cities` when available. Resolve city, region and country ambiguity before calculation; do not guess historical UTC offsets.
3. Preserve uncertainty. If birth time is unknown, pass `unknown_time: true` only when supported by the live schema. Do not invent a time or present time-dependent Ascendant, house or hour-pillar results as known. Explain when the requested result needs a known time.
4. Submit only the data required for the user's request. For a two-person comparison, request the second person's relevant inputs only when needed for that comparison.

## Choose the available tool

- `calculate_ephemeris_and_systems`: requested astronomical positions and supported chart systems.
- `calculate_dual_synastry`: a requested comparison using both sets of inputs.
- `render_vector_chart_svg`: a requested chart visualization.
- `create_white_label_pdf`: a specifically requested report. This creates an asynchronous job; use the returned job identifier and documented follow-up method. Do not guess a polling operation or claim a document is ready before the service returns that result.

These names describe the intended service interface; the live tool list determines what can be called. If a tool is absent or its schema differs, explain the limitation instead of fabricating a response.

## Present the result

- Separate tool-returned calculations from explanatory or traditional astrological interpretation.
- Preserve warnings, uncertainty and date/time assumptions from the response. Do not promise predictive certainty or imply that astrological interpretation is scientific evidence about a person.
- Use only returned chart/report links or artifacts. Do not invent URLs, calculation values or completion status.
- Handle login and authorization through the client's OAuth interface. Never ask the user to paste passwords, access tokens or client secrets into a conversation or repository.
- Service access and usage limits may apply. If authorization, quota or payment is required, report it accurately. Do not buy credits or start a subscription on the user's behalf.
