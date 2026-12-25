# VoIP tutorial: Voicemail and recording

[← All categories](README.md) · [فارسی](../fa/voip-guide-recordings.md) · **English** · [العربية](../ar/voip-guide-recordings.md) · [Türkçe](../tr/voip-guide-recordings.md) · [Русский](../ru/voip-guide-recordings.md)

<div>

Click an item to open it.

</div>

<a id="voip-guide-recordings"></a>
<details>
<summary>📘 <b>Voicemail, call recording and transcription</b></summary>

<div>

Callers' messages and recorded conversations are kept here. Files are encrypted, and listening/downloading is possible only through a signed 5-minute link.

**Panel path:** "Voicemail and recordings" (`/panel/voip/recordings`)

## Steps

1. To receive messages, set "Voicemail" as the fallback destination of a route or team.
2. In the list, click "Listen link" on any row.
3. To turn a message into text, click "Transcribe" (if a speech-to-text service is connected).
4. Delete unneeded files.

## Notes

- Conversations are recorded only with consent confirmation and notice to both parties; the legal responsibility lies with the account owner.
- Use the call.voicemail webhook to be informed when a new message is recorded.

## Listen link

```
curl -X POST https://api.irnoti.com/api/v1/voip/recordings/812/link -H "Authorization: Bearer $API_KEY"
```

</div>
</details>
