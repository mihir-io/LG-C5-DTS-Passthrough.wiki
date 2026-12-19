# What happens when the app is removed?

**The Rust installer and recovery code have passed offline tests.** There is no installable webOS package yet. The steps here describe the behavior that the app must expose. No permanent installation or package removal has been tested on a C5.

The app package, the audio backend and LG's saved setting have different lifetimes. [Homebrew Channel v0.8.0 asks webOS to remove a package by ID](https://github.com/webosbrew/webos-homebrew-channel/blob/v0.8.0/services/service.ts#L252-L272). We have no verified callback from that operation to undo external changes. Removing just the app could leave the controller running and the saved setting in place.

| Action | What should remain |
| --- | --- |
| Install the backend | A disabled controller, the matching driver file, a startup entry and an installation receipt. No activation. |
| Enable either [loading mode](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Persistent-launcher) | The saved `TrueHD+dts` setting and a separate activation record for the chosen policy. |
| Disable | The original HDMI setting and the disabled software, including the installation receipt. |
| Restore TV and uninstall | The verified original setting and the webOS app. The project startup entry, controller, driver file and receipts are removed. |
| Remove the app through Homebrew Channel last | No further changes are required from the audio backend. |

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

## Diagnostics and compatibility

The initial build checks a specific C5 model and firmware plus kernel identity, reference module hashes, configuration and storage checks. A support report can be requested even when the eligibility check fails. It contains selected version fields, interface availability, hashes and file metadata for eight stock reference modules and six audio or HDMI libraries where available. It excludes binaries, raw logs, addresses, serial numbers and EDID contents. Nothing is uploaded automatically. Hashes can identify known builds. Qualifying unfamiliar software may still require more evidence.

Verbose recording is optional. The controller keeps at most 16 KiB of elapsed times and named events in RAM for up to 15 minutes of collection. The trace stays available until cleared, removed or lost on reboot. Normal playback produces no continuous project log on flash. Setup, changes to the saved setting and activation record transitions still use durable storage.

## Evidence and limits

- Both loading modes passed a simulated package deletion and reinstall in disposable directories. A held activation lock delayed removal. A failed setting restore kept the receipt and blocked reactivation. After another change to the field, a retry restored the original before removing the backend.
- The default supervisor passed 184 native tests and 182 under ARM emulation, plus seven example tests each. The audio decision engine matched the earlier build on 19 recordings with 2,249 responses and 34 fault cases.
- The [hardware startup trials](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Persistent-launcher) used temporary jobs. The new installer, actual app removal through Homebrew Channel, cold boot and overnight operation with the installed backend still require hardware checks. Only the measured eARC route qualifies for this initial automatic startup policy.

[Source and validation notes](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/ba422d572d082f46c1a4c4ddd0f91319fe3cfa19/C5-core-offline/supervisor/MANAGEMENT.md) · [Packaging and compatibility](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Packaging-and-compatibility) · [Configuration and boot](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Configuration-and-boot)
