---
name: spatial-mcp-worker
description: Remote Cloudflare Workers MCP server (Streamable HTTP 2025-03-26) for CVT RB v2 link budgets, EDID inspection and patching, quirk lookups and lenticular shader optics; metered tools are paid per call with x402, a Polar license key or an API key.
---

# Spatial MCP Worker 0.2.0

Stateless JSON-RPC 2.0 over Streamable HTTP (`2025-03-26`) on Cloudflare Workers. Pure computation: no hardware access.

## Connect & Quick Start

- **Hosted endpoint**: `https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp`
- **Live Browser Workbench**: `https://www.raymonddeoliveira.com/software#workbench`
- **Claude Code**: `claude mcp add --transport http spatial-mcp https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp`
- **Free 1-shot check (`spatial_link_budget`, no auth)**:
  ```sh
  curl -fsS 'https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp' \
    -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
    --data '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"spatial_link_budget","arguments":{"width":3840,"height":1080,"refresh_hz":60,"link":"usbc-4lane-hbr3"}}}'
  ```

## Endpoints

- `GET /health` (HEAD too): status, version, protocol version; `configWarnings` lists ignored `PRICE_*` values.
- `GET /.well-known/mcp/server-card.json` (HEAD too): tool catalog with prices in micro-dollars.
- `POST /mcp`: one request, or a batch of up to 50. Other methods on `/mcp` get 405 with `Allow: POST, OPTIONS`.

## Tools

| Tool | Tier | Default price | Purpose |
|---|---|---|---|
| `spatial_list_quirks` | Free | $0 | Quirk profiles for XREAL, VITURE, Rokid, RayNeo, Samsung Odyssey 3D, LG HDMI 3D |
| `spatial_link_budget` | Free | $0 | CVT RB v2 timing (clock to 0.001 MHz by default, `precision: "khz10"` for the DTD unit) checked against 15 HDMI/DP/USB-C links, DSC 1.2 8 bpp floor |
| `spatial_edid_inspect` | Metered | $0.005 per successful call | Decode a base64 or hex EDID 1.4 / CTA-861 EDID; DisplayID blocks are detected, not decoded |
| `spatial_edid_patch` | Metered | $0.01 per successful call | Add a 3840x1080 Full-SBS timing at 60 or 120 Hz (`full-sbs-1080p`, `full-sbs-1080p-120`) or remove YCbCr advertising (`force-rgb444`); returns the EDID and a macOS override plist |
| `spatial_lenticular_optics` | Metered | $0.005 per successful call | Slanted-lenticular shader uniforms from sheet LPI, slant and viewer position |

## Calling rules for agents

- Send only the arguments in the tool's `inputSchema`. Unknown names, wrong types and out-of-range values come back as
  `result.isError: true` naming the argument. Such failures are answered before any payment step and cost nothing.
- No credential on a metered tool: HTTP 402, JSON-RPC error `402`, `error.data.paymentChallenge`, and a base64
  `PAYMENT-REQUIRED` header (x402 v2).
- x402: resend the same request with `PAYMENT-SIGNATURE: <base64 x402 v2 payload>`. Success carries a
  `PAYMENT-RESPONSE` receipt. A 402 with `error.data.settlement: "rejected"` means nothing was taken. HTTP 502 with
  error `-32002` and `paymentMayHaveBeenTaken: true` means the settlement is unconfirmed: check the transfer before
  paying again. x402 is refused inside a batch.
- Polar: `X-Polar-License-Key: <key>`. API key: `Authorization: Bearer <key>`. Both work inside batches.
- `WWW-Authenticate: Payment` on a 402 restates the x402 amount; Stripe MPP is not implemented.
