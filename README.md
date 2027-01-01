# Orchestrator for Heltec WiFi LoRa 32 V4 OLED R2

I combine a MeshCore repeater, a separately addressed Room Server and an optional LetsMesh MQTT Observer on one radio. This build is for **ESP32-S3, 16 MB flash, 2 MB PSRAM, OLED**. I do not support R8, TFT, V3, Companion or standalone Room Server images with this installer.

## Install on Windows

[Download Orchestrator R2 Setup](https://github.com/ufo8mycow14/Orchestrator/releases/latest/download/Orchestrator-R2-Setup.exe) from [my releases](https://github.com/ufo8mycow14/Orchestrator/releases/latest). I include the signed application in the installer. The Windows executable has a SHA-256 checksum and a detached Ed25519 signature over the checksum file. It does not have a Windows Authenticode certificate. Check the download source and checksum before opening it.

1. Connect one supported R2 with a data-capable USB cable, attach its antenna, supply continuous power and close serial monitors. Select the matching USB device. The installer shows the serial number.
2. Choose **Existing station** for a confirmed FieldLink F2.8.4 or newer R2 repeater with a saved profile, or for an installed Orchestrator. Keep the Wi-Fi fields empty to reuse saved credentials. The installer leaves a different publisher intact and refuses an unsupported role or downgrade.
3. Choose **Blank board** only for an empty flash chip. Enter your own 12–15 character administrator secret without spaces and your 2.4 GHz Wi-Fi details. Save the secret privately. For this option I download Espressif's pinned USB tool from its releases, verify it and check the chip, security state and empty flash. This option refuses non-empty flash. Do not use it to erase stock firmware or recover an existing identity.
4. Choose whether to allow future automatic installs. Confirm the hardware and power, then click **Install and check updates**. Setup configures the public verification key and update source automatically. It requires internet access on the radio, including DNS and HTTPS. Network time may also be needed. A check can install a newer signed release.
5. Keep USB and power attached through the restart and reception checks. Wait for the signed update check to pass. If Wi-Fi fails after the installation, run **Existing station** again to correct it. If blank-board setup stops after writing the application, try **Existing station** to finish commissioning. A board without verified firmware or a supported layout needs separate recovery.

I do not store your station passwords on the computer. The board stores them locally. Keep physical access to the radio and its USB port private.

## Signed updates

I sign the firmware once for all owners. Each R2 uses the same public verification key. You keep your own station identity, Wi-Fi password and administrator secret. You do not need a signing key, GitHub account, access token or dashboard certificate.

- Attach the antenna and use continuous power. Keep the board powered throughout installation, restart and the two-minute reception check.
- Use **2.4 GHz Wi-Fi with internet access** for updates. LoRa relays messages. It does not carry the firmware image. Keep the station in normal power mode with secondary radios enabled. Close the dashboard, finish any weather lookup and turn off Meet before updating.
- Check `field github` over USB at 115200 baud. Look for `configured=1`, `wifi=1`, `mains=1` and `state=up-to-date`. `field github check` installs a newer eligible release when one is available. It can queue until the radio has been up for two minutes and idle for ten seconds.
- `field github auto on` enables unattended checks after startup and then every six hours. `field github auto off` leaves manual checks available. Network failures may suspend checking. Correct the connection, then use `field github check`.
- `field update` shows the release, active slot and recovery state. A confirmed station reports `safe=1 key=1 trial=0`. The first installation has no earlier image. A later signed update uses the other slot, checks the saved configuration and tests reception before confirmation. A failed trial can return to the previous confirmed image. Avoid power interruptions.
- For connection troubleshooting, `field github diagnostics` shows the last redirect hop, HTTP status, TLS result and request duration. It does not display credentials.
- A different publisher is never replaced. My verification key is `4941b6bd9fd4d6cb09bd12114ac5e58df6d5cbd5a97651bcc683601356aadee0`. The release includes a signed manifest, its matching application and a signed USB/LAN package. Never flash the application alone at address zero.

## Station setup

I include **on-demand fire bans only**. A fire-ban command or a local fire preview requests the official declaration. Orchestrator does not poll for incidents, monitor pagers or issue unsolicited fire alerts.

Use a local USB serial terminal with newline endings. Close other serial programs first. I keep forwarding and advertisements off on blank installations. Before transmitting, check the applicable local rules, frequency, bandwidth, spreading factor, coding rate, transmit power and regional forwarding policy. Use `get radio`, `get tx`, `get repeat` and `region default` to review settings. Apply the appropriate `set radio` parameters and restart before using `set repeat on`. Existing FieldLink repeater settings are retained.

| Purpose | Commands and behaviour |
|---|---|
| Check the services | `field orchestrator`, `field settings`, `field status`, `field memory`, `field health` |
| Signal reports | `set test.mode simple`, `set test.mode detailed` or `set test.mode off`. Send `!Test` in the conversation. Check `field test`. An external room reply confirms contact with the room. It cannot measure the original sender's path. |
| Weather and fire bans | Set the station's own latitude and longitude locally, then use `set weather.location` followed by the place name and state, and `set weather.mode on`. Check `get weather.mode`. Use `field weather preview` then `field weather show`, or `field fire preview` then `field fire show`, without sending a mesh reply. |
| Forecasts | Send `!weather Malvern SA` or `!fc Salisbury North`. With no place, the station replies with help. A query discloses the requested place to Visual Crossing, including when sent in a private room. |
| Fire bans | `!Fireban`, `!FDR`, `!TBD`, `!FDS` and `!🔥` request **tomorrow's South Australian Total Fire Bans**. Check the date and the [SA CFS district listing](https://www.cfs.sa.gov.au/warnings-restrictions/restrictions/total-fire-bans-ratings/). A missing or delayed response is never clearance to light a fire. |
| Wi-Fi | `set wifi demand` for on-demand work, `set wifi on` for continuous Observer access. `set wifi off` also holds updates. `get wifi.status` reports the connection. |

### Private room

The room starts off and uses a separate identity and access list. Over USB, enter `field room owner` followed by a space and a private 12–15 character secret. Repeat with `field room member` and a different secret. Keep both separate from the station administrator password. Set `field room name` followed by the desired name, then use `field room on` and `field room advert`. Discover the room in a compatible MeshCore client and log in with the member secret. Never send passwords on Public.

Use `field room` for counters, `field room settings` for intervals and `field room post` followed by text for a local post. `field room get acl` lists clients. `field room setperm` takes the full public key, a space and 0 to remove, 1 for read-only, 2 for posting or 3 for administration. Rotate shared secrets when withdrawing shared access. `field room off` pauses the room. The last 32 posts are held in RAM and disappear on restart.

### Other people's rooms and channels

I keep discovery separate from membership. Repeating traffic needs no login. Hosting your own room does not enrol you in other rooms. A room advert identifies a server, but says nothing about who may post or run a bot.

1. Connect the installed R2 over USB. In the matching Windows installer, select **Existing station**, select your USB device and choose **Room access**. You can use this without installing again.
2. Choose **Refresh**. **Heard** lists up to 16 rooms whose signed adverts the radio received since boot. It can take time to hear one. Select a row to see the full public key. You can also paste a key the operator gave you.
3. Verify the full key with the operator and get permission for automated replies. If they use a list of approved clients, select **Client public key** and give them that public key. Ask for posting access. Never share a private key or an administrator password.
4. Select **Join room** and enter the member password locally. Leave it blank only for pre-approved client access. The radio saves the membership and tries to connect when airtime permits. **Refresh** to check the slot. **Online** means the room granted posting rights and acknowledged the connection. A read-only room gets no replies. If access changes, use **Leave selected** and join again.
5. Enable the desired test and weather services. Send a command as a new chat message. Orchestrator answers in the same conversation and skips historical posts. It never copies the conversation to Public or another room. All conversations share the station's limits, so a busy station may skip a reply.

I also support these local USB commands. Replace `N` with a slot number and `KEY` with the full hexadecimal key. Keep passwords and channel keys out of messages and terminal logs.

| Purpose | USB command |
|---|---|
| Check the directory and connections | `field rooms`, `field rooms heard N` and `field rooms joined N` |
| Create or display the separate client public key | `field rooms identity` |
| Join up to four rooms | `field rooms join KEY` for an approved client, or append a space and the member password of up to 15 characters |
| Remove the membership from slot 1–4 | `field rooms leave N` |
| Add an authorised encrypted channel in slot 1–3 | `field channel set N KEY` with the channel's 32 or 64 hexadecimal digits. Public is already built in. |
| Remove an extra channel | `field channel clear N` |

### LetsMesh MQTT Observer

Observer starts off. Enabling it shares on-air frames, observer identity, reception data and timing with the selected external broker. Public content, advertisements and locations may be visible. Enable only with permission to publish. I keep station and room secrets out of the reports.

1. Use `set wifi on`. Check `get wifi.status`.
2. Enter `field observer iata` followed by your three-letter geographic code. Select `field observer broker us` or `field observer broker eu`.
3. Set an optional reporting name with `field observer origin`, then use `field observer on`.
4. Check `field observer` for an online connection, sent frames, queue depth and losses. `field observer settings` shows the active filters. `field observer diagnostics` shows transport, TLS and broker results. Confirm reception in LetsMesh.
5. Use `field observer off` to stop. The queue holds up to 32 frames. Unavailable networking can drop reports while repeating continues.

The default is received packets and status over verified secure WebSockets. Optional USB settings under `field observer` include `rx on/off`, `tx on/off/advert`, `packets on/off`, `raw on/off`, `status on/off`, `filter all/adverts/no-adverts`, `advert.verify on/off`, `neighbors on/off`, `neighbors.interval` in hours (12–336), `interval` in minutes (1–60) and `breaker.interval` in minutes (10–30). Use one broker at a time. Optional owner and email metadata are shared with that broker if configured.

I supply this as a combined R2 build. Test room delivery, external reporting and recovery on your own hardware before relying on a remote station. MeshCore licence terms accompany this distribution.
