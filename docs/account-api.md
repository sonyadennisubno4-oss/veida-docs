# Account API (`/api/v1` & OpenAI SDK)

The rest of these docs cover the anonymous free tier. When you have a Veida account and API key,
use the standard **OpenAPI 3.1 REST API** at `https://veida.ai/api/v1` — compatible with the
official OpenAI Images SDKs. Calls run on your plan across all 14 live image models up to 4K,
support reference-photo editing, return watermark-free URLs on paid plans, and are unlimited on
Plus, Pro, and Max.

- **Interactive API Reference:** [https://veida.ai/api-reference](https://veida.ai/api-reference?utm_source=readthedocs&utm_medium=docs)
- **OpenAPI 3.1 schema (JSON):** [https://veida.ai/api/v1/openapi.json](https://veida.ai/api/v1/openapi.json)
- **Base URL:** `https://veida.ai/api/v1`
- **Hosted remote MCP (for AI assistants):** `https://veida.ai/api/mcp` — same API key, zero local process; setup guide at [https://veida.ai/mcp](https://veida.ai/mcp?utm_source=readthedocs&utm_medium=docs)

## 1. Authentication

Sign in at [veida.ai](https://veida.ai/?utm_source=readthedocs&utm_medium=docs) and create a key in
Settings → API keys ([https://veida.ai/settings/apikeys](https://veida.ai/settings/apikeys?utm_source=readthedocs&utm_medium=docs)).
Keys start with `sk-`. Store yours in an environment variable (for example `VEIDA_API_KEY`) and
send it as a Bearer token:

```http
Authorization: Bearer sk-YOUR_KEY
```

Invalid or revoked keys strictly fail with HTTP `401` and never fall back to the anonymous tier.
Delete a key on the API keys page to revoke it immediately.

## 2. Quick start: text-to-image (`POST /api/v1/images/generations`)

Point the official OpenAI SDK at `https://veida.ai/api/v1` with your Veida key, or call the
endpoint directly with `curl`.

### Python (OpenAI SDK)

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://veida.ai/api/v1",
    api_key=os.environ["VEIDA_API_KEY"],
)

res = client.images.generate(
    model="gpt-image-2-6",
    prompt="a ceramic coffee mug on a plain white studio background, soft light",
    size="1792x1024",
    extra_body={"resolution": "2K"},
)
print(res.data[0].url)
```

### Node / TypeScript (OpenAI SDK)

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://veida.ai/api/v1",
  apiKey: process.env.VEIDA_API_KEY,
});

const res = await client.images.generate({
  model: "gpt-image-2-6",
  prompt: "a ceramic coffee mug on a plain white studio background, soft light",
  size: "1792x1024",
  quality: "hd", // maps to 2K (or pass resolution via direct HTTP / fetch)
});
console.log(res.data[0].url);
```

### curl

```bash
curl -sS https://veida.ai/api/v1/images/generations \
  -H "Authorization: Bearer $VEIDA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-image-2-6",
    "prompt": "a ceramic coffee mug on a plain white studio background, soft light",
    "aspect_ratio": "16:9",
    "resolution": "2K",
    "n": 1
  }'
```

### Inline response (HTTP `200`)

By default Veida waits up to **25 seconds** inline and returns OpenAI-compatible JSON with
permanent CDN URLs:

```json
{
  "created": 1766700000,
  "data": [
    {
      "url": "https://cdn.veida.ai/uploads/…/4c02adcb-….png",
      "revised_prompt": "a ceramic coffee mug on a plain white studio background, soft light"
    }
  ],
  "veida": {
    "task_id": "8f14e45f-ceea-467a-8e34-21b0c4308a91",
    "model": "gpt-image-2-6",
    "resolution": "2K",
    "status": "success",
    "watermarked": false
  }
}
```

If rendering takes longer than 25 seconds (common at 2K/4K), or you request async mode, Veida
returns HTTP `202` with a `task_id` and `poll_url` — see [Async mode & task polling](#4-async-mode-task-polling).

### Request fields

| Field | Type | Details |
|---|---|---|
| `prompt` | string (required) | Visual description (1 to 4,000 characters). |
| `model` | string | Model slug from the [Live model catalog](#6-live-model-catalog) (defaults to your plan default). |
| `size` | string | OpenAI pixel size (`"1024x1024"`, `"1792x1024"`, `"1536x1024"`, `"auto"`) or ratio (`"16:9"`). |
| `aspect_ratio` | string | Veida ratio (`"1:1"`, `"16:9"`, `"9:16"`, `"4:3"`, `"3:4"`, `"3:2"`, `"2:3"`, `"4:5"`, `"5:4"`, `"21:9"`, `"auto"`). Overrides `size` when set. |
| `resolution` | string | `"1K"`, `"2K"`, or `"4K"` (model-dependent). |
| `quality` | string | OpenAI quality alias: `standard`/`low`/`medium` → `1K`, `hd`/`high` → `2K`, `ultra` → `4K`. |
| `n` | integer | Number of images per run, `1` to `4` (default `1`). |
| `response_format` | string | `"url"` (hosted permanent CDN URLs). |
| `wait` / `async` | boolean | Set `"wait": false` (or `"async": true`) to return HTTP `202` immediately without waiting 25 seconds inline. |

## 3. Image editing (`POST /api/v1/images/edits`) & uploads

`POST /api/v1/images/edits` accepts either **JSON with public `https://` URLs** or
**`multipart/form-data` file uploads** (compatible with OpenAI `client.images.edit`). Up to 4
source images can be sent per request, capped by the chosen model's reference limit (for example,
`gpt-image-2-6` takes 1 photo).

### Option A: JSON with `image_urls`

```bash
curl -sS https://veida.ai/api/v1/images/edits \
  -H "Authorization: Bearer $VEIDA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "nano-banana-3",
    "image_urls": ["https://example.com/your-product-photo.jpg"],
    "prompt": "Same mug, photographed from a 45-degree side angle, same white studio background",
    "aspect_ratio": "3:4",
    "resolution": "2K"
  }'
```

`image_input` and `image` are also accepted as aliases for `image_urls`.

### Option B: `multipart/form-data` (paid plans & credit packs)

Upload up to 4 local JPEG, PNG, or WebP files (≤ 12 MB total payload):

```bash
curl -sS https://veida.ai/api/v1/images/edits \
  -H "Authorization: Bearer $VEIDA_API_KEY" \
  -F "model=nano-banana-3" \
  -F "prompt=Move the mug onto a warm oak desk with morning window light" \
  -F "resolution=2K" \
  -F "aspect_ratio=auto" \
  -F "image=@./mug.jpg"
```

The same endpoint works with `client.images.edit(...)` in the OpenAI Python and Node SDKs.

### Pre-uploading reference photos (`POST /api/v1/uploads`)

If you reuse the same local reference photo across several edits — or want to stay under the 12 MB
multipart limit — upload one JPEG, PNG, or WebP file (≤ 10 MB, paid plan or credit pack required)
to get a 7-day temporary CDN URL:

```bash
curl -sS https://veida.ai/api/v1/uploads \
  -H "Authorization: Bearer $VEIDA_API_KEY" \
  -F "file=@./portrait.jpg"
```

Response:

```json
{
  "url": "https://cdn.veida.ai/input/abcd1234.jpg",
  "key": "input/abcd1234.jpg",
  "filename": "portrait.jpg",
  "deduped": false
}
```

Pass the returned `url` inside `image_urls` on `POST /api/v1/images/edits`.

## 4. Async mode & task polling

Pass `"wait": false` (or `"async": true`) on `/api/v1/images/generations` or `/api/v1/images/edits`
when you prefer non-blocking submission — or handle HTTP `202` whenever an inline render exceeds
25 seconds.

### Submit without waiting

```bash
curl -sS https://veida.ai/api/v1/images/generations \
  -H "Authorization: Bearer $VEIDA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "nano-banana-3",
    "prompt": "editorial fashion portrait in rain-slicked Tokyo alley at blue hour",
    "aspect_ratio": "3:4",
    "resolution": "4K",
    "wait": false
  }'
```

HTTP `202 Accepted`:

```json
{
  "created": 1766700000,
  "status": "processing",
  "task_id": "8f14e45f-ceea-467a-8e34-21b0c4308a91",
  "model": "nano-banana-3",
  "queue_eta_seconds": 15,
  "poll_url": "https://veida.ai/api/v1/tasks/8f14e45f-ceea-467a-8e34-21b0c4308a91",
  "data": []
}
```

### Poll `GET /api/v1/tasks/{id}`

Poll every 3 to 5 seconds until `status` is `"success"` or `"failed"`:

```bash
curl -sS https://veida.ai/api/v1/tasks/8f14e45f-ceea-467a-8e34-21b0c4308a91 \
  -H "Authorization: Bearer $VEIDA_API_KEY"
```

Completed response:

```json
{
  "id": "8f14e45f-ceea-467a-8e34-21b0c4308a91",
  "status": "success",
  "prompt": "editorial fashion portrait in rain-slicked Tokyo alley at blue hour",
  "images": ["https://cdn.veida.ai/uploads/…/4c02adcb-….png"],
  "result_url": "https://cdn.veida.ai/uploads/…/4c02adcb-….png",
  "watermarked": false,
  "queued": false,
  "queue_eta_seconds": null,
  "error_message": null,
  "failure_kind": null
}
```

- Paid plans automatically receive full-quality watermark-free URLs in `result_url` and `images`.
- Every URL is a permanent CDN link.
- When `status` is `"failed"`, check `error_message` and `failure_kind`: `"moderation"` means the
  prompt or photo was refused by the content filter (edit before retrying); `"provider"` means the
  upstream model failed (safe to retry; failed runs are never charged).

### Recent history (`GET /api/v1/tasks`)

List paginated recent generations (`limit` 1–30, `page` 1–100, optional `status` filter) to inspect
past runs or reuse finished CDN URLs for multi-turn edits:

```bash
curl -sS "https://veida.ai/api/v1/tasks?limit=10&page=1" \
  -H "Authorization: Bearer $VEIDA_API_KEY"
```

## 5. Model discovery & account status

### `GET /api/v1/models`

Returns all 14 public models with scenes, supported resolutions, aspect ratios, reference-image
limits, credit cost, and plan coverage. Works without authentication; send
`Authorization: Bearer $VEIDA_API_KEY` to include per-account `account_access` (`unlimited`,
`credits`, or `upgrade_or_credits_required`) and `account_max_unlimited_resolution`:

```bash
curl -sS https://veida.ai/api/v1/models \
  -H "Authorization: Bearer $VEIDA_API_KEY"
```

### `GET /api/v1/account`

Read-only check for your active plan, credit balance, watermark-free flag, and concurrency slots:

```bash
curl -sS https://veida.ai/api/v1/account \
  -H "Authorization: Bearer $VEIDA_API_KEY"
```

```json
{
  "object": "account",
  "plan": "Plus",
  "plan_key": "starter",
  "billing_interval": "month",
  "remaining_credits": 100,
  "watermark_free": true,
  "max_concurrency": 2,
  "in_flight_generations": 0,
  "unlimited_models": "all",
  "max_unlimited_resolution": "4K",
  "apikeys_url": "https://veida.ai/settings/apikeys",
  "pricing_url": "https://veida.ai/pricing"
}
```

## 6. Live model catalog

Verified against `GET https://veida.ai/api/v1/models` (14 models):

| Model id | Name | Edit photo (max refs) | Resolutions | Credits (non-unlimited) | Unlimited on |
|---|---|---|---|---:|---|
| `veida-image-v1` | Veida AI Image v1 | ✓ (up to 5) | `1K` | 4 | Free (signed-in), Basic, Plus+ |
| `nano-banana-2-lite` | Nano Banana 2 Lite | ✓ (up to 10) | `1K` | 30 | Plus, Pro, Max |
| `nano-banana-2` | Nano Banana 2 | ✓ (up to 14) | `1K`, `2K`, `4K` | 50 | Plus, Pro, Max |
| `nano-banana-2-1` | Nano Banana 2.1 | ✓ (up to 10) | `1K`, `2K`, `4K` | 30 | Plus, Pro, Max |
| `nano-banana-3` | Nano Banana 3 | ✓ (up to 14) | `1K`, `2K`, `4K` | 30 | Plus, Pro, Max |
| `nano-banana-pro` | Nano Banana Pro | ✓ (up to 14) | `1K`, `2K`, `4K` | 70 | Plus, Pro, Max |
| `gpt-image-2` | GPT Image 2 | ✓ | `1K`, `2K`, `4K`* | 50 | Plus, Pro, Max |
| `gpt-image-2-5` | GPT Image 2.5 | ✓ (up to 16) | `1K`, `2K`, `4K` | 50 | Basic (`1K`–`2K`), Plus+ (`4K`) |
| `gpt-image-2-6` | GPT Image 2.6 | ✓ (1 photo) | `1K`, `2K`, `4K` | 30 | Basic (`1K`–`2K`), Plus+ (`4K`) |
| `gpt-image-2-6-gif` | GPT Image 2.6 GIF | — | Animated GIF† | 30 | Plus, Pro, Max |
| `seedream-5-pro` | Seedream 5.0 Pro | — | `1K`, `2K` | 40 | Plus, Pro, Max |
| `seedream-5-5` | Seedream 5.5 | ✓ (up to 4) | `1K`, `2K` (default `2K`) | 35 | Plus, Pro, Max |
| `qwen-image-3` | Qwen Image 3 | ✓ (up to 3) | `1K`, `2K` | 35 | Plus, Pro, Max |
| `grok-imagine-image-2-0` | Grok Imagine Image 2.0 | ✓ (up to 3) | `1K` | 50 | Plus, Pro, Max |

Notes:

- All models support text-to-image; `POST /api/v1/images/edits` accepts 1 to 4 source photos per
  request (further limited by each model's max reference count — for instance, `gpt-image-2-6`
  accepts 1 reference photo).
- `*` `gpt-image-2`: `4K` output requires `16:9`, `9:16`, or `21:9`; other aspect ratios run at `2K`.
- `†` `gpt-image-2-6-gif`: text-to-image only; outputs a looping animated GIF (~430×390).
- Query `GET https://veida.ai/api/v1/models` programmatically for live availability and exact plan
  entitlements on your key.

## 7. Plans and concurrency

| Plan | Unlimited models | Runs at once (monthly / yearly) |
|---|---|---|
| Free account | `veida-image-v1` (0 credits when signed in); other models spend credits | 1 |
| Basic | `veida-image-v1`, `gpt-image-2-5`, `gpt-image-2-6` (up to `2K`) | 1 / 2 |
| Plus | All 14 models (up to `4K`) | 2 / 4 |
| Pro | All 14 models (up to `4K`) | 4 / 8 |
| Max | All 14 models (up to `4K`) | 8 / 16 |

"Runs at once" is how many submitted runs may be in flight simultaneously. Keep at most
`max_concurrency` tasks open (check `GET /api/v1/account`) and submit the next as each finishes.
See [unlimited AI image generator pricing](https://veida.ai/pricing?utm_source=readthedocs&utm_medium=docs)
for current plans.

## 8. Errors, status codes & response headers

`/api/v1/*` uses standard HTTP status codes and an OpenAI-compatible JSON error body:

```json
{
  "error": {
    "code": "invalid_api_key",
    "type": "authentication_error",
    "param": null,
    "message": "Invalid Veida API key. Create or check keys at https://veida.ai/settings/apikeys."
  }
}
```

| HTTP status | Meaning & what to do |
|---|---|
| `200` | Completed synchronously (or task / account / model read succeeded). |
| `202` | Generation accepted and still rendering; poll `poll_url` (`GET /api/v1/tasks/{task_id}`). |
| `400` | Invalid parameters, unsupported model/scene combination, or content-policy refusal. |
| `401` | Missing, malformed, or revoked API key. Check your key in Settings → API keys. |
| `402` | Insufficient credits or plan tier required for this model / resolution. |
| `403` | Multipart file upload (`images/edits` file upload or `/api/v1/uploads`) requires a paid plan or credit pack; pass public `https://` `image_urls` instead or upgrade. |
| `404` | Task id not found on this account (`GET /api/v1/tasks/{id}`). |
| `413` | Payload too large (128 KB JSON limit; 12 MB multipart `/images/edits` limit; 10 MB `/uploads` limit). |
| `422` | Upstream generation failed. Failed runs are never charged; safe to retry. |
| `429` | Concurrency slots full or per-key rate limit exceeded. Wait for `Retry-After` seconds or finish in-flight tasks before retrying. |

### Response headers

- **`X-Request-Id`** — Per-request trace ID returned by `/api/v1/*` (echoes an incoming
  `X-Request-Id` header up to 64 characters, or generates a UUID). Include it in support reports.
- **`X-RateLimit-Limit` / `X-RateLimit-Remaining`** — Per-key request budget on
  `/api/v1/images/generations` and `/api/v1/images/edits` (120 requests/minute per API key).
- **`Retry-After`** — Seconds to wait before retrying after a `429` response.

## 9. Legacy endpoints

The earlier internal two-step endpoints (`POST /api/ai/generate` and `POST /api/ai/query`, which
always return HTTP `200` with `{ "code": 0 | -1, "message": "...", "data": ... }`, poll by
passing `data.id` as `taskId`, and expose paid watermark-free links in `data.cleanImages`) remain
available for backwards compatibility with existing scripts. All new integrations should use
`/api/v1/*` above; for anonymous no-key access, see [Raw HTTP](http.md).
