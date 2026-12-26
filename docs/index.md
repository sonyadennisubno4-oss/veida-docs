# Veida: generate images with no API key

[Veida](https://veida.ai/?utm_source=readthedocs&utm_medium=docs) is an online AI image generator.
Its anonymous free tier answers plain HTTP calls without a key, an account or a card, and these
docs cover the clients that wrap it in thirteen languages.

```python
from veida import generate
print(generate("a paper boat on a calm lake at sunrise, soft light", aspect_ratio="16:9"))
```

Every client does the same three things:

1. invents a fresh client id (sent as `x-anon-id`), because the free grant pays for one image per id;
2. submits the prompt to `POST /api/ai/generate`;
3. polls `GET /api/ai/anon-query` until a CDN URL comes back, and returns it.

| Language | Package | Page |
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

## MCP for AI agents

- **Hosted remote MCP (recommended, no local process):** connect `https://veida.ai/api/mcp`
  (Streamable HTTP) directly from Claude, ChatGPT, Cursor, Windsurf, VS Code, Cline, or Codex —
  setup and tool reference at [https://veida.ai/mcp](https://veida.ai/mcp?utm_source=readthedocs&utm_medium=docs).
- **Local npm package:** [`veida-mcp`](https://www.npmjs.com/package/veida-mcp) for local stdio setups.
