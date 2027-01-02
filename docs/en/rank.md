# Site rank (WordPress plugin)

[← All categories](README.md) · [پارسی](../fa/rank.md) · **English** · [العربية](../ar/rank.md) · [Türkçe](../tr/rank.md) · [Русский](../ru/rank.md)

<div>

Click an item to open it.

</div>

<a id="rank-plugin-overview"></a>
<details>
<summary><code>GET</code> <b>Site score and rank (plugin)</b> — <code>/rank/plugin/overview</code></summary>

<div>

`GET /rank/plugin/overview`

Key scope: `rank.claim` · Sandbox: No

Returns a domain's ownership claim status, score, rank and most important fixes.

Everyone sees two fixes; an owner with the professional plan for that domain gets a longer list. Sandbox keys are rejected (403). Limit: 30 requests per minute.

**Response fields:** `claimed` the site is registered to this account; `claimedByOther` the site is registered to another account; `measured` the site has been measured (if `false` there is no score or rank); `score` technical quality score out of 100; `axes` score per area (`label` and `score`); `rank.position` rank among all sites; `overall` overall fair score; `fixes` the most important fixes (`label` title and `fix` how to solve it); `moreFixes` number of further fixes shown with the professional plan for that domain.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `domain` | query | `string` | Yes | Site domain, for example `example.com`. |

**Query parameters**

```json
{
  "domain": "example.com"
}
```

**Example response**

```json
{
  "claimed": true,
  "claimedByOther": false,
  "measured": true,
  "score": 82,
  "axes": [
    {
      "label": "Speed",
      "score": 74
    },
    {
      "label": "SEO",
      "score": 90
    }
  ],
  "rank": {
    "position": 1250
  },
  "overall": 78,
  "fixes": [
    {
      "label": "Meta description",
      "fix": "Write a meta description for the home page."
    },
    {
      "label": "Compression",
      "fix": "Turn on gzip or brotli compression."
    }
  ],
  "moreFixes": 5
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The key does not have the `rank.claim` scope. |
| 429 | `rate_limited` | The per-minute request limit was exceeded. |

</div>
</details>


<a id="rank-plugin-claim-start"></a>
<details>
<summary><code>POST</code> <b>Start a site ownership claim</b> — <code>/rank/plugin/claim/start</code></summary>

<div>

`POST /rank/plugin/claim/start`

Key scope: `rank.claim` · Sandbox: No

Returns the token for the `irnoti-site-verification` meta tag on the site's home page.

Put the tag inside the `<head>` of the home page, then call `POST /rank/plugin/claim/check`:

```html
<meta name="irnoti-site-verification" content="TOKEN">
```

Asking again for the same domain returns the same token. Sandbox keys are rejected (403). Limit: 10 requests per minute.

**Response fields:** `token` the value for the `content` attribute of the meta tag.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `domain` | body | `string` | Yes | Site domain, for example `example.com`. |

**Example request**

```json
{
  "domain": "example.com"
}
```

**Example response**

```json
{
  "token": "3f9c2a7b8d1e4c5a"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The key does not have the `rank.claim` scope. |
| 429 | `rate_limited` | The per-minute request limit was exceeded. |

</div>
</details>


<a id="rank-plugin-claim-check"></a>
<details>
<summary><code>POST</code> <b>Check the tag and register ownership</b> — <code>/rank/plugin/claim/check</code></summary>

<div>

`POST /rank/plugin/claim/check`

Key scope: `rank.claim` · Sandbox: No

The site's home page is read from outside and, if the tag is found, the site is added to the account that owns the key.

First call `POST /rank/plugin/claim/start` and put the tag on the home page. Sandbox keys are rejected (403). Limit: 6 requests per minute.

**Response fields:** `claimed` whether ownership is registered; `message` an explanation of the result.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `domain` | body | `string` | Yes | Site domain, for example `example.com`. |

**Example request**

```json
{
  "domain": "example.com"
}
```

**Example response**

```json
{
  "claimed": true,
  "message": "Site ownership registered."
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The key does not have the `rank.claim` scope. |
| 409 | `not_started` | `claim/start` has not been called for this domain. |
| 429 | `rate_limited` | The per-minute request limit was exceeded. |

</div>
</details>
