# How LG builds the HDMI audio offer

Extended Display Identification Data (EDID) is the capability list a source reads from a display. For HDMI passthrough the C5 sits in the middle. It receives an output capability report, applies its own policy and presents a separate input EDID to each source.

On this C5 the eARC endpoint reported DTS and DTS-HD while all four initial source-facing profiles omitted them. This was the first restriction. The second appeared only after a player actually sent DTS.

![CTA audio block comparison. PCM, AC-3, E-AC-3 and MAT stay intact. DTS core and DTS-HD occupy six additional bytes in the native eARC profile.](https://raw.githubusercontent.com/wiki/mihir-io/LG-C5-DTS-Passthrough/figures/edid.png)

## The bytes behind the format menu

Each three-byte Short Audio Descriptor (SAD) describes one coding type. In the first byte the upper coding bits identify the format and the low three bits encode the maximum channel count minus one for the formats shown here. The second byte contains rate flags. The last byte depends on the format. A separate speaker allocation block describes a layout.

| Bytes in the measured records | Meaning in this experiment |
|---|---|
| `09 57 07` and `0f 7f 07` | Two-channel and eight-channel LPCM descriptors. Useful fingerprints for the built-in and dynamic families. |
| `15 07 50` | AC-3, coding type 2 |
| `57 07 01` or `57 06 00` | E-AC-3, coding type 10, with different rate or feature flags |
| `3d 1e c0` | DTS core in LG's measured full eARC offer, coding type 7 |
| `3d 04 c0` | The project's narrower six-channel, 48 kHz core offer |
| `5f 7e 07` | DTS-HD, coding type 11, in the measured full offer |
| `67 04 07`, `67 04 00` or `67 54 00` | Coding type 12, associated with MAT/MLP. The exact suffix varied by profile and selection. |
| `83 5f 00 00` | Separate speaker allocation block, including its header |

**Example.** The first byte of `3d 04 c0` gives coding type 7 and a maximum of six channels. The single rate flag `04` selects 48 kHz. This record constrains the player. It does not remove an extension from a stream already in flight.

The eARC receiver's raw records included `3e1fc0` and `5f5401`. Two LG capability labels for HD and MA referred to that same HD record. The generated input pair was `3d1ec0` and `5f7e07`. LG performed a translation. Copying the raw receiver descriptors verbatim would produce different bytes.

## Four places to check

| Stage | Observed interface | What a match establishes |
|---|---|---|
| 1. Proposed output capability | `com.webos.service.arccontroller/getARCState` and `getARCEDIDInfo` | Activation, downstream descriptors, return socket, templates and speaker data |
| 2. HDMI service records | `com.webos.service.extinputs.hdmi/getProperties` with `edidInfo` | `deviceInfo` contains proposals for device/output combinations. `data` contains the per-port controls, including `ctrlType`, `sads` and `sadb`. |
| 3. Actual input image | `/proc/lg/hdmi20/portN/edid` | The bytes in the TV's driver for the correct physical socket |
| 4. Source's current view | Fresh full EDID and the audio capability list the source derived from it | Whether renegotiation actually reached the source and the desired format was exposed |

A source can still choose PCM, even when step 4 succeeds. The [stock admission control](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Driver-and-DSP) separated source selection from TV rejection.

### Socket mapping on the tested C5

| Printed socket | Driver index N | HDMI physical address | Hardware coverage |
|---|---:|---|---|
| HDMI 1 | 3 | 1.0.0.0 | Live PCM, Dolby and DTS-family input |
| HDMI 2 | 2 | 2.0.0.0 | Physical return channel and input-switch destination |
| HDMI 3 | 1 | 3.0.0.0 | Controlled streams and most transition tests |
| HDMI 4 | 0 | 4.0.0.0 | EDID readback and offline tests. No live source playback. |

The observed mapping is `4 − socket`. It follows the address in each EDID. The return socket is also read from the ARC service. HDMI 2 serving as a return port does not imply it has the same test coverage as a source input.

## Two generation paths

**Built-in profiles.** On this firmware LG can select a fixed audio table using the model settings. Entries 9 and 19 matched the observed stock and DTS-enabled examples. This path appeared on an unused input and with Optical selected.

**Dynamic profiles.** The ARC controller derives a list per input. The HDMI service compares it to existing records and considers foreground input, return port, output and input audio preference. The external input manager provides the dynamic audio and speaker blocks. In the replayed HDMI library, audio type 32 copies up to 19 bytes of audio data and four bytes of speaker data.

A type 2 control record, HDMI library audio type 32 and CTA coding type 7 belong to different enumerations. The same port can change generation path. An early snapshot marked all four ports dynamic in the proposal, yet one unused port had no live control row and still used a built-in profile. Even 256 versus 512 bytes of total EDID did not distinguish the paths.

### Exact examples from different conditions

Each group after the first byte is one SAD. The values are illustrative records for this firmware and topology.

| Condition | Audio block including header |
|---|---|
| Built-in stock | `2c 095707 150750 570701 670407` |
| Built-in DTS model | `32 095707 150750 570701 3d1ec0 5f7e07 670407` |
| Selected eARC input, stock | `2c 0f7f07 150750 570600 675400` |
| Selected eARC input, DTS model | `32 0f7f07 150750 570600 3d1ec0 5f7e07 675400` |
| Earlier inactive dynamic example | `2c 0f7f07 150750 570600 670400` |
| Direct ARC stock | `26 095707 150750` |
| Direct ARC restricted | `29 095707 150750 3d04c0` |
| Optical restricted | `2f 095707 150750 570701 3d04c0 670407` |

The CTA audio block header encodes the payload length in its low five bits. `2c` means 12 payload bytes. `32` means 18. With the header, the full eARC block uses all 19 bytes available in the measured dynamic copy. Eight-channel PCM, both DTS descriptors and the original MAT descriptor fit together.

## Why the descriptors sometimes seemed to disappear

1. **The model changed before the live profile did.** The ARC proposal could include DTS while the existing dynamic HDMI record remained unchanged. A built-in input could update immediately. This first looked like a difference between socket pairs.
2. **Receipt and publication have their own conditions.** In offline replay both same-length MAT differences and added DTS entries were detected. Across 32 update decisions, 24 reached the request branch and eight unchanged cases skipped it. The missing update after an ARC-only restart was consistent with a stale subscription or cached state. No capture proved exactly where the notification went.
3. **Selection matters.** In the final native trial the service already proposed the desired profile for HDMI 3. The driver still had the stock bytes. Selecting HDMI 3 caused LG to publish the expected bytes. The source independently read them. [Trace of that trial](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial)

### Why a single replacement table is insufficient

One stock table occupied 13 bytes with 16 bytes available before the next entry. A core-only record fit. A 19-byte HD record would overlap the next entry. In isolated tests, switching the 16-byte entry changed four of 16 cases. Dynamic generation ignored it. Editing the working copy also lost the change at the next generation.

Supplying the desired audio block **before** generation reproduced 32 route-conditioned cases in the emulator. The test supplied the route decision itself. A live, reliable point to make that decision before the first source read remains unproven.

## A narrower first offer in offline replay

The measured eARC return advertised an HD descriptor of `5f5401` in one recording. LG proposed `5f7e07` for the player, adding rates and flags. On four direct ARC recordings a source initially saw HD even though only a core offer was intended. Correcting the visible EDID later may come too late for the player's first track choice.

The [receiver classifier](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/GENERATION.md) considers one complete descriptor at a time. It refuses to combine separate entries into a capability the receiver never actually reported. It also checks the output, active model and driver, input format choice, and the roles of the input and return sockets. The conservative core candidate is `3d04c0`. A qualifying HD entry can add `5f4401` or `5f5401`. ARC and Optical require independent confirmation for core. This policy limits the proposed offer to tested combinations.

Across 56 recorded and simulated cases, 18 deferred, 12 kept stock and 26 produced a DTS candidate. All 26 restored the original digest in replay. A second [writer comparison](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/FIRST_EDID.md) tested both choosing the block before assembly and adjusting the current LG image before publication. It produced 272 changes to incoming proposals but only 208 driver requests. The writer compares against the previously published image. Distinct proposals can converge to identical bytes, so all 320 immediate repeats skipped a second write.

Neither replay published a new EDID on the TV. The later standby checks began after the source had already acquired a verified profile. They cannot prove that the initial cold-start offer is correct.

## Rules used by the project

The [Rust editor](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/edid.rs) checks the whole 256- or 512-byte image, each 128-byte checksum, the expected physical address, CTA block boundaries, audio uniqueness, speaker data, timing area and available space. It rejects ambiguous or oversized layouts. If an edit is needed it moves the following data, updates the CTA offset and checksum, then verifies an exact reverse transformation.

A matching pair of full DTS descriptors is left in place, even if LG reordered them. A matching source-facing EDID takes precedence over stale cached data. A receiver change invalidates earlier assumptions. The [native observer](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/standalone.rs) can defer an inactive input with a known matching proposal until selection. This does not grant credit for an unverified active profile.

**Related** · [Format identifiers](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Codec-and-clock-reference) · [Route-dependent filtering](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/ARC-and-Optical) · [EDID tests](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/edid/tests.rs)
