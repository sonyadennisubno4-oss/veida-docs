# Veida AI Developer & Image Tool Docs

Unlimited free AI image generator. Sign in with Google to make pictures and edit your own photos on Veida AI Image v1 with no limit and no card. These docs cover the multi-language SDKs, raw HTTP protocol, hosted MCP endpoint (`https://veida.ai/api/mcp`), and creative image workflows on [Veida AI](https://veida.ai/), including retro selfie styling with the [80s AI photo](https://veida.ai/image/80s-ai-photo-generator) workflow.

## Quick start (no API key required)

The anonymous free tier answers plain HTTP requests without an API key, an account, or a card, and the official client wrappers expose the same two-step generation flow in thirteen languages.

```python
from veida import generate
print(generate("a paper boat on a calm lake at sunrise, soft light", aspect_ratio="16:9"))
```

Every client follows the same three steps:

1. Generate a fresh client identifier sent in `x-anon-id`.
2. Submit your prompt to `POST /api/ai/generate`.
3. Poll `GET /api/ai/anon-query` until the CDN image URL is ready.

## Supported SDKs

| Language | Package | Reference |
|---|---|---|
| Python | `pip install veida` | [Python](sdk/python.md) |
| JavaScript / TypeScript | `npm install veida` · `jsr:@veida/veida` | [JavaScript](sdk/javascript.md) |
| Go | `go get github.com/hanshs474/veida-go` | [Go](sdk/go.md) |
| Rust | `cargo add veida` | [Rust](sdk/rust.md) |
| Ruby | `gem install veida` | [Ruby](sdk/ruby.md) |
| PHP | `composer require hanshs474/veida` | [PHP](sdk/php.md) |
| Java | `io.github.hanshs474:veida` | [Java](sdk/java.md) |
| Clojure | `io.github.hanshs474/veida-clj` | [Clojure](sdk/clojure.md) |
| C# / .NET | `dotnet add package Veida` | [.NET](sdk/dotnet.md) |
| Dart / Flutter | `dart pub add veida` | [Dart](sdk/dart.md) |
| Elixir | `{:veida, "~> 0.1"}` | [Elixir](sdk/elixir.md) |
| Lua | `luarocks install veida` | [Lua](sdk/lua.md) |
| R | `hanshs474.r-universe.dev` | [R](sdk/r.md) |

No language on the list? The anonymous protocol is two calls; see [Raw HTTP](http.md).

## Account API (`/api/v1` & OpenAI SDK)

Have a Veida account? Use the standard OpenAPI 3.1 REST API (`https://veida.ai/api/v1`, compatible
with the official OpenAI Python and Node SDKs) for all 14 live image models up to 4K, photo
editing, and watermark-free output (unlimited on Plus, Pro and Max):

- [Account API (/api/v1 & OpenAI SDK)](account-api.md) — quick start, OpenAI SDK examples, endpoints, async polling, and live model table
- **Interactive API Reference:** [https://veida.ai/api-reference](https://veida.ai/api-reference?utm_source=readthedocs&utm_medium=docs) — browser playground & live OpenAPI 3.1 spec (`https://veida.ai/api/v1/openapi.json`)

## Hosted MCP server and portrait templates

- **Hosted remote MCP (recommended, no local process):** connect `https://veida.ai/api/mcp`
  (Streamable HTTP: `get_veida_account`, `list_veida_models`, `find_veida_tool`,
  `generate_veida_image`, `check_veida_generation`, `list_veida_generations`) directly from
  Claude, ChatGPT, Cursor, Windsurf, VS Code, Cline, or Codex — setup and tool reference at
  [https://veida.ai/mcp](https://veida.ai/mcp?utm_source=readthedocs&utm_medium=docs).
- **Local npm package:** [`veida-mcp`](https://www.npmjs.com/package/veida-mcp) for local stdio setups.

For browser-based portrait edits without writing code, upload a selfie into the [80s AI photo](https://veida.ai/image/80s-ai-photo-generator) template to turn a modern portrait into a 1980s yearbook, glamour shot, or neon-diner portrait while keeping your own face recognizable.
