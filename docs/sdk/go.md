# veida-go

Generate AI images from Go with **no API key, no account and no card**.

```bash
go get github.com/hanshs474/veida-go
```

```go
url, err := veida.Generate(context.Background(),
    "a paper boat on a calm lake at sunrise, soft light",
    veida.Options{AspectRatio: "16:9"})
// https://cdn.veida.ai/uploads/kie/image/....webp
```

Or as a command-line tool:

```bash
go install github.com/hanshs474/veida-go/cmd/veida@latest
veida -ratio 16:9 "an isometric coffee shop, pastel palette"
```

The `veida` binary is also on [Docker Hub](https://hub.docker.com/r/san8888/veida) and
[Chocolatey](https://community.chocolatey.org/packages/veida). It exits 3 when the free allowance
is spent and 4 when the content filter refuses the prompt.

Every other image client wants a key from OpenAI, fal or Replicate before it runs once. This one
talks to the anonymous tier of [Veida](https://veida.ai/?utm_source=readthedocs&utm_medium=package) — a client id the package invents
rather than an account you register — so it works on a machine with nothing configured.

## What you get

- **Zero dependencies.** Standard library only, so there is nothing to pin and nothing that can
  drift out from under you.
- **A url, not bytes.** The returned CDN link is permanent and cacheable.
- **Errors you can branch on.** `ErrQuota` and `ErrRejected` are sentinel errors; `errors.Is`
  tells you whether to wait, to reword, or to sign in.
- **Context aware.** `Generate` respects cancellation and carries its own deadline.

## Limits, read out of the running service

- The anonymous grant is **4 credits** and one image costs **4**, so the package mints a **fresh
  client id per call**. A loop is not limited to one image.
- A ceiling of **30 credits per IP per day** sits on top: roughly **seven images a day** from one
  machine. That surfaces as `ErrQuota`.
- Free output is **1K and watermarked**.
- 🔴 **Editing an existing image cannot run anonymously.** That model costs 30 credits against a
  4-credit grant, so an anonymous edit can never be paid for — this package does not pretend to
  offer one. Sign in and use the [image editor](https://veida.ai/image/nano-banana-2-lite?utm_source=readthedocs&utm_medium=package) or the
  [ChatGPT image editor](https://veida.ai/image/chatgpt-image-editor?utm_source=readthedocs&utm_medium=package).
- There is no video on this service.

Signing in removes the watermark, lifts the ceiling and opens the rest of the shelf:
[GPT Image 2](https://veida.ai/image/gpt-image-2?utm_source=readthedocs&utm_medium=package) when the picture must contain readable text,
[Nano Banana 2](https://veida.ai/image/nano-banana-2?utm_source=readthedocs&utm_medium=package) for instruction following,
[Seedream 5.0 Lite](https://veida.ai/image/seedream-5-lite?utm_source=readthedocs&utm_medium=package) for colour and composition, and
[Qwen Image 3](https://veida.ai/image/qwen-image-3?utm_source=readthedocs&utm_medium=package) for typography.
[Pricing](https://veida.ai/pricing?utm_source=readthedocs&utm_medium=package) lists what each tier costs.

## Writing prompts that work

Name the light, the material and the composition. "A product photo of a mug" gives the model
nothing; "matte black ceramic mug on pale oak, soft window light from the left, shallow depth of
field" gives it a picture. Worked examples are in the
[prompt library](https://veida.ai/image/prompts?utm_source=readthedocs&utm_medium=package), and finished output is in the
[showcase](https://veida.ai/showcases?utm_source=readthedocs&utm_medium=package).

The same engine backs the [ChatGPT image generator](https://veida.ai/image/chatgpt-image-generator?utm_source=readthedocs&utm_medium=package)
and the [free AI image generator](https://veida.ai/image?utm_source=readthedocs&utm_medium=package) in a browser. There is also an
[MCP server](https://www.npmjs.com/package/veida-mcp) and a
[Python package](https://pypi.org/project/veida/) for the same endpoints.

## Testing

```bash
go test ./...
```

The tests do not hit the network: they cover argument validation, per-call client id uniqueness and
deadline propagation.

MIT.
