# VoIP tutorial: Reports and integration

[← All categories](README.md) · [فارسی](../fa/voip-guide-reports.md) · **English** · [العربية](../ar/voip-guide-reports.md) · [Türkçe](../tr/voip-guide-reports.md) · [Русский](../ru/voip-guide-reports.md)

<div>

Click an item to open it.

</div>

<a id="voip-guide-reports"></a>
<details>
<summary>📘 <b>Call report</b></summary>

<div>

Your completed calls with overall statistics, hourly/daily charts and a detailed list (up to 92 days, Tehran time).

**Panel path:** "Call reports" (`/panel/voip/reports`)

## Steps

1. Choose the time range.
2. See total calls, answered, unanswered, duration and cost.
3. Open a row for the details of each call (direction, route, recorded rate).

## Notes

- Each call's rate is recorded at the moment it is placed; a later price change does not alter past calls.

</div>
</details>


<a id="voip-guide-webhooks"></a>
<details>
<summary>📘 <b>Webhooks and API</b></summary>

<div>

Receive call changes in real time on your own server. For each application, create an API key with limited access.

**Panel path:** "Web service" (`/panel/webhooks`)

## Steps

1. In "Web service", create a webhook with an HTTPS address and enable the VoIP events.
2. Verify the HMAC signature of each request with the whsec key.
3. Ignore duplicate requests using X-Irnoti-Delivery.

## Notes

- Events: call.started, call.ended, call.inbound, call.voicemail, campaign.finished.
- Sample signature verification code is given in the webhooks documentation.

## Sample event

```
{
  "event": "call.ended",
  "data": { "callId": "812", "status": "answered", "durationSec": 94, "price": "18800" }
}
```

</div>
</details>
