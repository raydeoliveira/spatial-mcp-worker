# Spatial MCP Worker

Check display link bandwidth, inspect or patch EDID data, and calculate lenticular shader uniforms over HTTPS (`Streamable HTTP MCP 2025-03-26`, version `0.2.0`).

[Product Hub](https://www.raymonddeoliveira.com/software#spatial-mcp-worker) · [Glama Connector](https://glama.ai/mcp/connectors/io.github.raydeoliveira/spatial-mcp-worker) · [Glama Server](https://glama.ai/mcp/servers/raydeoliveira/spatial-mcp-worker) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.raydeoliveira%2Fspatial-mcp-worker/versions/latest) · [Spatial 3D Bundle ($49)](https://buy.polar.sh/polar_cl_KTtCY3iQC4bzjqp93aC6LCog8UZqzZzuDgkAs3BvF74)

## Try a display link budget

Connect an MCP client to `https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp` using Streamable HTTP, or use curl to check whether 3840 × 1080 at 60 Hz fits a four-lane HBR3 USB-C link (free, no credentials required):

```sh
curl -fsS 'https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp' \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"spatial_link_budget","arguments":{"width":3840,"height":1080,"refresh_hz":60,"link":"usbc-4lane-hbr3"}}}'
```

Measured `result.structuredContent` (shortened):

```json
{
  "link": "usbc-4lane-hbr3",
  "rawRequiredGbps": 6.271,
  "bitsPerPixel": 24,
  "fits": true,
  "timing": { "refreshHz": 60, "pixelClockKHz": 261307, "hBlank": 80, "vBlank": 31 },
  "recommendation": "Fits usbc-4lane-hbr3 uncompressed (24.2% utilization)."
}
```

### Connect from Claude Code or install the agent skill

```bash
claude mcp add --transport http spatial-mcp-worker https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp
npx skills add raydeoliveira/spatial-mcp-worker
```

## Tools & Pricing

| Tool | Tier | Price | Purpose |
|---|---|---|---|
| `spatial_list_quirks` | Free | `$0` | EDID quirk profiles for XREAL, VITURE, Rokid, RayNeo, Samsung Odyssey 3D, LG HDMI 3D |
| `spatial_link_budget` | Free | `$0` | CVT 1.2 RB v2 timing + link fit across 15 HDMI/DP/USB-C rates with DSC 1.2 (8 bpp floor) |
| `spatial_edid_inspect` | Metered | `$0.005`/call | Decode and checksum base64/hex EDID 1.4 + CTA-861 blocks and quirk matches |
| `spatial_edid_patch` | Metered | `$0.01`/call | Synthesize `full-sbs-1080p`, `full-sbs-1080p-120`, or `force-rgb444` EDID + macOS override plist |
| `spatial_lenticular_optics` | Metered | `$0.005`/call | Slanted-lenticular lens pitch, phase, and eye-tracked phase-shift uniforms |

Metered calls compute and validate arguments first (`isError: true` never bills). Unlock metered tools via:
- **x402 v2 (Base Mainnet USDC)**: send `PAYMENT-SIGNATURE` after receiving the HTTP `402` `PAYMENT-REQUIRED` challenge (`/verify` before delivery, `/settle` only on success).
- **Polar Pro license key**: pass `X-Polar-License-Key` from any Spatial Pro product (`EdidSmith`, `xrctl`, `DepthPipe`, `GlassWeave`, `StereoWeave`, or the [$49 Spatial 3D Wedge Complete Bundle](https://buy.polar.sh/polar_cl_KTtCY3iQC4bzjqp93aC6LCog8UZqzZzuDgkAs3BvF74)).
- **Bearer API key**: pass `Authorization: Bearer <key>`.

Live endpoints: `GET /health`, `GET /.well-known/mcp/server-card.json`, `POST /mcp` (stateless JSON-RPC 2.0, batches up to 50 messages; `GET /mcp` returns `405` with `Allow: POST, OPTIONS`).

## What It Does / Does Not Do

- **Does**: Pure-compute CVT-RB2 link-budgeting, EDID 1.4/CTA-861 binary inspection, VESA-conformant Full-SBS/RGB 4:4:4 EDID patching + macOS plist synthesis, quirk lookups, and slanted-lenticular shader calibration math over Streamable HTTP MCP.
- **Does Not**: Touch local USB-HID glasses, DDC/CI displays, Metal/Vulkan GPUs, or CoreML ANE — install the local `edidsmith`, `xrctl`, `depthpipe`, `glassweave`, or `stereoweave` binaries for hardware execution.

## Repository contents

This public repository contains the [agent reference](SKILL.md), the [MCP manifest](server.json), the [changelog](CHANGELOG.md), and service documentation. The Worker development source tree and test suite live in a private repository.

## License

Documentation, packaging manifests, Dockerfiles, and skill files in this public distribution repository are licensed under the [MIT License](LICENSE). Compiled release binaries, private source code, and hosted Pro/API services remain proprietary under [COMMERCIAL_LICENSE.md](COMMERCIAL_LICENSE.md).
