# What happens when the app is removed?

**The C5 has run the [webOS control app](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/v0.1.7/C5-core-offline/webos/README.md).** On first launch it asked for access. After explicit approval the screen showed **Compatibility verified** and **Ready to install**. The latter refers to the audio software. Installing the IPK places the controller and module files inside the package, with no startup entry and no driver loaded.

The app package, the audio backend and LG's saved setting have different lifetimes. [Homebrew Channel v0.8.0 asks webOS to remove a package by ID](https://github.com/webosbrew/webos-homebrew-channel/blob/v0.8.0/services/service.ts#L252-L272). We have no verified callback from that operation to undo external changes. Removing just the app could leave the controller running and the saved setting in place.

| Action | What should remain |
| --- | --- |
| Install the IPK | The webOS interface, local service and unused payload files. The TV's original HDMI configuration stays in place. |
| Review access → Allow access | Homebrew Channel authorizes the package service. On an update, webOS may require approval again. |
| Install on Overview | A disabled controller, the matching driver file, a startup entry and an installation receipt. DTS stays off. |
| Enable either [loading mode](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Persistent-launcher) | The saved `TrueHD+dts` setting and a separate activation record for the chosen policy. |
| Disable | The original HDMI setting and the disabled software, including the installation receipt. |
| Restore TV and uninstall | The verified original setting and the webOS app. The project startup entry, controller, driver file and receipts are removed. |
| Remove the app through Homebrew Channel last | No further changes are required from the audio backend. |

## Disabled installation test on the C5

The reference TV ran version 0.1.3 on firmware 33.31.69. This test used the same on-screen controls available to a user. Separate checks compared the app’s answers with LG’s settings, actual files and kernel state.

| Step | Result |
| --- | --- |
| Cancel at **Install audio software?** | The startup directory stayed empty and no installation directory appeared. |
| Choose **Install**, then **Done** | The app showed **DTS is off**. The installation receipt saved `TrueHD`. There was no activation record and the kernel driver stayed unloaded. |
| Open **Manage → Installation receipt** | File checks showed **Verified**. The two executable copies and module matched the package and receipt, including their expected owners and file permissions. |
| Close and reopen the app | It still showed **DTS is off**. The displayed power-on default is the choice for a future activation. The installed controller had no active startup mode. |
| Cancel removal | The original receipt and all managed files remained intact. |
| Confirm **Restore TV and uninstall** | The app displayed **Audio software removed**, then **Ready to install**. The startup entry, managed directory, receipt and staging files were gone. |

All 24 files belonging to the separate control app remained intact. Its Homebrew access stayed granted. After the app closed, the local service exited on its own and no project processes remained. The original input, audio settings and eARC connection were verified. The two LG configuration files, EDID cache and Homebrew startup script kept their original checksums and modification times.

The [restoration check](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/5eb474b3699573cfa3ff8c706722d7537b390a86/C5-core-offline/supervisor/MANAGEMENT.md#disabled-installation-on-the-c5) found that the saved and effective settings already matched. No change to `edidType` was necessary.

## Automatic HDMI refresh and safe release

Opening the app, enabling DTS, and seeing a working audio path are separate milestones. A source decides which formats it can send by reading its HDMI input's EDID. The TV can have the correct value saved while that source still sees an old offer.

```mermaid
flowchart TD
  A["Enable in the foreground app"] --> B["Save and verify TrueHD+dts"]
  B --> C{"Stale offer on an eligible input?"}
  C -->|Yes| D["Update that input once and verify the full EDID"]
  C -->|No| E["Wait for a qualified eARC route"]
  D --> E
  E --> F{"Loading policy"}
  F -->|At power on| G["Check the route and audit the driver"]
  F -->|First DTS stream| H["Observe the current DTS request"]
  H --> G
  G --> I["Verify playback and keep the driver loaded"]
  I --> J["Stop playback and disable in the app"]
  J --> K{"Decoder, output and counters idle?"}
  K -->|No| L["Keep waiting"]
  L --> K
  K -->|Yes| M["Unload, restore TrueHD and verify the HDMI offers"]
  M --> N["Remove the audio software, then remove the app"]
```

The app checks both LG control records, the source-facing EDID and the receiver/soundbar before asking LG to refresh a connected bitstream input. It leaves the return port and inputs already advertising the requested formats alone. A player may briefly lose its HDMI connection during that change. There is no routine eARC switch or HDMI service restart.

### Why the last format still matters

- **Startup.** LG sometimes restarts PCM when the app closes without reporting a fresh HDMI mode. The decoder can start and stop on different workers in the same service. The supervisor checks the decoder, service, input and event order before considering that history valid. The current DTS request and hardware checks are still required.
- **Removal.** LG can keep the last sampling clock and even the DTS label after a player stops. The supervisor requires both decoders stopped, the bound slot muted, the other slot closed, and the output and counters stable. When an encoded label remains, video notifications must advance and audio notifications must stay fixed on the corresponding port. The check applies only to a release request in the management app.
- **Manual eARC changes.** Turning off eARC can switch Sound Out to TV Speaker. The checklist warns before the change, rejects stale settings and directs the user to Sound Out. It leaves the choice of speakers to the user.

On a running C5, **First DTS stream** passed DTS-HD MA followed by DTS core. **At power on** passed DTS core followed by DTS-HD MA. Each pair used one driver instance. The C5 reported the expected 48 kHz core and 192 kHz DTS-HD eARC output. Each stream held 46 consecutive valid readings over 14 seconds with no DSP reset or increase in underflows during that interval. The clips were silent. This measured the TV's output, without an independent listening check. Both runs restored `TrueHD` and all four original HDMI profiles through the app before uninstall. Neither run needed an eARC toggle, HDMI service restart or a separate PCM track for release.

Keep the app open until restoration finishes. After a background release the saved model can be correct while a source still has stale capabilities. If the TV cannot verify a quiet path, leave the installation and receipt intact. See the [release requirements](https://github.com/mihir-io/LG-C5-DTS-Passthrough/releases/tag/v0.1.7) and [test notes](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/v0.1.7/C5-core-offline/supervisor/MANAGEMENT.md).

## Playback and removal on the C5

**The app restored the original `TrueHD` value after real activation.** Both silent playback checks passed over eARC. The earlier 0.1.3 [trial on firmware 33.31.69](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/8155de58d153b08c836c523e9520246fe4ea9a61/C5-core-offline/supervisor/MANAGEMENT.md#activation-through-the-app-on-the-c5) needed assistance at startup and during cleanup. It used **At power on** while the TV was already running.

### What the three status checks mean

| What to check | What we observed |
| --- | --- |
| **DTS is enabled** | The saved and effective model changed to `TrueHD+dts`. HDMI 3 still advertised its original formats. The connected source read the same list, with neither DTS format. |
| HDMI capabilities | Switching eARC off and on refreshed HDMI 3. Both DTS formats appeared. The next check found a startup request with no running supervisor. We did not establish why it exited. |
| **Driver loaded** | After re-enabling in the app and providing silent stereo PCM, the driver passed its checks. The same driver handled both tracks. It remains unclear which steps would have been sufficient on their own. |

The source sent each track for about 23 seconds. On the TV, each format held a matching decoder and unmuted Pass-Through route for 43 consecutive observations spanning just over 13 seconds. The underflow counter stayed steady during each interval and the DSP reset counter stayed at zero.

| Source file | Matching LG event | eARC transport |
| --- | --- | --- |
| DTS core | 5 | 2-channel carrier at 48 kHz |
| DTS-HD Master Audio | 7 | 8-channel carrier at 192 kHz |

The carrier describes how the compressed stream travels. Its channel count does not determine the speaker layout. The second source contained a verified lossless extension. The C5 reported DTS-HD. These silent checks establish output routing through the TV. They do not independently verify lossless decoding by a receiver/soundbar.

### Why stopping playback did not immediately unload the driver

The HDMI player had closed, yet the TV still reported a 192 kHz clock. **Disable DTS** blocked new starts and showed **Waiting for audio to stop**. The supervisor would not unload against that ambiguous state. Returning to HDMI 3 and supplying silent 48 kHz stereo PCM gave it a stable route for release. It then unloaded the driver and restored `TrueHD`. Reopening the app showed **DTS is off** with the original receipt.

**Restore TV and uninstall** removed the managed files, startup entry, receipt and RAM logs. The app returned to **Ready to install**. The TV’s live HDMI profiles on ports 2 and 3 still differed from their original values. The source on HDMI 3 continued to see DTS and DTS-HD after the driver was gone.

### What happened during the final eARC refresh

Turning eARC off succeeded. As Sound Out moved to TV Speaker, the [controller’s two settings reads](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/8155de58d153b08c836c523e9520246fe4ea9a61/C5-core-offline/supervisor/src/device/launcher/app/sound.rs) disagreed. It declined to send the requested On change and showed **Change unconfirmed**. A separate test guard restored HDMI output and eARC. The app alone did not complete that refresh.

**Final state** matched the original four HDMI profiles, configuration files, EDID cache, startup script and sound preferences. HDMI 3 again advertised TrueHD with neither DTS format. Stock PCM worked over eARC. All 24 control package files were intact, and the local service exited. No project process or loaded driver remained.

## How the app reaches the controller

```mermaid
flowchart LR
  User[TV remote] --> UI[webOS control panel]
  UI -->|Named request| S[Local C service]
  S -->|Check caller and file hashes| Rust[Rust controller]
  Rust -->|Read| Status[Current settings and receiver link]
  Rust -->|Confirmed menu change| LG[LG sound preferences]
  Rust -->|Install| Receipt[Disabled software and receipt]
  Receipt -->|Explicit enable| Start[Guarded startup]
  Start -->|Eligible audio route| Module[Resident driver]
```

The [native service](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/b7bd922ae6c3daf4a5d3b39afa424e9b2ab81161/C5-core-offline/webos/service/bridge.c) handles the webOS message bus. Each method has a fixed meaning and accepts an empty object. The service checks the calling app and the controller it will run. It exits when idle. A running app service is independent of a loaded audio driver.

## If the app was already deleted

Reinstall the matching app through Homebrew Channel. It should discover the original installation and offer **Restore TV and uninstall** before checking whether a fresh install would be allowed. It must never take the currently enabled DTS value as a new baseline. After restoration succeeds, the user can remove the app package again.

The [installation receipt](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/ba422d572d082f46c1a4c4ddd0f91319fe3cfa19/C5-core-offline/supervisor/src/device/launcher/app/files.rs) lives at `/var/lib/webosbrew/c5-launcher/installation.json`, outside the webOS package. It identifies the original setting, expected enabled profile, startup executable, controller, driver, modes, hashes and known state files. The receipt survives disabling the driver. The [activation record](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/ba422d572d082f46c1a4c4ddd0f91319fe3cfa19/C5-core-offline/supervisor/src/device/launcher/state.rs) answers a separate question about whether one more load is permitted.

```mermaid
flowchart TD
    A[Open or reinstall app] --> B[Read installation status]
    B --> C{Valid existing receipt?}
    C -->|Clean first install| D[Check compatibility]
    C -->|Yes| E[Offer restore and uninstall]
    C -->|Inconsistent files| F[Show recovery details]
    E --> G[Block new loads and wait for quiet release]
    G --> H[Restore original edidType through LG]
    H --> I{Saved and effective values match?}
    I -->|No| J[Keep recovery information and retry]
    J --> G
    I -->|Yes| K[Remove verified startup entry and backend]
    K --> L[Remove app package last]
```

## Why the original field wins

Suppose installation read `TrueHD`. The user enabled DTS and the C5 saved `TrueHD+dts`. Later a different service changed that same field or another preference. The [one-key restore](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/ba422d572d082f46c1a4c4ddd0f91319fe3cfa19/C5-core-offline/supervisor/src/device/launcher/app/model.rs) still requests the original `TrueHD` and leaves unrelated preferences alone. It checks LG's live response and the saved data independently. If both already match, the TV avoids a redundant write. The first profile requires `TrueHD` at install time.

If playback is busy, the [management code](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/ba422d572d082f46c1a4c4ddd0f91319fe3cfa19/C5-core-offline/supervisor/src/device/launcher/app.rs) requests a quiet release and reports that removal is pending. If the driver is still present, the setting cannot be verified, or the receipt is damaged, cleanup stops. Changed or unknown files are never deletion targets. A future firmware change could make manual investigation necessary. A restored setting also cannot force an HDMI source to immediately forget an older EDID.

## TV sound checklist

Open **Diagnostics → TV sound checklist**. Each row shows the current LG value and explains its effect. Check marks show which settings match the selected connection. Select a row to review the alternatives, then choose a new value or cancel. Refresh reads the TV again without writing anything.

| Setting | Recommended value | Why it matters |
| --- | --- | --- |
| Sound Out | HDMI (ARC) Device or Optical | Select the connection to your receiver/soundbar. Either choice gets a check mark. TV Speaker shows **No passthrough output selected**. |
| Digital Sound Output | Pass Through | Requests the original encoded format. Selecting Auto can lead to conversion or a change in source capabilities. |
| eARC Support | On for eARC | Needed for DTS-HD MA and automatic startup in this build. Optical leaves this preference available but shows it as optional. |
| HDMI 1, 2, 3 and 4 input format | Bitstream on any input carrying DTS | Changing the input format on the audio return port can also change Sound Out. |

The [checklist](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/b7bd922ae6c3daf4a5d3b39afa424e9b2ab81161/C5-core-offline/webos/ui/sound.js) distinguishes a selected output from a confirmed link. It reports **Optical selected** or **HDMI (ARC) Device selected** without a warning. For HDMI, when the [controller](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/b7bd922ae6c3daf4a5d3b39afa424e9b2ab81161/C5-core-offline/supervisor/src/device/launcher/app/sound.rs) confirms ARC or eARC, the badge shows the connection type and port if known. Selecting Optical tells us where the TV is sending sound. It cannot verify the cable or the decoder in a receiver/soundbar.

**If sound moves to TV Speaker after an input format change**, restore the desired input format and reselect HDMI (ARC) Device in Sound Out. We observed this when switching HDMI 2, the return port on the test C5, from Bitstream to PCM. Restoring Bitstream by itself left TV Speaker selected. The app now identifies the return port from the TV and warns before that change.

A confirmed change requests one fixed preference. The controller checks that LG offers the value, checks that the screen is still in the foreground and verifies two matching readings after the change. An ambiguous outcome prompts a refresh. There is no automatic retry of a write. Preferences deliberately selected here survive app removal, like changes made through LG's Sound menu. The installer still restores the original `edidType` independently.

The tested audio paths support DTS core over eARC, ARC and Optical. The source must supply core on ARC and Optical. DTS-HD Master Audio requires eARC. Automatic startup is currently limited to eARC.

## Diagnostics and compatibility

The initial build checks a specific C5 model and firmware plus kernel identity, reference module hashes, configuration and storage checks. A support report can be requested even when the eligibility check fails. It contains selected version fields, interface availability, hashes and file metadata for eight stock reference modules and six audio or HDMI libraries where available. It excludes binaries, raw logs, addresses, serial numbers and EDID contents. Nothing is uploaded automatically. Hashes can identify known builds. Qualifying unfamiliar software may still require more evidence. The app can display a compact JSON version as a QR code. The code contains the data itself. The viewer chooses whether to share it.

Verbose logging is off by default. The [recorder](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/b7bd922ae6c3daf4a5d3b39afa424e9b2ab81161/C5-core-offline/supervisor/src/device/launcher/trace.rs) collects named events and elapsed milliseconds in RAM for up to 15 minutes or 16 KiB. If the next complete event will not fit, logging stops and the existing records remain intact. No continuous project log goes to flash. Setup, changes to the saved setting and activation records still use durable storage.

| Action | What the next support report includes |
| --- | --- |
| Start logging | A new session that replaces the previous one. |
| Stop logging or reach a limit | All retained events, with a stopped, expired or full status. |
| Clear under Event history, uninstall the audio software or reboot fully | No previous events. Clear also stops collection. |
| Generate a report without permission to read a retained recording | The available compatibility data and a notice that history was omitted. |

The report preview shows the event count. **View details** shows the exact event names and times. To exclude events, clear them before generating a fresh report. If there are multiple QR codes, scan them in order. Remove the numbered header line from each part and join the remaining text without separators. The [report format](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/b7bd922ae6c3daf4a5d3b39afa424e9b2ab81161/C5-core-offline/webos/ui/report.js) uses a name table. Each row in `verbose.events` gives elapsed milliseconds and a zero-based index into `verbose.names`.

## Evidence and limits

- The initial hardware check matched eight reference modules and six audio libraries. A package update returned the app's local service to an unprivileged account, so the interface now explains that another approval may be necessary.
- Version 0.1.2 passed real checklist changes on all four HDMI inputs, Digital Sound Output, eARC Support and Sound Out. The test covered Bitstream and PCM, Pass Through and Auto, digital PCM, Optical, TV Speaker and HDMI. We verified cancellation and compared each requested change against LG’s own settings. We restored all seven settings, the previous-output value, sync, sound mode, volume and original input. The eARC link returned on HDMI 2.
- Version 0.1.3 passed 258 packaged interface checks with a simulated service. They covered the updated output badges and guidance, return-port fallback, stale values, canceled actions and rejected changes. A QR decoder reconstructed all 410 events in a five-part test report.
- LG registered 0.1.3 and all 24 installed files matched the package. The on-TV controller included a real event in both the active and stopped reports. Clearing it removed the RAM file and the next report omitted the history. The app opened the report preview without administrator access. The driver stayed unloaded, startup stayed empty and `TrueHD` remained unchanged.
- The controller recognizes the management app for safe release by an existing owner when HDMI audio is silent and the decoders and counters are stable. The foreground exception cannot initiate driver loading.
- Both loading modes passed a simulated package deletion and reinstall in disposable directories. A held activation lock delayed removal. A failed setting restore kept the receipt and blocked reactivation. After another change to the field, a retry restored the original before removing the backend.
- The default supervisor passed 190 native tests and 188 under ARM emulation, plus seven example tests each. The audio decision engine matched the earlier build on 19 recordings with 2,249 responses and 34 fault cases.
- The [hardware startup trials](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Persistent-launcher) used temporary jobs. The packaged v0.1.7 tests exercised both loading policies on a running TV with a matching eARC route. Cold boot, app deletion and reinstallation, and overnight operation remain separate checks for this IPK.

[Source and validation notes](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/5eb474b3699573cfa3ff8c706722d7537b390a86/C5-core-offline/supervisor/MANAGEMENT.md) · [Packaging and compatibility](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Packaging-and-compatibility) · [Configuration and boot](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Configuration-and-boot)
