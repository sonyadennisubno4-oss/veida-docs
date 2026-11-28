# Account API (your plan, every model)

The rest of these docs cover the anonymous free tier. This page is the same two calls made with
your own API key: they run on your Veida account, so your plan applies — every model on the
site, image editing from your own photos, no watermark on paid plans, and on Plus, Pro and Max
every picture is uncounted.

## 1. Create a key

Sign in at [veida.ai](https://veida.ai/?utm_source=readthedocs&utm_medium=docs) and open
[Settings → API keys](https://veida.ai/settings/apikeys?utm_source=readthedocs&utm_medium=docs).
A key looks like `sk-…`. Send it on every call:

```
Authorization: Bearer sk-YOUR_KEY
```

Keep it secret: anyone holding it generates on your account. Delete a key on the same page to
revoke it.

## 2. Submit

```bash
curl -s https://veida.ai/api/ai/generate \
  -H 'Authorization: Bearer sk-YOUR_KEY' \
  -H 'Content-Type: application/json' \
  -d '{
    "provider": "auto",
    "mediaType": "image",
    "model": "gpt-image-2-5",
    "scene": "text-to-image",
    "prompt": "a ceramic coffee mug on a plain white studio background, soft light",
    "options": { "resolution": "2K", "size": "1:1" }
  }'
```

To edit your own photo, switch the scene to `image-to-image` and pass public image URLs:

```json
{
  "provider": "auto",
  "mediaType": "image",
  "model": "gpt-image-2-5",
  "scene": "image-to-image",
  "prompt": "Same mug, photographed from a 45-degree side angle, same white studio background",
  "options": {
    "image_input": ["https://example.com/your-product-photo.jpg"],
    "resolution": "2K",
    "size": "3:4"
  }
}
```

The answer:

```json
{
  "code": 0,
  "message": "ok",
  "data": {
    "id": "12e71d66-52e7-4ea9-b7d6-d7e84d41e4d5",
    "status": "processing",
    "taskId": null,
    "costCredits": 0
  }
}
```

Keep `data.id` — that is the id you poll with. (`data.taskId` is an internal provider id and is
often `null`; ignore it.)

### Fields

| Field | Value |
|---|---|
| `provider` | Any string, e.g. `"auto"`. The server picks the provider for the model. |
| `mediaType` | `"image"` |
| `model` | A model id from the table below |
| `scene` | `"text-to-image"` or `"image-to-image"` |
| `prompt` | What you want |
| `options.resolution` | `"1K"`, `"2K"` or `"4K"` |
| `options.size` | Aspect ratio: `"1:1"`, `"16:9"`, `"9:16"`, `"4:3"`, `"3:4"`, or `"auto"` to follow the input photo |
| `options.image_input` | Array of public `http(s)` image URLs, for `image-to-image` |
| `options.n` | Images per run, 1 to 4 (default 1) |

## 3. Poll

```bash
curl -s https://veida.ai/api/ai/query \
  -H 'Authorization: Bearer sk-YOUR_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"taskId": "12e71d66-52e7-4ea9-b7d6-d7e84d41e4d5"}'
```

Note the field is called `taskId`, and its value is the `data.id` from step 2.

Poll every 3 to 5 seconds. While the picture is being made, `data.status` is `pending` or
`processing`. When it is done:

```json
{
  "code": 0,
  "message": "ok",
  "data": {
    "id": "12e71d66-52e7-4ea9-b7d6-d7e84d41e4d5",
    "status": "success",
    "images": ["https://cdn.veida.ai/uploads/…/490874fb-….webp"],
    "watermarked": [true],
    "cleanImages": ["https://cdn.veida.ai/uploads/…/4c02adcb-….png"]
  }
}
```

- **On a paid plan, use `cleanImages`** — the full-quality original with no watermark.
  `images` is a marked preview and is always present.
- Every URL is a permanent CDN link.
- Most runs finish in 20 to 60 seconds.

`status: "failed"` is final and comes with `errorMessage` (a sentence you can show) and
`failureKind`: `"moderation"` means the prompt or photo was refused by the content filter —
change it before retrying; `"provider"` means the model did not deliver — retrying the same
request is fine.

## Models

| Model id | Name | Text to image | Edit your photo |
|---|---|:-:|:-:|
| `gpt-image-2-5` | GPT Image 2.5 | ✓ | ✓ |
| `gpt-image-2-6` | GPT Image 2.6 | ✓ | |
| `gpt-image-2` | GPT Image 2 | ✓ | ✓ |
| `nano-banana-2-1` | Nano Banana 2.1 | ✓ | ✓ |
| `nano-banana-2` | Nano Banana 2 | ✓ | ✓ |
| `nano-banana-2-lite` | Nano Banana 2 Lite | ✓ | ✓ |
| `nano-banana-pro` | Nano Banana Pro | ✓ | ✓ |
| `seedream-5-5` | Seedream 5.5 | ✓ | ✓ |
| `seedream-5-pro` | Seedream 5.0 Pro | ✓ | |
| `seedream-5-lite` | Seedream 5.0 Lite | ✓ | ✓ |
| `seedream-4-5` | Seedream 4.5 | ✓ | |
| `seedream-4` | Seedream 4.0 | ✓ | |
| `qwen-image-3-pro` | Qwen Image 3.0 Pro | ✓ | ✓ |
| `qwen-image-3` | Qwen Image 3 | ✓ | ✓ |
| `grok-imagine-image-2-0` | Grok Imagine Image 2.0 | ✓ | ✓ |
| `veida-image-v1` | Veida AI Image v1 | ✓ | ✓ |

Sending a photo to a text-only model answers `code: -1` with a message naming the problem.

## What your plan gives you

| Plan | Uncounted models | Runs at once (monthly / yearly) |
|---|---|---|
| Free account | Veida AI Image v1; other models spend your credits | 1 |
| Basic | GPT Image 2.5 and 2.6, up to 2K | 1 / 2 |
| Plus | Every model, up to 4K | 2 / 4 |
| Pro | Every model, up to 4K | 4 / 8 |
| Max | Every model, up to 4K | 8 / 16 |

"Runs at once" is how many submitted runs may be unfinished at the same time. For a batch, keep
that many in flight and submit the next one as each finishes. Plans are on the
[pricing page](https://veida.ai/pricing?utm_source=readthedocs&utm_medium=docs).

## Errors

Every answer is HTTP 200. Check `code`: `0` is success, `-1` carries a readable `message`.

| `message` (or `data.reason`) | What to do |
|---|---|
| `You can run up to N generations at once…` | Wait for one of your runs to finish, then submit again |
| `insufficient credits` | Free account on a credit model: top up, or use a plan that makes it uncounted |
| `This model generates from text only…` | Pick a model with "Edit your photo" ticked above |
| `invalid model` / `invalid resolution` / `invalid size` … | Fix the named field |

A request with no valid key is treated as anonymous and gets the free-tier answer described in
[Raw HTTP](http.md).
