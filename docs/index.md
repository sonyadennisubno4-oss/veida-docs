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

No language on the list? The protocol is two calls; see [Raw HTTP](http.md).
For agents there is an [MCP server](https://www.npmjs.com/package/veida-mcp).

Have a Veida account? The [Account API](account-api.md) is the same two calls with your API key:
every model on the site, editing from your own photos, and on Plus, Pro and Max every picture uncounted.
