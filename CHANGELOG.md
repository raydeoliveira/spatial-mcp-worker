# Changelog

## 0.2.0 — 2026-11-30

Deployed live to `https://spatial-mcp-worker.raymond-deoliveira.workers.dev` with Cloudflare Secrets Store shared billing bindings (`API_KEYS_CSV`, `X402_PAY_TO_ADDRESS`, `X402_FACILITATOR_URL`), live Polar Spatial Bundle checkout URL, and 5-product Spatial Pro benefit pinning (`EdidSmith`, `xrctl`, `DepthPipe`, `GlassWeave`, `StereoWeave`). Verified with `node --test tests/*.test.ts` (56 tests, including async Secrets Store and fail-closed regression tests).

### Paid calls (x402)

- The tool now runs before the paywall. A call with bad arguments, an undecodable EDID, or a mode the link cannot
  carry gets an `isError` result (HTTP 200) without any request to Polar or the x402 facilitator, and is not billed.
  In 0.1.0 the payment was verified and settled first, so a call that then failed had already been paid for.
- Verifying and settling are separate calls (`verifyPayment`, `settlePayment` replace `verifyAndSettlePayment`).
  `/verify` runs when access is checked; `/settle` runs only once a result exists.
- A settlement the facilitator rejects (`success: false` or HTTP 4xx) returns HTTP 402, JSON-RPC error `402` with
  `data.settlement: "rejected"` and a fresh challenge; the result is withheld and no payment was taken.
- A settlement without a definite answer (network error after the request left, no answer within 15 s, HTTP 5xx, or
  HTTP 200 without `success`) returns HTTP 502, JSON-RPC error `-32002`, `data.settlement: "indeterminate"`,
  `data.paymentMayHaveBeenTaken: true` and no `PAYMENT-REQUIRED` header; the result is withheld and the call is kept in
  KV for reconciliation.
- `/verify` times out after 10 s and `/settle` after 15 s, each with its own timer (0.1.0: one 12 s timer for both).
- Facilitator exception text is written to the log (`x402_facilitator_problem`), never into a response. Only short
  reason codes such as `insufficient_funds` are passed on. 0.1.0 returned the exception message in the 402 reason.
- x402 is refused inside a JSON-RPC batch; that entry gets a 402 error asking for a single request.

### Free tier, Polar keys and KV

- A KV error while reading or writing the Polar cache is logged and ignored. In 0.1.0 a failed cache write turned a
  granted key into a 402, and a failed read ended the request with HTTP 500.
- Keys Polar rejects (unknown key, status other than `granted`, expired, other product) are cached for 60 s. Polar
  outages (HTTP 429 or 5xx, network errors, a body that is not a JSON object) are not cached and are reported as
  "unavailable" without the error text.
- Granted keys are cached for 300 s, never past `expires_at`, and not at all when they expire within 60 s.
- An `expires_at` that is present but is not a date string rejects the key (0.1.0 accepted it).
- New optional `POLAR_BENEFIT_ID` (comma-separated): when set, a key must carry one of these `benefit_id` values.
- Polar cache entries are now `polar:v2:<hash of org, benefit pin and key>`; 0.1.0 entries expire on their own.
- Free tools, failed calls and refused settlements no longer write a KV record per call. Each isolate counts them per
  UTC day and tool in memory and writes `meter:tally:<day>:<isolate>` at most every 10 minutes, plus once for the
  finished day at the first call of the next one. Billed calls and indeterminate settlements still get one record each.
  Every metered call is still logged as `mcp_meter_event`.
- Meter events: `priceUsdMicros` is 0 unless the call was billed, `authMethod` can be `none`, and x402 events carry
  `settlement`.
- Inside a batch, Polar is asked about a license key once per request.

### CVT RB v2 timing (`spatial_link_budget`, `spatial_edid_patch`)

- V back porch is 6 lines, V sync 8, V front porch is V blank minus 14 (at least 1). 0.1.0 fixed the front porch at 1,
  which put V sync at lines 1081-1089 of a 1080-line mode instead of 1097-1105.
- The pixel clock rounds down, as CVT requires (0.1.0 rounded up). `precision` now defaults to `khz1`, the CVT RB v2
  step of 0.001 MHz (0.1.0 defaulted to `khz10`); `khz10` floors to the 10 kHz unit a detailed timing stores.
  The floor is taken in integer arithmetic on the refresh rate as written (59.94 is 5994/100), so binary rounding
  cannot move the clock by 1 kHz: 1920x1080@37.66 is 82.852 MHz and 5269x241@127.443 is 175.194 MHz.
- Results: 1920x1080@60 is 133.320 MHz, H 1920 1928 1960 2000, V 1080 1097 1105 1111; 3840x2160@60 is 522.614 MHz,
  V 2160 2208 2216 2222 (0.1.0: 522.615 MHz); 3840x1080@60 is 261.307 MHz, 261.300 MHz in a detailed timing (0.1.0
  reported 261.310 by default).
- `ntsc: true` applies 1000/1001 to the pixel clock only; the vertical timing is that of the nominal rate (0.1.0
  computed the whole timing at the reduced rate).
- `refreshHz` is reported to 0.001 Hz (0.1.0: 0.01 Hz).

### Link budget

- On `hdmi-*` links YCbCr 4:2:2 is carried in the 24-bit container at the pixel clock at any depth (0.1.0: 2 x bpc).
  3840x2160@100 4:2:2 on `hdmi-2.0` now needs 21.309 Gbps and does not fit (0.1.0: 14.206 Gbps, fits).
- `bpc: 6` is rejected on `hdmi-*` links. The result carries `bitsPerPixel`.

### EDID

- HDMI VSDB `3D_present` is read at payload byte 9 plus 2 for each latency pair present, only when `HDMI_Video_present`
  is set and only inside the data block (0.1.0 always read byte 9).
- The Full-SBS patch widens the 0xFD range limits (vertical and horizontal rates as well as the pixel clock) to cover
  the new mode, honouring the EDID 1.4 +255 offset flags; 0.1.0 raised only the pixel clock.
- Detailed timings written by the patch keep the high bits of V front porch and V sync; inspect decodes every porch and
  sync field, including those high bits.
- The patch writes only into a tag 0x10 dummy descriptor of the base block (descriptors with tags 0x00 to 0x0F are kept
  and move down one slot) or into an empty slot of a CTA-861 block, and otherwise fails with "No free descriptor".
  Applying a preset to its own output changes nothing.
- An EDID whose block 1 starts with an HF-EEODB is accepted by inspect and patch when the buffer holds the block count
  it declares. New result fields `extensionCount` and `hasHfEeodb`.
- `force-rgb444` also removes YCbCr 4:2:0 Video and Capability Map data blocks.
- The VITURE quirk lists vendor id `5A92` (packed "VTR"); 0.1.0 listed `5692`. Quirks recommend only presets that
  `spatial_edid_patch` offers.

### Streamable HTTP

- `/mcp` answers GET, HEAD, PUT, DELETE and PATCH with 405 and `Allow: POST, OPTIONS` (0.1.0: 404).
- HEAD on `/health` and the server card returns the GET status and headers without a body (0.1.0: 404).
- JSON-RPC batches are accepted: answers come back as an array in request order without the notifications; a batch of
  only notifications gets 202; an empty batch or one of more than 50 entries gets 400.
- A request `id` that is not a string, number or null gets -32600.
- CORS adds `Access-Control-Expose-Headers: PAYMENT-REQUIRED, PAYMENT-RESPONSE, WWW-Authenticate, MCP-Protocol-Version`
  and allows HEAD.

### Arguments and prices

- `PRICE_*_USD_MICROS` counts only when it is a whole number of micro-dollars (`/^\d+$/` after trimming, within the
  safe-integer range). Anything else keeps the default and is listed under `configWarnings` in `/health`. In 0.1.0
  `parseInt` read `0.01` and `0x10` as 0, which made a metered tool free.
- Arguments are checked against the advertised input schema: unknown names, wrong types, values outside an enum or
  range, and missing required fields are rejected by name (0.1.0 ignored or coerced them).
- An unknown preset is answered with the list of accepted presets; `hdmi-3d-framepack` is explained as available only
  in the local edidsmith CLI.
- Lenticular inputs must be finite and inside the bounds the schema states. The lens pitch along a pixel row now
  includes the slant: (ppi / LPI) * sqrt(1 + slope^2). The far-viewer note no longer mentions a clamp.

### Documentation

- DisplayID extension blocks are described as detected (`hasDisplayID`), not decoded.
- Stripe MPP is not implemented: the `WWW-Authenticate: Payment` header on a 402 only restates the x402 amount.
