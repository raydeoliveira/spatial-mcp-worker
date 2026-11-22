---
name: spatial-mcp-worker
description: Remote Cloudflare Workers Streamable HTTP MCP oracle for Spatial 3D Display CVT-RB2 link-budgeting, EDID inspection/patching, quirk lookups, and lenticular shader optics with per-call x402/MPP, Polar Pro, and API-key metering.
---

# Spatial MCP Worker

Remote Streamable HTTP MCP server (`2025-03-26`) running on Cloudflare Workers.

## Endpoints

- `GET /health` — Worker health and protocol version.
- `GET /.well-known/mcp/server-card.json` — Machine-readable tool catalog and per-call pricing.
- `POST /mcp` — Stateless JSON-RPC 2.0 Streamable HTTP MCP endpoint.

## Tools

| Tool | Tier | Price | Purpose |
|---|---|---|---|
| `spatial_list_quirks` | Free | \$0 | Query XREAL, VITURE, Rokid, RayNeo, Odyssey 3D, and OLED/projector quirk profiles |
| `spatial_link_budget` | Free | \$0 | Solve VESA CVT-RB2 timing across 15 HDMI/DP/USB-C link standards with DSC 1.2 8 bpp floor |
| `spatial_edid_inspect` | Metered | \$0.005/call | Decode base64/hex EDID 1.4/CTA-861/DisplayID binaries and match quirks |
| `spatial_edid_patch` | Metered | \$0.01/call | Synthesize VESA-conformant Full-SBS 1080p60/120 or RGB 4:4:4 EDID + macOS plist |
| `spatial_lenticular_optics` | Metered | \$0.005/call | Compute dynamic eye-tracked slanted-lenticular shader calibration uniforms |

## Authentication for Metered Tools

1. **Per-call HTTP 402 (x402 / Stripe MPP)**: Unpaid calls return HTTP `402` with `PAYMENT-REQUIRED` JSON and `WWW-Authenticate: Payment`. Retry with `PAYMENT-SIGNATURE`.
2. **Polar.sh Pro Perpetual Key**: Pass `X-Polar-License-Key: <KEY>` (validated against Polar org `e00cbb5a-4317-4193-950c-10f7ec4dcd90`).
3. **Bearer API Key**: Pass `Authorization: Bearer <TOKEN>` (verified via Web Crypto SHA-256 constant-time comparison).
