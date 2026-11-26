# Spatial MCP Worker

Check display link bandwidth, inspect or patch EDID data, and calculate lenticular optics over HTTPS.

[Product details](https://www.raymonddeoliveira.com/software#spatial-mcp-worker) · [Glama connector](https://glama.ai/mcp/connectors/io.github.raydeoliveira/spatial-mcp-worker) · [Glama server](https://glama.ai/mcp/servers/raydeoliveira/spatial-mcp-worker)

## Try a display link budget

Connect an MCP client to `https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp` using Streamable HTTP, or use curl to check whether 3840 × 1080 at 60 Hz fits a four-lane HBR3 USB-C link.

```sh
curl -fsS 'https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp' \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"spatial_link_budget","arguments":{"width":3840,"height":1080,"refresh_hz":60,"link":"usbc-4lane-hbr3"}}}'
```

`spatial_link_budget` and `spatial_list_quirks` are free and accept requests without credentials. EDID inspection and lenticular optics cost $0.005 per call. EDID patching costs $0.01 per call. A Polar Pro key that covers Spatial MCP also provides access to those three tools. [Live tool prices](https://spatial-mcp-worker.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json)

From your project directory, run `npx skills add raydeoliveira/spatial-mcp-worker` to install the [agent reference](SKILL.md) for display timing and link budgets. To run a calculation, connect your MCP client to the hosted endpoint above.

## Repository contents

The public repository contains the [agent reference](SKILL.md), the [MCP manifest](server.json), and service documentation. The Worker tests and deployment commands require the development source tree.

## What It Does / Does Not Do

- **Does**: Pure-compute CVT-RB2 link-budgeting, EDID 1.4/CTA-861 binary inspection, VESA-conformant Full-SBS/RGB 4:4:4 EDID patching + macOS plist synthesis, quirk lookups, and slanted-lenticular shader calibration math over Streamable HTTP MCP.
- **Does Not**: Touch local USB-HID glasses, DDC/CI displays, Metal/Vulkan GPUs, or CoreML ANE — install the local `edidsmith`, `xrctl`, `depthpipe`, and `glassweave` binaries for hardware execution.

[Four local display CLIs ($49 bundle)](https://buy.polar.sh/polar_cl_KTtCY3iQC4bzjqp93aC6LCog8UZqzZzuDgkAs3BvF74)
