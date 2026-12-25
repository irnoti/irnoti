# VoIP tutorial: Campaigns and voice verification codes

[← All categories](README.md) · [فارسی](../fa/voip-guide-campaigns.md) · **English** · [العربية](../ar/voip-guide-campaigns.md) · [Türkçe](../tr/voip-guide-campaigns.md) · [Русский](../ru/voip-guide-campaigns.md)

<div>

Click an item to open it.

</div>

<a id="voip-guide-campaigns"></a>
<details>
<summary>📘 <b>Automated call campaign</b></summary>

<div>

A voice message or phone survey is played to a list of numbers. Calls are made only within the permitted window (default 9 to 21 Tehran time) and within the concurrency limit.

**Panel path:** "Campaigns and voice OTP" (`/panel/voip/campaigns`)

## Steps

1. Enter the campaign name and message text (or an audio file).
2. For a survey, define the meaning of each digit (e.g. 1 = confirm).
3. Paste the numbers or read them from the phonebook.
4. Start the campaign; you can pause or cancel at any time.
5. See each number's outcome (answered/not, digit pressed) in the results.

## Notes

- Unanswered numbers are retried after an interval.
- Campaign completion is announced with the campaign.finished webhook.
- You are charged only for answered calls.

## API

```
curl -X POST https://api.irnoti.com/api/v1/voip/campaigns \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"name":"Installment reminder","kind":"broadcast","script":{"message":{"text":"Hello, your installment is due."}},"numbers":["09121234567"]}'
```

</div>
</details>


<a id="voip-guide-otp"></a>
<details>
<summary>📘 <b>Voice verification code (OTP)</b></summary>

<div>

When the SMS doesn't arrive or the contact doesn't read SMS, the code is read out in a phone call.

**Panel path:** "Campaigns and voice OTP" (`/panel/voip/campaigns`)

## Steps

1. In the panel: enter the contact's number and click "Call with code".
2. In the API: supply the code yourself or let the system generate it (in that case it is returned in the response).

## Notes

- At most 10 requests per minute are allowed.
- The code is 4 to 8 digits and is repeated twice.

## API

```
curl -X POST https://api.irnoti.com/api/v1/voip/otp \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"to":"09121234567","code":"482913"}'
```

</div>
</details>
