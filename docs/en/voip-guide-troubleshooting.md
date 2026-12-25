# VoIP tutorial: Call troubleshooting

[← All categories](README.md) · [فارسی](../fa/voip-guide-troubleshooting.md) · **English** · [العربية](../ar/voip-guide-troubleshooting.md) · [Türkçe](../tr/voip-guide-troubleshooting.md) · [Русский](../ru/voip-guide-troubleshooting.md)

<div>

Click an item to open it.

</div>

<a id="voip-guide-ts-agent"></a>
<details>
<summary>📘 <b>The agent doesn't come online or returns a 404 error</b></summary>

<div>

If after installation the agent did not become "Online" in the panel, or the installation ended with an error, it is usually one of the following.

## Steps

1. The error "HTTP 404 … /v1/api/v1/agent/hello" means the --api address ends in /v1. Run the install command again with the root address (https://api.irnoti.com).
2. A 401/403 error means the token is wrong or revoked; in "Admin → VoIP" click "New token" and run the new command.
3. If the service is not running: check systemctl status irnoti-asterisk and journalctl -u irnoti-asterisk -n 50 --no-pager.
4. If the agent is online but lacks "ARI connected": asterisk -rx "ari show users" should show the irnoti user and asterisk -rx "ari show apps" should show the irnoti application. If not, run the installation again.
5. The server needs outbound access to api.irnoti.com on 443: curl -sS https://api.irnoti.com/ should respond.

## Notes

- There is no need to open an inbound port on the server; only an outbound HTTPS connection is needed.

</div>
</details>


<a id="voip-guide-ts-busy"></a>
<details>
<summary>📘 <b>You get a busy tone after calling</b></summary>

<div>

A busy tone means the call was dropped somewhere after reaching the PBX. The first thing is to see where the call went.

## Steps

1. After the call, run: grep -n "irnoti-inbound\|from-pstn-legacy\|invalid extension" /var/log/asterisk/full | tail -10 | cut -c1-200.
2. If you saw Stasis(irnoti,inbound,…) immediately followed by Goto(from-pstn-legacy…) and invalid extension: the call reached IRNoti but IRNoti did not accept it. Check the number in "VoIP line and number sales": status "sold", has an owner, expiry date in the future, and in "My numbers" the route is enabled and saved.
3. If there is no line with irnoti-inbound at all: the call never reached IRNoti. Check the Inbound Route in Issabel and its destination (step 2), and that you clicked Apply Config.
4. If a Dial(...) went to the trunk and 486 Busy or 480 came back: the problem is the outbound line; check the line's credit and permission.
5. In the agent settings, "Default context for a number without a route" must be a context that really exists on the server, or be left empty; if you enter a name that doesn't exist, calls without a route always get a busy tone.

## Notes

- To see the full path of a call: keep asterisk -rvvv open and call at the same time; each dialplan command is printed as it happens.

## Quick check

```
asterisk -rx "ari show apps"
asterisk -rx "dialplan show irnoti-inbound"
grep -n "irnoti-inbound" /etc/asterisk/extensions_additional.conf
```

</div>
</details>


<a id="voip-guide-ts-nodial"></a>
<details>
<summary>📘 <b>The call reaches IRNoti but the destination phone doesn't ring</b></summary>

<div>

This means inbound is fine and the problem is in outbound dialing.

## Steps

1. Find this line in the log: grep -n "ari/channels?endpoint" /var/log/asterisk/full | tail -2. The endpoint value should be the one you saved in the agent settings.
2. If you still see PJSIP/…@trunk although the PBX has no PJSIP: change the dialing channel in the agent settings, save and wait a minute (step 4).
3. If you see Local/…@from-internal: grep -E "Dial\(|DIALSTATUS|Got SIP response" on that call's log shows what the trunk answered.
4. 486 Busy, 403 Forbidden or 402 Payment Required means the operator rejected the outbound line; check the credit, outbound call permission and Route CID.
5. In a panel two-way call, if your own phone rang but the destination didn't and you see DIALSTATUS=CHANUNAVAIL in the log, usually the outbound line is single-channel (your phone took the first channel and no second one is free) or the agent's dialplan still has the old channel: asterisk -rx "dialplan show irnoti-outbound" should show Dial(Local/${EXTEN}@from-internal,60). For a single-channel line, set the capacity to 1 in the agent settings so two-way calling is disabled.
6. If Dial went to the trunk and the operator's "subscriber is unreachable" message played: the destination phone is off, out of coverage or forwarded. Try another mobile.

## Notes

- If only one of your lines allows outbound calls, put that trunk first in the Outbound Route and set the Route CID to that line's number.

## Result of dialing a call

```
grep -n "Called SIP\|DIALSTATUS\|Got SIP response\|is ringing\|is busy" /var/log/asterisk/full | tail -10 | cut -c1-200
```

</div>
</details>


<a id="voip-guide-ts-time"></a>
<details>
<summary>📘 <b>Server clock and security after setup</b></summary>

<div>

A correct server clock is needed for reading logs and matching them with reports. After setup, a few security tasks should also be done.

## Steps

1. Set the clock to Tehran: timedatectl set-timezone Asia/Tehran and turn on automatic synchronization: timedatectl set-ntp true (if it errors: yum install -y chrony && systemctl enable --now chronyd).
2. For Asterisk to pick up the new time, restart it when there is no active call: asterisk -rx "core restart when convenient". A restart drops ongoing calls.
3. If you have shown the trunk registration password anywhere (chat, ticket, screenshot), change it in the operator's panel, also set the new password in Issabel under Trunks, and click Apply Config.
4. If the agent token has leaked or been shown, replace it in "Admin → VoIP" with "New token" and run the new install command on the server.
5. After testing, restore test destinations to their original state (e.g. if the number previously went to an IVR, restore its destination in Issabel).

## Notes

- Dates are stored in UTC in the IRNoti database and shown in the Jalali calendar in the panel; so the PBX server clock only affects that server's own logs.

## Clock commands

```
timedatectl
timedatectl set-timezone Asia/Tehran
timedatectl set-ntp true
date
```

</div>
</details>


<a id="voip-guide-ts-webphone"></a>
<details>
<summary>📘 <b>The in-panel phone doesn't connect or has no audio</b></summary>

<div>

A "Failed" status or missing audio is almost always due to PBX configuration. Proceed based on the symptom.

**Panel path:** "Softphone" (`/panel/voip/softphone`)

## Steps

1. "Failed" status and a WebSocket error in the browser console: sipWsUrl is wrong, the port or proxy is closed, or the certificate is not valid for that domain. A CDN Origin certificate is not valid for direct browser use; terminate TLS on the CDN (CDN step).
2. module load res_pjsip_transport_websocket.so returns "Unable to load": chan_sip is still loaded; after noload Asterisk must be restarted, a reload is not enough.
3. odbc show reports "Number of active connections: 0" and "Last fail connection attempt" for irnoti-pjsip: the MySQL ODBC driver version 5 has its own library and without Socket= looks for /tmp/mysql.sock. Find the socket path with SELECT @@socket, put the line Socket=path under [irnoti-pjsip] in /etc/odbc.ini (the new script writes it itself) and run asterisk -rx "module reload res_odbc.so"; if that fails, check Database=, the user and password in res_odbc.conf and /var/log/asterisk/full.
4. Registration fails (401 or 403): click "New password" and connect again; on the PBX check pjsip list endpoints and odbc show.
5. Creating an account errors (softphone_unavailable or 502): sipDomain and sipWsUrl are missing from the VoIP server settings, or the agent/ARI is unavailable, or the ARI user is read-only.
6. "Unknown column" or a ps_endpoints error in the log: the ps_* tables were not created with the official Asterisk migration for that version.
7. Registration succeeds but there is no audio at all (the panel shows "Audio path did not open"): audio does not go through the CDN and goes directly to the PBX's public IP. On the router (e.g. MikroTik: IP → Firewall → NAT, chain=dstnat) forward the rtpstart to rtpend range (default 10000-20000) with protocol udp (not tcp) from the public IP to the PBX's internal IP; the script prints this rule at the end. If the router has several public IPs, the PBX's audio must also leave from that same IP (an srcnat rule for udp on the same RTP range with to-addresses=public-IP, above masquerade), otherwise the browser's NAT discards packets arriving from another IP and only your voice reaches the other side; the panel shows "No audio is arriving from the PBX". The script opens the PBX's own firewall. rtp.conf must have icesupport=yes and [ice_host_candidates] with "internal-IP => public-IP" (the script writes it with --public-ip or auto-detection).
8. The browser doesn't ask for the microphone or you see "Microphone permission not granted": the page must be HTTPS, the site's microphone permission must not be blocked, and a microphone (or headset) must be connected and enabled in Windows (JsSIP reports any microphone error with this same message). In the browser Console: navigator.mediaDevices.getUserMedia({audio:true}).catch(e=>console.log(e.name)).
9. A call returns "SIP Failure Code" or 500 and the log has "Unable to retrieve PJSIP transport transport-wss": the server's sipTransport is not transport-ws, or the ARI user/agent created the account before the setting; fix sipTransport and click "New password".
10. "Session timer minimum expires time must be 90" or "Incompatible SDP" in the log: Asterisk reads the numbers in ps_endpoints as 0 (ODBC driver). The script tests and fixes this automatically: run it again.
11. Outbound calls give "No channel type registered for SIP": chan_sip was turned off with noload; run the script again to bring it back.
12. Settings vanished after Apply Config in FreePBX/Issabel: move the blocks to the *_custom.conf files (such as http_custom.conf and pjsip_custom.conf).

## Notes

- Every script change has a backup: /var/lib/irnoti-asterisk/pjsip-backup/. See the current state with --check.

## Quick check

```
asterisk -rx "module show like pjsip_transport_websocket"
asterisk -rx "pjsip show transports"
asterisk -rx "pjsip list endpoints"
asterisk -rx "odbc show"
asterisk -rx "http show status"
```

</div>
</details>
