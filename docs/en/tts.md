# Text-to-speech (TTS)

[← All categories](README.md) · [فارسی](../fa/tts.md) · **English** · [العربية](../ar/tts.md) · [Türkçe](../tr/tts.md) · [Русский](../ru/tts.md)

<div>

Click an item to open it.

</div>

<a id="tts-voip-guide"></a>
<details>
<summary>📘 <b>Setting up TTS in VoIP and IVR</b></summary>

<div>

## Service address

```
https://tts.irnoti.com/say?key=KEY&text={text}
```

`{text}` is replaced with the Persian text (URL-encoded). The response is a single-channel 8 kHz WAV file that Asterisk plays directly.

## Connecting to the IRNoti VoIP agent

In the agent settings (`ttsUrl`), put this same address with `{text}`:

```json
{ "ttsUrl": "https://tts.irnoti.com/say?key=irn_live_xxxxxxxx&text={text}" }
```

From then on, every text message of the voice menu (IVR), voicemail, call campaign and voice OTP is read with this service.


## Asterisk (ARI)

```
POST /channels/{id}/play?media=sound:https://tts.irnoti.com/say?key=KEY%26text=%D8%B3%D9%84%D8%A7%D9%85
```

Asterisk 16 and later caches the file in its media cache. For older versions, fetch the file once and put it in `/var/lib/asterisk/sounds/`.

## Key and security

- In the panel → Web service, create a key with the **tts.say** scope and give it your PBX's IP list.
- The key appears in the URL; so create it only for this purpose and revoke it if it leaks.
- A test (Sandbox) key has no cost and returns a test sound; it is suitable for testing the connection.

## Cost

Per character of a new sentence. A repeated sentence (same text, voice and format) is charged only once per customer; so a welcome message played a thousand times costs as much as once. Generated files are kept for a while (30 days by default).

## Voices and formats

`voice` is one of the IDs from `GET /public/tts/info`; `format` is one of `wav8k` (default), `wav16k`, `sln`, `ulaw`, `alaw`.

## Text tips

- Write numbers as words for accurate pronunciation ("four eight two nine one three" for a code).
- Notes inside `[ ]` and `( )` are not read.
- Use periods and commas for pauses.

</div>
</details>


<a id="tts-say-get"></a>
<details>
<summary><code>GET</code> <b>Text-to-speech (GET)</b> — <code>/tts/say</code></summary>

<div>

`GET /tts/say`

Key scope: `tts.say` · Sandbox: Yes

Persian text → 8 kHz audio file for IVR and VoIP; suited to a PBX ttsUrl address.

Converts Persian text into a mono audio file ready for a PBX and returns **the file itself** (not JSON). On this service's dedicated domain, the same operation is also available at the short path `https://tts.irnoti.com/say?text=...`.

**Cost:** per character of new sentences (with a minimum per sentence). Each repeated sentence (same text, voice and format) is charged to you only once, even if the PBX fetches it hundreds of times. Text inside `[ ]` and `( )` and Markdown symbols are neither read nor charged.

**Without a key:** a request without `key` is a free trial (short text, rate limit and a platform daily cap). **With a key:** the cost is deducted from the key owner's wallet; a test (Sandbox) key produces test audio and has no cost.

**Security:** PBXs can usually only open a URL, so the key can be put in `key=`; always define an allowed IP list for the key. In applications use the `Authorization: Bearer` header.

**Response headers:** `X-TTS-Chars` (characters read), `X-TTS-Price` (rial; 0 for a repeat fetch), `X-TTS-Duration-Ms`. The response is cacheable for one day.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `text` | query | `string` | Yes | Persian text; maximum 1500 characters (system setting; shorter in the free trial). |
| `voice` | query | `string` | No | Voice ID such as char_teacher_lady; list at GET /public/tts/info. Default: the system's default voice. |
| `format` | query | `string` | No | wav8k (default), wav16k, sln, ulaw or alaw. |
| `key` | query | `string` | No | API key with the tts.say scope (instead of the Authorization header, for PBXs). |

**Query parameters**

```json
{
  "text": "سلام، به شرکت ما خوش آمدید",
  "voice": "char_teacher_lady",
  "format": "wav8k"
}
```

**Example response**

```
(باینری audio/wav) — X-TTS-Chars: 25, X-TTS-Price: 500, X-TTS-Duration-Ms: 2400
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The key is invalid, or the free trial is closed and you sent no key (key_required). |
| 402 | `insufficient_balance` | Credit is not sufficient for this sentence; it is rejected before audio is generated and has no cost. |
| 403 | `forbidden` | The key lacks the tts.say scope, or the TTS feature is not enabled for your account. |
| 409 | `kyc_required` | Identity verification has not been confirmed. |
| 422 | `text_too_long` | The text is longer than the allowed limit (shorter in the free trial). |
| 422 | `empty_text` | The text has nothing to read (for example it is only an annotation inside [ ] or ( )). |
| 422 | `unknown_voice` | The requested voice is not available; get the list from GET /public/tts/info. |
| 422 | `unknown_format` | The requested format is not available. |
| 422 | `daily_limit` | The key's daily character limit has been reached. |
| 429 | `demo_limit` | The free trial's daily cap has been reached or there were too many requests per minute; continue with an API key. |
| 502 | `tts_failed` | The voice engine did not respond; nothing was charged, try again. |
| 503 | `tts_disabled` | The service is temporarily disabled. |

</div>
</details>


<a id="tts-say-post"></a>
<details>
<summary><code>POST</code> <b>Text-to-speech (POST)</b> — <code>/tts/say</code></summary>

<div>

`POST /tts/say`

Key scope: `tts.say` · Sandbox: Yes

The same operation as GET with a JSON body; for long texts or when you do not want the text in the URL.

Converts Persian text into a mono audio file ready for a PBX and returns **the file itself** (not JSON). The cost rules, voices, formats and errors are exactly the same as `GET /tts/say`. Send the key in the `Authorization: Bearer irn_…` header.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `text` | body | `string` | Yes | Persian text. |
| `voice` | body | `string` | No | Voice ID. |
| `format` | body | `string` | No | wav8k, wav16k, sln, ulaw or alaw. |

**Example request**

```json
{
  "text": "کد تأیید شما چهار هشت دو نه یک سه است",
  "format": "alaw"
}
```

**Example response**

```
(باینری) — X-TTS-Chars: 36, X-TTS-Price: 720
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The key is invalid, or the free trial is closed and you sent no key (key_required). |
| 402 | `insufficient_balance` | Credit is not sufficient for this sentence; it is rejected before audio is generated and has no cost. |
| 403 | `forbidden` | The key lacks the tts.say scope, or the TTS feature is not enabled for your account. |
| 409 | `kyc_required` | Identity verification has not been confirmed. |
| 422 | `text_too_long` | The text is longer than the allowed limit (shorter in the free trial). |
| 422 | `empty_text` | The text has nothing to read (for example it is only an annotation inside [ ] or ( )). |
| 422 | `unknown_voice` | The requested voice is not available; get the list from GET /public/tts/info. |
| 422 | `unknown_format` | The requested format is not available. |
| 422 | `daily_limit` | The key's daily character limit has been reached. |
| 429 | `demo_limit` | The free trial's daily cap has been reached or there were too many requests per minute; continue with an API key. |
| 502 | `tts_failed` | The voice engine did not respond; nothing was charged, try again. |
| 503 | `tts_disabled` | The service is temporarily disabled. |

</div>
</details>


<a id="tts-info"></a>
<details>
<summary><code>GET</code> <b>TTS voices, formats and tariff</b> — <code>/public/tts/info</code></summary>

<div>

`GET /public/tts/info`

Sandbox: No

List of available voices and formats, limits and base tariff; no key needed.

For building a voice picker in your application or displaying the tariff. The `defaultVoice` value is the voice used when you do not send `voice`.

**Example response**

```json
{
  "enabled": true,
  "defaultVoice": "char_officer_serious",
  "voices": [
    {
      "id": "char_officer_serious",
      "nameFa": "آقای افشار",
      "roleFa": "مدیر مصمم، قانون‌مدار و اداری",
      "avatarEmoji": "👔",
      "category": "adult"
    }
  ],
  "formats": [
    {
      "id": "wav8k",
      "ext": "wav",
      "rate": 8000,
      "labelFa": "WAV ۸ کیلوهرتز"
    }
  ],
  "limits": {
    "maxChars": 500,
    "demoEnabled": true,
    "demoMaxChars": 80
  },
  "tariff": {
    "perChar": "20",
    "minRequest": "200"
  }
}
```

</div>
</details>
