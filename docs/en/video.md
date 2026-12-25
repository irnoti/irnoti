# AI video generation

[← All categories](README.md) · [فارسی](../fa/video.md) · **English** · [العربية](../ar/video.md) · [Türkçe](../tr/video.md) · [Русский](../ru/video.md)

<div>

Click an item to open it.

</div>

<a id="video-quickstart"></a>
<details>
<summary>📘 <b>Video generation quick start</b></summary>

<div>

Video generation is asynchronous: you submit the request, poll the status, and after `done` you fetch the file.

## 1. Key
A key with the `video.create` (submit and cancel) and `video.read` (models, status, file) scopes. A sandbox key does not generate video.

## 2. Steps
```bash
# Models
curl https://api.irnoti.com/v1/video/models -H "Authorization: Bearer $API_KEY"

# Submit
curl -X POST https://api.irnoti.com/v1/video/jobs -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -H "Idempotency-Key: vid-1001" \
  -d '{"model":"veo-fast","prompt":"Sunset over the Caspian Sea","durationSec":6}'

# Status (every few seconds)
curl https://api.irnoti.com/v1/video/jobs/77 -H "Authorization: Bearer $API_KEY"

# File
curl -L -o out.mp4 https://api.irnoti.com/v1/video/jobs/77/file -H "Authorization: Bearer $API_KEY"
```

## Cost
Credit per second is given by `GET /video/models`. It is reserved on submission, settled on successful completion, and released on failure or cancellation. Concurrent active jobs per user are limited, and a job that is too slow fails automatically.

</div>
</details>


<a id="video-models"></a>
<details>
<summary><code>GET</code> <b>List video models</b> — <code>/video/models</code></summary>

<div>

`GET /video/models`

Key scope: `video.read` · Sandbox: No

Video generation models, maximum duration and credit per second.

For each model: code, name, whether image input is supported, maximum seconds and the credit rate per second at 720p and 1080p (with your group discount). Limit: 60 requests per minute.

**Example response**

```json
{
  "object": "list",
  "data": [
    {
      "code": "veo-fast",
      "name": "Veo Fast",
      "imageInput": true,
      "maxSeconds": 8
    }
  ]
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or lacks the required scope. |

</div>
</details>


<a id="video-create"></a>
<details>
<summary><code>POST</code> <b>Submit a video generation request</b> — <code>/video/jobs</code></summary>

<div>

`POST /video/jobs`

Key scope: `video.create` · Sandbox: No

Queues a video generation job and returns `201`.

The required credit is reserved on submission and settled after completion; if the job fails or is cancelled, the reservation is released. A sandbox key does not reach the provider and receives `403 sandbox_unsupported`. The number of concurrent jobs per user is limited. Track the status with `GET /video/jobs/{id}`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `prompt` | body | `string` | Yes | Scene description (3 to 2000 characters). |
| `durationSec` | body | `integer` | Yes | Video duration in seconds (1 to 60, maximum depending on the model). |
| `model` | body | `string` | No | Model code from `GET /video/models`; if omitted, the studio chooses. |
| `negativePrompt` | body | `string` | No | Things that should not be in the video (maximum 1000 characters). |
| `imageMediaId` | body | `string` | No | ID of an uploaded image to generate video from an image. |
| `aspect` | body | `'16:9' \| '9:16' \| '1:1'` | No | Aspect ratio; default `16:9`. |
| `resolution` | body | `'720p' \| '1080p'` | No | Quality; default `720p`. |
| `seed` | body | `integer` | No | Random seed for reproducible results. |
| `Idempotency-Key` | header | `string` | No | Unique key (maximum 100 characters) to prevent duplicate submission. |

**Headers**

```json
{
  "Idempotency-Key": "vid-1001"
}
```

**Example request**

```json
{
  "model": "veo-fast",
  "prompt": "غروب خورشید روی دریای خزر",
  "durationSec": 6,
  "aspect": "16:9",
  "resolution": "720p"
}
```

**Example response**

```json
{
  "id": "77",
  "status": "queued",
  "progress": 0
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 402 | `insufficient_credit` | Insufficient credit. |
| 403 | `sandbox_unsupported` | A sandbox key does not generate video. |
| 429 | `too_many_active` | The number of active jobs exceeds the limit. |

</div>
</details>


<a id="video-list"></a>
<details>
<summary><code>GET</code> <b>List videos</b> — <code>/video/jobs</code></summary>

<div>

`GET /video/jobs`

Key scope: `video.read` · Sandbox: No

Your video generation jobs, paginated.

Newest jobs first. Limit: 120 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `page` | query | `integer` | No | Page number, default 1. |
| `pageSize` | query | `integer` | No | Page size, default 20. |

**Query parameters**

```json
{
  "page": 1,
  "pageSize": 20
}
```

**Example response**

```json
{
  "items": [
    {
      "id": "77",
      "status": "done",
      "progress": 100
    }
  ]
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or lacks the required scope. |

</div>
</details>


<a id="video-get"></a>
<details>
<summary><code>GET</code> <b>Video status</b> — <code>/video/jobs/{id}</code></summary>

<div>

`GET /video/jobs/{id}`

Key scope: `video.read` · Sandbox: No

Job status and progress.

The status is one of `queued`, `running`, `done`, `failed`, `canceled`. After `done`, get the file with `GET /video/jobs/{id}/file`. Limit: 300 requests per minute; to track, use a webhook or an interval of a few seconds.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Job ID. |

**Path parameters**

```json
{
  "id": "77"
}
```

**Example response**

```json
{
  "id": "77",
  "status": "running",
  "progress": 40
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 404 | `not_found` | Job not found. |

</div>
</details>


<a id="video-cancel"></a>
<details>
<summary><code>POST</code> <b>Cancel video generation</b> — <code>/video/jobs/{id}/cancel</code></summary>

<div>

`POST /video/jobs/{id}/cancel`

Key scope: `video.create` · Sandbox: No

Cancels a queued or running job and releases the reserved credit.

For a finished job, `409 job_finished` is returned.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Job ID. |

**Path parameters**

```json
{
  "id": "77"
}
```

**Example response**

```json
{
  "id": "77",
  "status": "canceled"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 409 | `job_finished` | The job has already finished. |

</div>
</details>


<a id="video-file"></a>
<details>
<summary><code>GET</code> <b>Download video file</b> — <code>/video/jobs/{id}/file</code></summary>

<div>

`GET /video/jobs/{id}/file`

Key scope: `video.read` · Sandbox: No

The generated video file; supports `Range`.

The response is the file itself (`Content-Disposition: attachment`) and is not cached (`no-store`). Before `done` you get a 409 error.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Job ID. |
| `Range` | header | `string` | No | For example `bytes=0-1048575` for a partial download. |

**Path parameters**

```json
{
  "id": "77"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 404 | `not_found` | Job or file not found. |

</div>
</details>
