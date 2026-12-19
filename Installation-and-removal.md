# What happens when the app is removed?

**The C5 has run the [webOS control app](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/0bc1785d4a1cabcc7abb0e060981e888dc5ef1d8/C5-core-offline/webos/README.md).** On first launch it asked for access. After explicit approval the screen showed **Compatibility verified** and **Ready to install**. The latter refers to the audio software. Installing the IPK places the controller and module files inside the package, with no startup entry and no driver loaded.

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

The [native service](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/0bc1785d4a1cabcc7abb0e060981e888dc5ef1d8/C5-core-offline/webos/service/bridge.c) handles the webOS message bus. Each method has a fixed meaning and accepts an empty object. The service checks the calling app and the controller it will run. It exits when idle. A running app service is independent of a loaded audio driver.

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

Open **Diagnostics → TV sound checklist**. Each row shows the current LG value and explains its effect. A check mark indicates the recommended setting for automatic eARC playback. Select a row to review the alternatives, then choose a new value or cancel. Refresh reads the TV again without writing anything.

| Setting | Recommended value | Why it matters |
| --- | --- | --- |
| Sound Out | HDMI (ARC) Device | Selects the return connection to the receiver. Changing this can redirect sound to a different speaker. |
| Digital Sound Output | Pass Through | Requests the original encoded format. Selecting Auto can lead to conversion or a change in source capabilities. |
| eARC Support | On | Needed for DTS-HD MA and the startup policy in this build. |
| HDMI 1, 2, 3 and 4 input format | Bitstream on any input carrying DTS | Each setting governs one source. The return port's input setting applies only when used as an input. |

The receiver badge is independent of the stored switch. The [Rust checklist](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/0bc1785d4a1cabcc7abb0e060981e888dc5ef1d8/C5-core-offline/supervisor/src/device/launcher/app/sound.rs) checks the selected output and LG's link state, including eARC information from the controller. If the evidence is missing it leaves the link unconfirmed. An active link by itself does not prove that the receiver locked onto DTS.

A confirmed change requests one fixed preference. The controller checks that LG offers the value, checks that the screen is still in the foreground and verifies two matching readings after the change. An ambiguous outcome prompts a refresh. There is no automatic retry of a write. Preferences deliberately selected here survive app removal, like changes made through LG's Sound menu. The installer still restores the original `edidType` independently.

The tested audio paths support DTS core over eARC, ARC and Optical. The source must supply core on ARC and Optical. DTS-HD Master Audio requires eARC. Automatic startup is currently limited to eARC.

## Diagnostics and compatibility

The initial build checks a specific C5 model and firmware plus kernel identity, reference module hashes, configuration and storage checks. A support report can be requested even when the eligibility check fails. It contains selected version fields, interface availability, hashes and file metadata for eight stock reference modules and six audio or HDMI libraries where available. It excludes binaries, raw logs, addresses, serial numbers and EDID contents. Nothing is uploaded automatically. Hashes can identify known builds. Qualifying unfamiliar software may still require more evidence. The app can display a compact JSON version as a QR code. The code contains the data itself. The viewer chooses whether to share it.

Verbose recording is optional. The controller keeps at most 16 KiB of elapsed times and named events in RAM for up to 15 minutes of collection. The trace stays available until cleared, removed or lost on reboot. Normal playback produces no continuous project log on flash. Setup, changes to the saved setting and activation record transitions still use durable storage.

## Evidence and limits

- The initial hardware check matched eight reference modules and six audio libraries. A package update returned the app's local service to an unprivileged account, so the interface now explains that another approval may be necessary.
- Version 0.1.2 installed with all 24 files matching the package. The controller read Pass Through, HDMI return, eARC on and Bitstream on all four ports. LG independently confirmed those seven values and an active eARC link on HDMI 2. No sound menu writes were made in this hardware check.
- The packaged interface passed 170 checks using a simulated service. These included remote navigation, the support QR code, stale menu values, cancellation and a preference the simulated TV failed to apply. Actual changes from the checklist still require a controlled hardware check.
- The controller recognizes the management app for safe release by an existing owner when HDMI audio is silent and the decoders and counters are stable. The foreground exception cannot initiate driver loading.
- Both loading modes passed a simulated package deletion and reinstall in disposable directories. A held activation lock delayed removal. A failed setting restore kept the receipt and blocked reactivation. After another change to the field, a retry restored the original before removing the backend.
- The default supervisor passed 188 native tests and 186 under ARM emulation, plus seven example tests each. The audio decision engine matched the earlier build on 19 recordings with 2,249 responses and 34 fault cases.
- The [hardware startup trials](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Persistent-launcher) used temporary jobs. The new installer, actual app removal through Homebrew Channel, cold boot and overnight operation with the installed backend still require hardware checks. Only the measured eARC route qualifies for this initial automatic startup policy.

[Source and validation notes](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/0bc1785d4a1cabcc7abb0e060981e888dc5ef1d8/C5-core-offline/supervisor/MANAGEMENT.md) · [Packaging and compatibility](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Packaging-and-compatibility) · [Configuration and boot](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Configuration-and-boot)
