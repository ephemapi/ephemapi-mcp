# EphemAPI

Use the `ephemapi` remote MCP server when the user requests ephemeris calculations, Vedic or BaZi charts, relationship comparisons, SVG charts, or PDF reports supported by that server.

Follow `skills/ephemapi-astrology/SKILL.md`. Read the live tool schemas before using a tool. Ask for missing calculation inputs, keep an unknown birth time unknown, and distinguish computed values from interpretation. Only create a PDF when the user requests one.

Authentication belongs in the client's OAuth flow. Never request a password or access token in chat. Do not assume a tool call is free or that a plan includes it; surface any access or quota requirement returned by the service.
