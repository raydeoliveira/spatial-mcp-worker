# spatial-mcp-worker

Check whether a display mode fits an HDMI, DisplayPort or USB-C link. The five hosted MCP tools also decode and patch EDID files and calculate lenticular shader settings. They never change your display or write to hardware.

[![raydeoliveira/spatial-mcp-worker MCP server](https://glama.ai/mcp/servers/raydeoliveira/spatial-mcp-worker/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/spatial-mcp-worker)

## Try a display link budget

[Try the 120 Hz example](https://www.raymonddeoliveira.com/software#example=sp-overflow-120), then change the refresh rate to 60 Hz. Both calculations are free. **Copy example link** shares the original 120 Hz settings.

Open the [Spatial example](https://www.raymonddeoliveira.com/software#spatial-example), expand **Connect MCP, run sample, or view specs**, then select **Calculate link budget**. At 3840 × 1080 and 60 Hz, the signal uses 6.271 Gbps of a four-lane HBR3 USB-C link’s 25.92 Gbps.

You can also run this free check with curl. No key is required.

```sh
curl -q -fsS --max-time 15 'https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp' \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"spatial_link_budget","arguments":{"width":3840,"height":1080,"refresh_hz":60,"link":"usbc-4lane-hbr3"}}}'
```

Look for `fits: true` and `utilizationPct: 24.2` in `result.structuredContent`. This checks bandwidth. Your display and adapter must also support the requested mode.

## Find a display profile

Search the built-in catalog for a model before sending an EDID. This lookup is free and takes only a search term.

```sh
curl -q -fsS --max-time 15 'https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp' \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"spatial_list_quirks","arguments":{"query":"xreal"}}}'
```

The catalog returns one match, `xreal-full-sbs`, with `recommendedLink` set to `usbc-4lane-hbr3`. Use that link in the bandwidth check above. A response with `count: 0` means the catalog found no matching profile.

## Connect a client

Connect an MCP client to `https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp` using Streamable HTTP. For Claude Code, run `claude mcp add --transport http spatial-mcp https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp`.

`spatial_link_budget` and `spatial_list_quirks` are free. EDID inspection and lenticular optics cost $0.005 per call. EDID patching costs $0.01 per call. If you already have a qualifying key, store it as the secret header `X-Polar-License-Key` in your MCP client. The [$49 Spatial bundle](https://buy.polar.sh/polar_cl_KTtCY3iQC4bzjqp93aC6LCog8UZqzZzuDgkAs3BvF74?utm_source=github&utm_medium=listing&utm_campaign=spatial-bundle&utm_content=readme&utm_term=en) includes keys for EdidSmith, xrctl, DepthPipe and GlassWeave. StereoWeave is sold separately. [Live tool prices](https://spatial-mcp-worker.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.raydeoliveira%2Fspatial-mcp-worker/versions/latest)

From your project directory, run `npx skills add raydeoliveira/spatial-mcp-worker` to install the [agent reference](SKILL.md) for display timing and link budgets. To run a calculation, connect your MCP client to the hosted endpoint above.

## What it does / does not do

| Does | Does not |
|---|---|
| CVT 1.2 RB v2 timing (V back porch 6, V sync 8, clock rounded down to 0.001 MHz) and a fit check against 15 HDMI, DisplayPort and USB-C link rates; DSC 1.2 at 3:1 with an 8 bpp floor; YCbCr 4:2:2 on HDMI costs 24 bits per pixel | Drive USB-HID glasses, DDC/CI monitors or GPUs: use the local `edidsmith`, `xrctl`, `depthpipe` and `glassweave` tools |
| Decode EDID 1.4 base blocks and CTA-861 extensions: detailed timings, HDMI `3D_present`, HF-EEODB block count, quirk match | Decode DisplayID extension blocks: they are only detected (`hasDisplayID`) |
| Patch an EDID: add a 3840x1080 Full-SBS detailed timing at 60 or 120 Hz and widen the 0xFD range limits to cover it, or remove YCbCr advertising (`force-rgb444`); returns the EDID and a macOS display-override plist | Write HDMI 3D frame-packing blocks (`hdmi-3d-framepack` exists only in the local `edidsmith` CLI) |
| Lenticular uniforms: lens pitch along a pixel row = (ppi / LPI) * sqrt(1 + slope^2) | Claim results on physical hardware: every test uses hand-built EDID fixtures and stubbed services |

## Tools

| Tool | Default price | Purpose |
|---|---|---|
| `spatial_list_quirks` | free | EDID quirk profiles for XREAL, VITURE, Rokid, RayNeo, Samsung Odyssey 3D, LG HDMI 3D |
| `spatial_link_budget` | free | CVT RB v2 timing plus link fit; `precision: "khz10"` gives the clock a detailed timing can store |
| `spatial_edid_inspect` | $0.005 per successful call | Decode and checksum an EDID given as base64 or hex |
| `spatial_edid_patch` | $0.01 per successful call | `full-sbs-1080p`, `full-sbs-1080p-120` or `force-rgb444` |
| `spatial_lenticular_optics` | $0.005 per successful call | Pitch, phase and eye-tracked phase shift |

Arguments are checked against each tool's advertised input schema; an unknown name, a wrong type or a value outside
the stated enum or range is rejected by name. Prices come from `PRICE_*_USD_MICROS` (whole micro-dollars only; any
other value keeps the default and appears under `configWarnings` in `GET /health`).

## Paying for metered tools

A metered call without credentials returns HTTP 402 with a base64 `PAYMENT-REQUIRED` challenge (and `WWW-Authenticate: Payment`) before validation. When credentials are present, bad arguments or invalid EDID inputs return `isError` without settlement. Otherwise one of these must verify:

1. **x402 v2.** Without credentials the reply is HTTP 402 with a base64 `PAYMENT-REQUIRED` challenge (USDC on Base by
   default). Retry with `PAYMENT-SIGNATURE` (or `X-PAYMENT`, or `Authorization: Payment <payload>`). The worker verifies
   the payment, settles it, and only then returns the result with a `PAYMENT-RESPONSE` receipt. If the facilitator
   rejects the settlement, the reply is 402 and the result is withheld; nothing was taken. If the settlement gets no
   definite answer, the reply is HTTP 502 with JSON-RPC error `-32002` and `paymentMayHaveBeenTaken: true`: check the
   transfer before paying again. x402 is not accepted inside a JSON-RPC batch.
2. **Polar license key** in `X-Polar-License-Key`, validated against Polar organization
   `e00cbb5a-4317-4193-950c-10f7ec4dcd90`. Set `POLAR_BENEFIT_ID` to accept only keys of given benefits.
3. **API key** in `Authorization: Bearer <key>`, compared in constant time with the keys in the `API_KEYS_CSV` secret.

A 402 also carries `WWW-Authenticate: Payment` with the same network, asset and amount. That header is a hint only:
Stripe MPP credentials are not verified.

## Example

The [display link-budget request above](#try-a-display-link-budget) returned this `result.structuredContent` in a local test of version 0.2.0 (shortened).

```json
{
  "link": "usbc-4lane-hbr3",
  "rawRequiredGbps": 6.271,
  "bitsPerPixel": 24,
  "fits": true,
  "timing": { "refreshHz": 60, "pixelClockKHz": 261307, "hBlank": 80, "vBlank": 31, "hFrontPorch": 8, "hSyncWidth": 32, "vFrontPorch": 17, "vSyncWidth": 8 },
  "recommendation": "Fits usbc-4lane-hbr3 uncompressed (24.2% utilization)."
}
```

`spatial_edid_inspect` on a valid EDID without credentials, with `X402_PAY_TO_ADDRESS` set, answers HTTP 402 with
`WWW-Authenticate: Payment realm="spatial-mcp-worker", network="eip155:8453", asset="0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913", amount="5000"`.
`GET /mcp` answers 405 with `Allow: POST, OPTIONS`.

## Run the tests (development source tree)

The public repository contains the [agent reference](SKILL.md), the [MCP manifest](server.json), and service documentation. The Worker tests and deployment commands require the development source tree. The hosted Worker runs version 0.2.0 with shared Cloudflare Secrets Store billing bindings.

```bash
node --test tests/*.test.ts
```

54 tests and no dependencies to install. Measured on Node v25.9.0, which runs the TypeScript sources directly.

## Deploy from the development source tree (Cloudflare Workers)

`wrangler.jsonc` binds `METER_KV` to an existing KV namespace and sets the public vars (Polar organization, x402
network and asset, `PUBLIC_BASE_URL`). The secrets are set once; `wrangler deploy` is the `deploy` script in
`package.json`:

```bash
wrangler secret put API_KEYS_CSV
wrangler secret put X402_PAY_TO_ADDRESS
wrangler secret put X402_FACILITATOR_URL    # e.g. https://facilitator.payai.network
wrangler secret put CDP_API_KEY_ID          # optional: with CDP_API_KEY_SECRET, switches to the Coinbase CDP facilitator
wrangler secret put CDP_API_KEY_SECRET
wrangler deploy
```

`POLAR_BENEFIT_ID` (optional, comma-separated) can be set as a var or a secret.

## Metering and KV use

- Billed calls and settlements without a definite answer: one KV record each, `meter:<day>:<tool>:<uuid>`, kept 30 days.
- Free tools, failed calls and refused settlements: counted in memory per isolate and written to
  `meter:tally:<day>:<isolate>` at most every 10 minutes. Counts not yet written are lost when an isolate is evicted.
- Each of these calls is also logged as `mcp_meter_event`. Calls refused with 402 for a missing or invalid credential
  are not metered.
- Polar answers: granted keys are cached 5 minutes (never past their expiry), rejected keys 60 seconds; outages are not
  cached. A KV error is logged and never changes an access decision.

## Architecture

Ports and adapters: `src/index.ts` and `src/adapters/` call `src/core/`, which depends only on `src/ports/` and
`src/domain/`. No runtime dependencies. The only state kept between requests is the unbilled-call tally above. Request
bodies are capped at 256 KiB (HTTP 413). Changes are listed in `CHANGELOG.md`.

## License

Proprietary, commercial edition. The commercial licence is `COMMERCIAL_LICENSE.md` in the public GitHub repository, where `LICENSE` is the MIT licence for the documentation, manifests and skill files.
