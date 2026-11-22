# Security Policy

- Never commit API keys, Polar tokens, or payment facilitator credentials into `wrangler.jsonc` or source files; always use `wrangler secret put`.
- Bearer API keys are compared in constant time via Web Crypto `SHA-256` digest XOR.
- Incoming HTTP `/mcp` bodies are strictly bounded at 256 KB (`413 Payload Too Large`).
- Report vulnerabilities privately via GitHub Security Advisories at `https://github.com/raydeoliveira/spatial-mcp-worker/security/advisories`.
