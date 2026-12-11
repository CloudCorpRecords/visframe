# visframe

AI visibility methodology and articles, plus generated visibility question sets. visframe is a local forwarding client for the hosted MCP service at hibot.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`get_answer_methodology`** — The ANSWER framework for measuring AI visibility: the six categories, the 0 to 4 response rubric, category weights, score bands, and the letter-grade scale.
- **`list_blog_articles`** — Published HiBot articles on AI visibility and the ANSWER framework, newest first, optionally filtered to one ANSWER category.
- **`get_blog_article`** — One published HiBot article by slug, rendered as readable Markdown with its canonical URL. Required: `slug`.
- **`search_blog`** — Keyword search over published HiBot articles, ranked by relevance, each with its page URL. Required: `query`.
- **`generate_ai_visibility_questions`** — Generate the AI-visibility questions for any brand from its website: the kinds of questions real customers ask ChatGPT, Perplexity, and Google when choosing in that market, mapped to the six ANSWER categories (Appearance, Nomination, Showdown, Worth, Expertise, Reputation). Required: `website`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/visframe mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "visframe": {
      "command": "npx",
      "args": ["-y", "@reneturcios/visframe", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/visframe
docker run --rm ghcr.io/cloudcorprecords/visframe get_answer_methodology '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
visframe get_answer_methodology '{}'
visframe list_blog_articles '{}'
visframe --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://hibot.com/mcp/public`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so visframe sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `visframe error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 5 tools.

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
