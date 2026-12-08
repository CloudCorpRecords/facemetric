# facemetric

Face-shape class from measured ratios, PSL score table lookup and a looks glossary. facemetric is a local forwarding client for the hosted MCP service at faceruler.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`psl_score_lookup`** — Convert a PSL score (0–8 looksmaxxing face rating scale) into its tier name, approximate population percentile and casual 1–10 equivalent. Required: `psl`.
- **`classify_face_shape`** — Classify a face into one of 7 shapes (oval, round, square, oblong, heart, diamond, triangle) from three measured outline ratios, with a match % for every shape. Required: `faceIndex`, `jawRatio`, `foreheadRatio`.
- **`lookup_looksmaxxing_term`** — Define a looksmaxxing / PSL term (e.g. Required: `term`.
- **`get_face_measurement_tool`** — Return the link to FaceRuler’s free on-device tool for measuring a real face from one photo (PSL score, face shape, canthal tilt or facial ratios). Required: `measurement`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/facemetric mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "facemetric": {
      "command": "npx",
      "args": ["-y", "@reneturcios/facemetric", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/facemetric
docker run --rm ghcr.io/cloudcorprecords/facemetric psl_score_lookup '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
facemetric psl_score_lookup '{"psl":1}'
facemetric classify_face_shape '{"faceIndex":1,"jawRatio":1,"foreheadRatio":1}'
facemetric --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `FACEMETRIC_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://faceruler.com/api/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so facemetric sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `facemetric error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 4 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
