# Can one app support several firmware versions?

**The current driver already finds the audio functions at load time.** The open question is whether those functions still do what the driver expects on another build. A single control app could serve multiple verified combinations of firmware and hardware. Only one combination has been through the experiments described here.

The [webOS package](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/v0.1.7/C5-core-offline/webos/README.md) contains the control panel, native service, Rust supervisor and C audio module. The C5 passed DTS core and DTS-HD MA over eARC in both playback orders. The app refreshed stale input profiles, released its driver and restored `TrueHD` and all four original HDMI profiles before removal. Automatic startup requires the measured eARC capabilities. See the [compatibility requirements](https://github.com/mihir-io/LG-C5-DTS-Passthrough/releases/tag/v0.1.7) and [hardware results](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Installation-and-removal#automatic-hdmi-refresh-and-safe-release). A second firmware build has yet to qualify.

## What happens when an address moves?

Suppose an update changes the address of a function that sets an audio output format. Its name, arguments and behavior stay the same. The current design can accommodate that relocation. Now suppose an update keeps the name but switches the meaning of the channel field, changes which lock is held, or changes the notification that releases mute. The function could be located correctly and the resulting output could still be silent.

| Question | How the experiment answers it | What remains uncertain on a new build |
|---|---|---|
| Which code is running? | [Rust platform checks](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/io.rs) verify the kernel release, build identity and a measured audio timeout parameter. | A friendly firmware version or a shared retail model can hide different platform builds. |
| Are the expected components present? | [Loader validation](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/driver.rs) checks eight stock files and the exact experimental module by digest. | The eight files identify the tested environment. They do not prove equivalence of the audio implementation. |
| Where are the audio functions this time? | The loader resolves a defined list of kernel symbols locally for this load. It rejects missing or ambiguous required entries. | Symbols can vanish, be renamed, move to another component or refer to a changed interface. |
| Where does the driver keep its state? | The [C analysis](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/upstream/kmod/target/aud-hal/earc_decode.h) and [HDMI checks](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/upstream/kmod/target/aud-hal/earc_hdmi.h) derive and validate the internal layout once during module initialization. | A new compiler can change the code enough to prevent a match. A successful match covers only the properties checked. |
| Does the selected route still behave correctly? | A diagnostic load checks expected behavior and releases itself. Actual streams, controls and rollback are assessed separately. | An audit cannot prove the behavior of every callback, cable transition, error path or DSP firmware. |

The C5-specific [resident route changes](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/resident/README.md) add output ownership and selection rules without introducing new firmware offsets. The underlying integration still depends on LG's private audio implementation. The upstream source describes more than one kernel generation. **The C5 evidence covers the 5.4.268-329.ptl4tv.5 build only.** The [Linux driver interface documentation](https://www.kernel.org/doc/html/latest/process/stable-api-nonsense.html) explains why a kernel module's binary compatibility can vary even when the operating system looks similar to an application.

### Could the kernel integration go away?

LG's own profile generator already solves part of the problem. With a compatible receiver and the model setting enabled, LG advertised both DTS formats in the [standalone trial](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial). A source could then select the right track.

The [stock decoder experiment](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Driver-and-DSP) supplies the counterexample to an EDID-only solution. A real 48 kHz DTS input reached the C5. The stock audio driver rejected codec 48 before the HDMI processor began forwarding data. A better EDID, an application setting or a badge alone cannot fix that observation.

A build with native admission, compressed routing and correct output status would be a different case. The first test on such a build should be stock playback. If it already passes, omit the driver. A supported LG interface covering the same operations would also be preferable. No such substitute was demonstrated in this work.

## Package layout and scope

LG's [webOS app guide](https://webostv.developer.lge.com/develop/getting-started/build-your-first-web-app) describes the IPK application format. [Homebrew Channel](https://www.webosbrew.org/) is a possible distribution surface for owners of already compatible, appropriately configured TVs. Packaging the interface does not grant the privileges needed by the audio component. The current experiment depends on privileged system access. It has no demonstrated path through an ordinary TV app alone.

| Component | Job | When disabled or unsupported |
|---|---|---|
| webOS control panel | Show firmware, support eligibility, sound checklist and restore status. | Offer a local support report and access to existing recovery information. |
| Native service | Check the calling app and map fixed methods to controller actions. | Explain the permission request without starting the audio driver. |
| Rust service and independent guard | Validate the environment, own the current session, track the route and restore only owned changes. | No experimental audio load on an unknown build. Keep recovery separate from enabling. |
| Versioned compatibility profiles | Associate verified build identities with a tested module, service interfaces and approved features. | Explain the first mismatch. Never pick the numerically closest version. |
| C audio module for a tested kernel family | Handle the private driver interactions and output events. Reuse the same image where qualification permits. | Remain absent if any required check fails. |
| Separate HDMI information experiment | Map a verified incoming format to the installed LG panel. | This prototype is excluded from the current package. |

A compatibility profile would describe **software and verified features**, not a static copy of a household's EDIDs. A receiver replaced next week and a firmware update next week pose different problems. The supervisor can re-read receiver capability and the selected input. A new kernel requires a new compatibility decision.

## An update should be boring

1. **Start with inspection.** Compare the installed software with a trusted release manifest. Report an unknown build before changing the model, refreshing EDIDs or attempting an audio load.
2. **Distinguish preference from state.** “The owner wants DTS” and “this boot has a functioning DTS path” are separate facts. An old preference cannot certify a new OS.
3. **Handle a leftover model value.** A previously enabled TV may still advertise DTS through a saved `TrueHD+dts` value even if the driver never loaded. Record the original value and ownership before the first change. With a verified receipt and a compatible build, restore the recorded value through the configuration interface even if that field has changed again. If the new OS cannot be checked, report the mismatch and leave an explicit recovery path. Never replace the entire settings file.
4. **Require evidence for reactivation.** On a verified build, check the current audio route and peer capabilities again. Begin with a bounded session. Preserve an independent way to stop, unload and check the original profiles.
5. **Uninstall only after cleanup.** Verify the old setting, driver absence, ordinary PCM and source-facing profiles. A panel that disappears while leaving an unsupported audio offer behind would be a failed uninstall.

There is a real gap before a service can run. The [boot trials](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Configuration-and-boot) showed that a saved value could survive a restart. They did not demonstrate that a later recovery process could fix an early boot failure. The first release candidate should keep automatic activation off.

## What would qualify the second build?

| Gate | Minimum useful evidence |
|---|---|
| Offline compatibility | Compare a consented build inventory with the reference. Replay captured format, route and recovery decisions. Reject an unknown layout and contradictory profiles. |
| Stock playback | Establish working PCM, AC-3 and a supported high-rate format where available. Record input capability, return state and ordinary audio after a switch. |
| Diagnostics | On a separately reviewed candidate, demonstrate that the diagnostic returns cleanly with unchanged PCM and no resident driver. A diagnostic load itself executes kernel code. |
| Bounded activation | Confirm fresh core and HD events on eARC, core-only behavior on applicable limited outputs, independent receiver lock and an audible control. Scope any release claim to routes actually tested. |
| Failure and cleanup | Exercise output changes, lost sources, a stopped controller, disable, stale EDID recovery and removal. Compare with the original settings on that TV. |
| Durable operation | [Forty minutes of playback](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial#resident-playback-after-late-loading) and [active standby](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake) passed in RAM. Still check extended playback, deep suspend, startup after the original processes disappear, repeated format changes and update refusal. Ensure diagnostics outlive the short experiment's log window. |

If the second firmware differs only in addresses and passes these checks with the same image, a new profile may suffice. If its interfaces differ, the project may need a separate adapter or a rebuilt module. A successful second build would establish reuse across those two builds. It would still leave future releases to qualify.

**Related reading** · [C module origin and license](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/upstream/README.md) · [Recovery boundaries](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Supervisor-and-recovery) · [What ran in RAM](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial) · [Experiment catalogue](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Test-catalogue)
