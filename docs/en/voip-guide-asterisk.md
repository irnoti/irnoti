# VoIP tutorial: Your own Asterisk PBX

[← All categories](README.md) · [فارسی](../fa/voip-guide-asterisk.md) · **English** · [العربية](../ar/voip-guide-asterisk.md) · [Türkçe](../tr/voip-guide-asterisk.md) · [Русский](../ru/voip-guide-asterisk.md)

<div>

Click an item to open it.

</div>

<a id="voip-guide-agent"></a>
<details>
<summary>📘 <b>Installing the irnoti-asterisk agent</b></summary>

<div>

If you have an Asterisk PBX (or Issabel / FreePBX), a small program is installed on it that configures ARI and the dialplan automatically and stays connected to the platform over an outbound HTTPS connection. The business logic (price, duration cap, route, IVR) stays in the platform.

## Steps

1. Ask the system administrator to create an agent under "Admin → VoIP → Asterisk agents"; you receive the install command (and the token, shown only once).
2. Run the command on the Asterisk server with root access (with --dry-run you can get just a preview).
3. Set the trunk's inbound context to irnoti-inbound (in FreePBX/Issabel: a Custom Destination with irnoti-inbound,${EXTEN},1).
4. In the admin panel, the agent should show "Online" and "ARI connected".
5. Attach the VoIP number to this server and configure its route.

## Notes

- The installer changes only its own files (the /etc/asterisk/irnoti folder and marked blocks), takes a backup beforehand and rolls everything back on error.
- The ARI password never leaves your server, and the token is stored in the platform only as a hash.
- Complete removal: irnoti-asterisk uninstall --purge, then delete the agent in the admin panel.
- Troubleshooting: systemctl status irnoti-asterisk and journalctl -u irnoti-asterisk -f.
- The address given to --api is just the domain root (such as https://api.irnoti.com), without /v1 and without /api/v1; if it ends in /v1, the agent fails to connect to the API with a 404 error.

## Installation

```
curl -fsSL https://raw.githubusercontent.com/irnoti/asterisk-agent/main/scripts/install.sh | sudo bash -s -- \
  --api https://api.example.com --token irna_xxxxxxxxxxxxxxxx
```

</div>
</details>


<a id="voip-guide-sounds-sync"></a>
<details>
<summary>📘 <b>Custom IVR and message audio: automatic delivery to the PBX</b></summary>

<div>

Audio files you create in "Audio preparation for IVR" (WAV, SLN, µ-law or A-law format) reach the PBX behind the agent on their own a few seconds later, and deleting a file from the panel also removes it from the PBX. You no longer need to copy files by hand.

**Panel path:** "Audio preparation" (`/panel/voiceprep`)

## Steps

1. Create the file in "Audio preparation"; its full name on the PBX is written below the file name (such as irnoti-sync/u12/welcome).
2. In the voice menu, voicemail, call canvas or campaign, choose "Audio file" instead of text and pick the file from the list (or type the full name).
3. At startup and every time the list changes, the agent downloads new files, checks their SHA-256 and size, saves them in /var/lib/asterisk/sounds/irnoti-sync/ and removes deleted files.
4. PBX without an agent: download the file, put it in /var/lib/asterisk/sounds/irnoti/ (owner: the asterisk user) and enter the name irnoti/name without extension.

## Notes

- Writing and deleting happen only inside the irnoti-sync folder; every other file (including a manual irnoti folder) is left untouched.
- An agent installed before this feature must be updated to the new version and irnoti-asterisk install run again so that it gets permission to write to the sounds folder.
- For Asterisk and Issabel, "WAV 8 kHz" is the standard and safest format; Asterisk picks the appropriate format from the extension by itself and no reload is needed.

</div>
</details>


<a id="voip-guide-direct"></a>
<details>
<summary>📘 <b>Direct ARI connection (without an agent)</b></summary>

<div>

If your Asterisk server is reachable from the internet, you can register the ARI address and user in the admin panel instead of using the agent. The full guide to enabling ARI is in the documentation repository (VOIP-ASTERISK).

## Steps

1. Enable the HTTP server in http.conf and create a user in ari.conf.
2. Route calls to the Stasis application named irnoti in the dialplan.
3. Register the address, user and password in the VoIP server settings in the admin panel.

## Notes

- Be sure to put it behind HTTPS with IP restriction; ARI gives full access to the PBX.

</div>
</details>
