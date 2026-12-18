# DTS core over direct ARC and Optical

Both outputs played a source-supplied DTS core on the C5. The source was responsible for choosing or extracting that core. A successful core test does not establish what happens if an uncontrolled player sends a full DTS-HD stream during negotiation.

## What changes from eARC?

| Property | Regular ARC | Optical |
|---|---|---|
| Physical connection | HDMI return operating in legacy ARC mode | Optical digital audio transmitter |
| C5 output type and mask | 3 and `0x20`, shared with eARC | 2 and `0x02` |
| Capability information | The tested ARC endpoint reported DD and PCM despite accepting DTS in practice. | No receiver capability report was available over the cable. |
| Stock input audio block in this comparison | `26 095707 150750` | `2c 095707 150750 570701 670407` |
| Restricted input block | `29 095707 150750 3d04c0` | `2f 095707 150750 570701 3d04c0 670407` |
| Accepted DTS route | ADEC 48 and event 5 on HDMI return | An explicit core route on a matching started slot followed by event 5 on Optical |

**Core-only refers to the DTS family.** The project preserves the other formats LG offered on that output. Copying the direct ARC block to Optical would remove capabilities, including an existing MAT descriptor. The C5's handling of that descriptor is described in [the stock Dolby comparison](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Dolby-reference).

## Direct ARC

For these tests the C5 was connected directly to an ARC endpoint. The service and underlying return state had to agree on legacy ARC. Merely disabling eARC Support on a different physical setup would not reproduce this control.

### Establishing the carrier

Two silent trials held the encoded route for 13.31 and 13.47 seconds. The receiver indicated DTS in the short control. Some later display observations were inconclusive because the receiver temporarily showed the input name. During the audible run the C5 held DTS for 13.44 seconds and all eight cues sounded clear and synchronized.

The separate channel test sent front left, center, front right, surround right, surround left and low-frequency effects in sequence. Front channels used single pings, surrounds used pairs and the final cue used two quiet 58 Hz pulses. Offline decoding confirmed the intended separation. The TV recorded 65 stable samples over 13.10 seconds. The listener heard every cue but could not localize them reliably. **Physical speaker mapping remains unverified.**

### Input switch versus output change

A continuous silent source remained running through HDMI 3 → HDMI 1 PCM → HDMI 3. The fresh return callback arrived 381.62 ms after the selection request in one trial. Hardware playback positions continued to advance at approximately 48,001.5 frames per second. Another restricted-profile run measured 496 ms. These are individual runs with different preparation.

In the restricted-profile test, LG rebuilt the profile during Auto and TV Speaker diversions. The controller repaired only the changed input, verified the restricted lists and reopened the source. The corresponding first return callbacks arrived 7.77 and 8.11 seconds after the return requests. Those intervals include deliberate waits and the new playback session.

The native Rust comparison later repeated all three round trips. A 5 V presence pulse during profile publication led the controller to verify stability before crediting the readback. The 620 ms stable interval was a laboratory criterion. It is not an HDMI deadline for ordinary sources.

## Optical

Optical has a separate endpoint. The original HDMI-return-only policy saw a valid 48 kHz input with a muted decoder. Across 21 samples there were 41 output calls, zero qualifying matches and no accepted Optical DTS event. That localized the failure beyond advertisement.

### Establishing an Optical-specific route

The revised policy requires the single Optical mask, the same open and started core slot, and a matching event on output 2. It rejects DTS-HD for the Optical transmitter. ARC must be inactive and muted and eARC must be off in the isolated trial.

| Check | Result |
|---|---|
| PCM control | Confirmed ordinary sound, followed separately by four seconds of measured Optical PCM. |
| Stock AC-3 control | Six source channels, 48 kHz Optical callback, passthrough and mixing disabled. |
| Three silent core trials | Stable output for 6.125, 15.042 and 15.035 s. The receiver held DTS during the third. |
| Audible core | All eight cues were clear and aligned. The steady interval lasted 16.065 s with the underflow counter fixed at 41. |

The transmitter's status fields could show zero sample rate or channel count during verified playback. Its requested type could remain PCM during DTS. The Optical mix field was 1 during the core test and 0 in the AC-3 passthrough control. No one of those values settled the question. The investigator matched the input clock, started slot, output kind, fresh event and callback, then checked the receiver.

### A resident driver during output changes

One C module later handled all three endpoints. With the player stopped for each change, the C5 passed HD on eARC, core on Optical, a second core opening on Optical and HD after returning to eARC. Each steady interval lasted at least 3.37 seconds.

A more demanding 55.65-second trial changed sound output while core was still being sent. One driver instance produced 2,019 samples and six distinct status events.

| Order | Event |
|---:|---|
| 1 | Core locked on eARC. |
| 2 | The last frames reached Optical 263 ms after the menu request. The input connection signal briefly dropped. |
| 3 | A fresh core stream opened after the sources read back the Optical profiles. |
| 4 | A separate Optical reopening locked after the prior stream closed. |
| 5 | The end of the previous stream reached HDMI return 256 ms after the return request. |
| 6 | Fresh eARC core locked after the input profiles recovered. |

The player closed and reopened around each renegotiation. The test proves that the same loaded driver can handle a change of output and another stream. It did not demonstrate gapless audio.

### Opening a stream after a stale report

Selecting HDMI could start a decoder while the player was idle. The TV sometimes retained the DTS label with no sample clock. The revised startup check tracks idle starts separately from acquisition, requires fresh evidence and rejects new starts after acceptance. Two later trials held Optical core for 16.077 and 16.013 seconds. One began with two old routing matches but zero acceptances.

**Deployment limit.** The Optical fixture retained an available HDMI return path for recovery. Operation with no HDMI audio receiver connected at all is a separate configuration. The first provisional audio list during a route change can also be broader than the final restricted list. [Why core extraction would matter](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/DTS-HD-core-extraction)

**Evidence** · [ARC rules](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/arc.rs) · [Optical profile](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/optical_profile.rs) · [Resident output transitions](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/resident/outputs.rs) · [Validation notes](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/VALIDATION.md)
