# VoIP tutorial: Inbound calls

[← All categories](README.md) · [فارسی](../fa/voip-guide-inbound.md) · **English** · [العربية](../ar/voip-guide-inbound.md) · [Türkçe](../tr/voip-guide-inbound.md) · [Русский](../ru/voip-guide-inbound.md)

<div>

Click an item to open it.

</div>

<a id="voip-guide-inbound"></a>
<details>
<summary>📘 <b>Inbound call route for each number</b></summary>

<div>

For each VoIP number you specify where inbound calls go. The destination can be a number, extension, team, voice menu, time condition, voicemail or hang-up.

**Panel path:** "My numbers" (`/panel/voip/inbound`)

## Steps

1. Open the number in "My numbers".
2. Choose the destination type and pick the component you created from the list.
3. For the "no answer" case, set a fallback destination (e.g. voicemail).
4. View the chain of destinations with "Preview route" and save.

## Notes

- A chain may have up to 40 steps, and loops (e.g. two time conditions pointing back to each other) are rejected on save.
- If you don't create a route for a number, calls behave according to the PBX's default settings.

</div>
</details>


<a id="voip-guide-time"></a>
<details>
<summary>📘 <b>Time conditions: working hours and holidays</b></summary>

<div>

You create a "working hours" condition and say who answers during hours and what happens outside them (or on holidays). All times are Tehran time.

**Panel path:** "Time conditions" (`/panel/voip/inbound/time`)

## Steps

1. Enter a name for the condition (e.g. "Office hours").
2. Specify the weekdays and time range (like 09:00 to 17:00); several ranges per day are also possible.
3. Add holiday dates.
4. Choose the "during hours" and "outside hours" destinations.

## Notes

- One condition can be used on several numbers.
- A time condition can lead to another time condition (e.g. lunch), provided it does not create a loop.

</div>
</details>


<a id="voip-guide-teams"></a>
<details>
<summary>📘 <b>Teams and groups</b></summary>

<div>

Put several people in a team and say how calls should ring among them.

**Panel path:** "Teams and groups" (`/panel/voip/inbound/teams`)

## Steps

1. Add members (by number or extension).
2. Choose the ring strategy: all at once, sequential or round-robin.
3. Set the ring timeout (seconds) and the fallback destination for when no one answers.

## Notes

- For a sales team, "all at once" gives the fastest answer; for support, "round-robin" shares the load fairly.

</div>
</details>


<a id="voip-guide-ivr"></a>
<details>
<summary>📘 <b>Voice menu (IVR)</b></summary>

<div>

A menu like "press 1 for sales, 2 for support". Each digit leads to a destination.

**Panel path:** "Voice menu" (`/panel/voip/inbound/menus`)

## Steps

1. Write the welcome message text (it is converted to speech).
2. Choose a destination for each digit 0 to 9.
3. Specify how many times the message repeats if the caller presses nothing or an invalid digit, and what happens after that.
4. Connect the menu to a number in "My numbers".

## Notes

- A menu can lead to another menu (submenu).
- Keep messages short; callers won't remember more than 4 options.

</div>
</details>


<a id="voip-guide-extensions"></a>
<details>
<summary>📘 <b>Extensions</b></summary>

<div>

You create an extension number (such as 101) for each person and say whether it rings their softphone and/or an external number.

**Panel path:** "Extensions" (`/panel/voip/inbound/extensions`)

## Steps

1. Enter the extension number and name.
2. Specify whether it rings the softphone, the mobile number or both.
3. Use the extension in a team or number route.

</div>
</details>


<a id="voip-guide-blocklist"></a>
<details>
<summary>📘 <b>Block list</b></summary>

<div>

Block nuisance numbers. Their calls are dropped without ringing and cost nothing.

**Panel path:** "Block list" (`/panel/voip/inbound/blocklist`)

## Steps

1. Enter the full number or prefix.
2. Write the reason (optional) and save.
3. To unblock, delete the row.

</div>
</details>
