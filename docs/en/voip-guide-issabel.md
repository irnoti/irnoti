# VoIP tutorial: Complete setup with Issabel / FreePBX (step by step)

[← All categories](README.md) · [فارسی](../fa/voip-guide-issabel.md) · **English** · [العربية](../ar/voip-guide-issabel.md) · [Türkçe](../tr/voip-guide-issabel.md) · [Русский](../ru/voip-guide-issabel.md)

<div>

Click an item to open it.

</div>

<a id="voip-guide-pbx-check"></a>
<details>
<summary>📘 <b>Step 0: Get to know your server before you start</b></summary>

<div>

The next steps depend on two things: whether your PBX is Issabel/FreePBX or plain Asterisk, and whether your trunks are PJSIP or chan_sip (older). You find out with a few simple commands. Run all commands as the root user on the PBX server.

## Steps

1. Log in to the PBX server with SSH (e.g. with PuTTY or a terminal) and become the root user.
2. Check the Asterisk version: asterisk -V. Version 16 and later is fine.
3. View PJSIP trunks: asterisk -rx "pjsip show endpoints". If there is only one item named dummy_endpoint, PJSIP is not being used.
4. View chan_sip trunks: asterisk -rx "sip show peers". The name of each trunk (such as asiatech-6838) and the OK status in the last column matter.
5. If neither shows a trunk, the trunks have not been defined yet and must first be created from the Issabel panel under "PBX → PBX Configuration → Trunks".
6. Make sure the trunks are registered: asterisk -rx "sip show registry" should show Registered in the State column for every trunk.
7. Check the server clock: timedatectl. The time zone must be Asia/Tehran (setup instructions are in the "Server clock and security" section of this page).

## Notes

- If your trunks are chan_sip, the "outbound call" step uses Local/{number}@from-internal; if they are PJSIP, PJSIP/{number}@trunk-name.
- The browser softphone works only on PJSIP; a chan_sip PBX needs separate configuration.
- Copy each command exactly and read its output before continuing. If you see something like Unable to connect, Asterisk is not running: systemctl status asterisk.

## Summary of check commands

```
asterisk -V
asterisk -rx "pjsip show endpoints"
asterisk -rx "sip show peers"
asterisk -rx "sip show registry"
timedatectl
```

</div>
</details>


<a id="voip-guide-pbx-agent"></a>
<details>
<summary>📘 <b>Step 1: Create the agent and install it on the server</b></summary>

<div>

The agent is a small program installed on the PBX that connects to IRNoti automatically. This is done only by the system administrator, and no new port is opened on the server.

**Panel path:** "Asterisk agents (admin)" (`/admin/voip`)

## Steps

1. Go to "Admin → VoIP" and in the "Asterisk server agents" section click "New agent".
2. Give it any name (e.g. the server name). Keep the default in the "Trunk channel for dialing" field for now; we fix it in step 4.
3. After creation you see the install command and token once. Copy it; the token is not shown again (click "New token" for a fresh one).
4. Run the install command on the PBX server as root. If the output ends with "installed" and there is no error, this step is done.
5. Check the service: systemctl status irnoti-asterisk should show active (running), and you should see the message connected to the API in the log.
6. Return to "Admin → VoIP" and refresh the page. The agent card should have two green labels, "Online" and "ARI connected".

## Notes

- If you saw a 404 error on POST /hello during installation, the --api address is wrong: only https://api.irnoti.com (without /v1) is correct. The command shown in the panel is now generated correctly by itself.
- The warning "Unknown lvalue ReadWritePaths" on old servers (CentOS 7) is harmless; it just means an optional security restriction is not applied.
- Before the real installation, you can run the command with --dry-run to get only a preview.
- The installer backs up the files it changes and restores them if something breaks.

## After installation on the server (check)

```
systemctl status irnoti-asterisk
asterisk -rx "ari show apps"      # irnoti should be listed
asterisk -rx "dialplan show irnoti-inbound"
```

</div>
</details>


<a id="voip-guide-pbx-inbound"></a>
<details>
<summary>📘 <b>Step 2: Route the trunk's inbound calls to IRNoti (Issabel)</b></summary>

<div>

The agent has created a context named irnoti-inbound. Every inbound number that you want IRNoti to answer must go to this destination in Issabel. You first create a "custom destination" and then connect the inbound number to it. This is done from the Issabel web interface, not by editing files.

## Steps

1. Log in to the Issabel web panel (address https://server-IP) and open "PBX → PBX Configuration" from the menu.
2. In the list on the right, under Advanced, click "Custom Destinations", then "Add Custom Destination".
3. In the Custom Destination field write exactly: irnoti-inbound,${EXTEN},1 (with commas, no spaces). In Description write IRNoti. Click Submit Changes.
4. From the same list, under Inbound Call Control, click "Inbound Routes". If there is a route for your number, open it; otherwise click "Add Incoming Route".
5. In the DID Number field write the number without the leading zero (e.g. 2191018506); Iranian operators usually send the number without the zero. IRNoti accepts both 02191018506 and 2191018506.
6. At the bottom of the page, under Set Destination, set the first list to Custom Destinations and select IRNoti in the second.
7. Click Submit, then the red Apply Config button at the top of the page, and confirm.
8. Check on the server that the change was applied: grep -n "irnoti-inbound" /etc/asterisk/extensions_additional.conf should show a Goto line for your number.

## Notes

- Before changing the destination of a number in use, note its previous destination (e.g. IVR or extension) so you can restore it. If you see the word Error in Set Destination, the previous destination is not valid in Issabel; you can clear it with Clear Destination & Submit.
- The extensions_additional.conf and extensions_override_*.conf files are generated by Issabel itself; don't edit them by hand, because the next Apply Config erases them.
- If the inbound number on the trunk is defined with the from-trunk context (normal Issabel setup), this Inbound Route is enough and no trunk file change is needed. View the trunk's context with asterisk -rx "sip show peer trunk-name" | grep -i context.

## Custom destination value

```
irnoti-inbound,${EXTEN},1
```

</div>
</details>


<a id="voip-guide-pbx-number"></a>
<details>
<summary>📘 <b>Step 3: Register the number in IRNoti and buy it</b></summary>

<div>

The number must be defined in IRNoti and sold to a user so that its calls reach their route. A number with no owner or no enabled route returns the call to the PBX.

**Panel path:** "VoIP line and number sales (admin)" (`/admin/line-sales`)

## Steps

1. Admin: open "Admin → VoIP line and number sales" and in the "VoIP numbers" section click "Custom list".
2. Enter the number (no spaces, e.g. 2191018506 or 02191018506), give it a title, and set the sale price (rial) and period length. If the price is left empty, the number is only registered and is not for sale.
3. In the "VoIP server" list, choose your server (agent). This field is optional and can also be changed later from each row's "Server" column.
4. Click "Add to shop"; the message "1 item added" should appear.
5. User: with your own user account, open "VoIP number" in the panel and buy the number (from the wallet). After purchase it should appear as active in "My numbers".
6. User: in "My numbers — Inbound calls" (/panel/voip/inbound), find the number's card, set the destination (e.g. a mobile number), enable the route and save.

## Notes

- If the number is registered with 0 and the operator sends it without 0 (or vice versa), no problem: IRNoti treats both forms and the 98, +98 and 0098 forms as the same.
- If a call reaches IRNoti but is "sent back", check in order: the number has "sold" status, has not expired, has an owner, and its route is enabled and saved.
- Each number's price and renewal can be changed later from this same page; there is also bulk pricing for a series of numbers.

</div>
</details>


<a id="voip-guide-pbx-outbound"></a>
<details>
<summary>📘 <b>Step 4: Outbound calls (dialing channel and trunk)</b></summary>

<div>

When your route says "call this number", IRNoti must know which Asterisk channel to dial it through. This is the "Trunk channel for dialing" setting in the agent settings, and it depends on your PBX type.

**Panel path:** "Asterisk agents (admin)" (`/admin/voip`)

## Steps

1. If your PBX is Issabel/FreePBX (our recommendation): set the value to Local/{number}@from-internal. Dialing then goes through Issabel's own Outbound Routes and leaves through the right trunk, just like your own extensions. You don't need to guess the operator's number format yourself.
2. If you have plain Asterisk with PJSIP: PJSIP/{number}@trunk-endpoint-name.
3. If you have plain Asterisk with chan_sip: SIP/trunk-name/{number}.
4. In "Admin → VoIP" click "Settings" on the agent card, change the "Trunk channel for dialing" field and click "Save". Be sure to keep the {number} placeholder.
5. Wait up to a minute for the change to apply.
6. In Issabel: open "PBX Configuration → Outbound Routes" and find the route that matches the destination number pattern (e.g. mobile). In Trunk Sequence for Matched Routes, put first a trunk that allows outbound calls and has credit, then Submit and Apply Config.
7. If "Route CID" is filled, align it with the number of the line the call leaves from; some lines allow outbound calls only with their own number.
8. Set the line capacity: if your outbound line is single-channel, set the "Outbound line concurrent channel count" field in the agent settings to 1. The panel's two-way call (click-to-call) needs two channels at once (one for your phone and one for the destination), so on a single-channel server it is disabled and the reason is shown to the user. If the line is multi-channel, enter the real number (e.g. 30) or leave it empty.

## Notes

- The default PJSIP/{number}@trunk does not work on a PBX without PJSIP; the call drops immediately without ringing.
- Some operators return "busy" (486 Busy) instead of a credit message when the outbound line has no credit; check the line's credit before looking for other errors.
- Changing this setting needs no restart (that one minute is enough).

## Sample dialing channel values

```
# Issabel / FreePBX (recommended)
Local/{number}@from-internal

# plain Asterisk, PJSIP
PJSIP/{number}@my-trunk

# plain Asterisk, chan_sip
SIP/my-trunk/{number}
```

</div>
</details>


<a id="voip-guide-pbx-test"></a>
<details>
<summary>📘 <b>Step 5: First test call</b></summary>

<div>

Now we try everything with a real call. You need two phones: one to place the call and one (which must be on, free and without call forwarding) as the destination.

**Panel path:** "Call reports" (`/panel/voip/reports`)

## Steps

1. In IRNoti, point the number's route to another mobile (the destination) and make sure the destination phone is on, free and has no forwarding.
2. Open two terminals on the server. In the first: journalctl -u irnoti-asterisk -f to watch the agent log live. In the second: asterisk -rvvv.
3. Call the IRNoti number with the first phone.
4. Expected: the destination phone rings. Answer, talk for a few seconds and hang up.
5. In the user panel, open "Call reports" (/panel/voip); the call should be recorded with status "Answered" and the talk duration.
6. If any step did not happen, go to the "Troubleshooting" section at the bottom of this page and find the symptom you observed.

## Notes

- If the call reaches the old IVR or extension, either the call did not reach IRNoti or IRNoti sent it back (the causes are in troubleshooting).
- If you hear "the subscriber is not available on the network", first make sure the destination phone is not off or forwarded; in our test this was the problem and the route worked perfectly.
- Wait a minute after each test for the report to appear in the panel.

## View recent calls on the server

```
grep -n "irnoti-inbound\|ari/channels?endpoint" /var/log/asterisk/full | tail -5 | cut -c1-200
```

</div>
</details>
