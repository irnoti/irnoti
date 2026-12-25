# VoIP tutorial: Getting started

[← All categories](README.md) · [فارسی](../fa/voip-guide-start.md) · **English** · [العربية](../ar/voip-guide-start.md) · [Türkçe](../tr/voip-guide-start.md) · [Русский](../ru/voip-guide-start.md)

<div>

Click an item to open it.

</div>

<a id="voip-guide-start"></a>
<details>
<summary>📘 <b>Roadmap: from buying a number to your first call</b></summary>

<div>

The steps below are the shortest path to setting up a simple call centre. Each step is explained in the following sections of this page.

## Steps

1. Buy a number from "VoIP number" and top up your wallet.
2. In "Extensions", create an extension for each team member.
3. In "Teams and groups", group the people who should ring together.
4. In "Time conditions", define working hours and holidays.
5. In "Voice menu", build a "press 1 for sales…" menu if needed.
6. In "My numbers", choose each number's destination and preview the route.
7. Make a test call and check the result in "Call reports".

## Notes

- Build the pieces from last to first: final destinations (extension, team) first, then menu and time condition, and finally the number route.
- You build each piece once and use it in several routes.

</div>
</details>


<a id="voip-guide-projects"></a>
<details>
<summary>📘 <b>VoIP project: four usage modes</b></summary>

<div>

First you decide how you want VoIP; each project has one mode, and you can create several projects with different modes.

**Panel path:** "VoIP projects" (`/panel/voip/projects`)

## Steps

1. I buy a line and you host it: buy the number, add it to the project and set the inbound call route; everything is on our servers.
2. I buy a line and host it myself: add the number to the project and create a "trunk from us"; enter the username, password and address as a SIP trunk with registration in your own PBX.
3. I don't buy a line, manage my own PBX: run the Agent install command on the PBX, define your own operator trunk and register your numbers; menus, teams and softphones are built on your PBX from this same panel.
4. Shared service only: nothing is needed; use the shared lines for voice OTP, phone verification, campaigns and softphone.
5. If the PBX has several IPs or domains, enter them under "Addresses and backup addresses" so the app and softphone automatically move to the next address when the primary is down.

## Notes

- See each trunk's status (connected, disconnected, error) with "Health check"; "Sync" rewrites the trunk on the server.
- In your-own-PBX mode, call costs are with your own operator; we charge only the management fee according to the price plan.

</div>
</details>


<a id="voip-guide-outbound"></a>
<details>
<summary>📘 <b>Outbound call (two-way)</b></summary>

<div>

Your own phone rings first; when you answer, you are connected to the destination. The number shown to the contact is your VoIP number.

**Panel path:** "Outbound call" (`/panel/voip`)

## Steps

1. Enter your own mobile/phone number in "From" and the destination in "To".
2. Optionally select a VoIP number as the displayed number.
3. To record, turn on the recording option and confirm consent (both parties are informed).
4. Click "Place call" and answer your phone.

## Notes

- Call duration is automatically capped by the wallet balance; the account never goes negative.
- The cost is based on started minutes and deducted after the call ends.
- International calls work only if an administrator has enabled them.

## API

```
curl -X POST https://api.irnoti.com/api/v1/voip/calls \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"from":"09121234567","to":"02122334455","record":false}'
```

</div>
</details>
