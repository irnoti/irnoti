# VoIP tutorial: Live control and softphone

[← All categories](README.md) · [فارسی](../fa/voip-guide-live.md) · **English** · [العربية](../ar/voip-guide-live.md) · [Türkçe](../tr/voip-guide-live.md) · [Русский](../ru/voip-guide-live.md)

<div>

Click an item to open it.

</div>

<a id="voip-guide-live"></a>
<details>
<summary>📘 <b>Live calls, listen-in, whisper and conference</b></summary>

<div>

See calls in progress and act on them. A supervisor can listen for quality control or join the conversation.

**Panel path:** "Live calls and conference" (`/panel/voip/live`)

## Steps

1. The list of live calls refreshes every few seconds.
2. Use hang up, hold or transfer to another number on the call's row.
3. Listen-in: enter the supervisor's number; you only listen.
4. Whisper: only the agent hears your voice.
5. Barge in: both parties hear you.
6. For a conference, create a room and add numbers; close the room when finished.

## Notes

- These features need a PBX that supports the capability; otherwise you see a "not supported" message.
- Use listen-in and whisper in compliance with the law and with notice to staff.

</div>
</details>


<a id="voip-guide-softphone"></a>
<details>
<summary>📘 <b>Softphone in the browser</b></summary>

<div>

Make and answer calls right here in the panel, with no phone or software: dialer, call, hang up, mute and incoming ring. You can also enter the same account into any SIP app (such as Linphone).

**Panel path:** "Softphone" (`/panel/voip/softphone`)

## Steps

1. Create an account in "Softphone" (enter a device name; the username and password are shown).
2. In the "Phone" section, click "Connect phone"; the account is registered on the PBX automatically and the status becomes "Ready". You don't type the password anywhere.
3. Grant the browser microphone permission.
4. Dial the number and click "Call", or click "Answer" or "Reject" on an incoming call. During a call you can mute or press keys (e.g. for the other side's voice menu).
5. If the password leaks, click "New password" and connect again.

## Notes

- Outbound calls are controlled, capped and charged to the wallet like a regular call.
- If the status becomes "Failed" or it doesn't connect, the PBX is not yet ready for softphones: see the "Softphone on your own PBX" section.
- HTTPS is required for websites, and the browser asks for microphone permission on the first call.

</div>
</details>
