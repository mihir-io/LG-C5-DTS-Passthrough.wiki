# DTS core and DTS-HD Master Audio over eARC

**The complete path worked on this C5.** A receiver identified and played DTS core and DTS-HD Master Audio. The evidence for the two formats came from different programs and different tests. The distinction matters when diagnosing a recording or interpreting a silent test.

## The working route

An HDMI input supplied a bitstream. The C5 used Digital Sound Output set to Pass Through and external HDMI return. The physical link reported eARC. A downstream interface exposed the eARC audio to the receiver over a conventional HDMI connection. The receiver display therefore described the signal at the far end of that chain. We had no independent eARC packet capture.

The successful path involved a source-facing DTS profile, an effective `TrueHD+dts` model, the temporary audio driver and a live output. A correct [capability list](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/HDMI-and-EDID) by itself had previously left the DTS decoder stopped.

## From silent bursts to audible core

| Trial | What happened | What it established |
|---|---|---|
| Short silent input | 240 bursts of DTS core, 122,880 carrier frames, no source underrun. ADEC1 started on 48, DSP codec 5 in mode 1. | The TV accepted the first event 5. The non-PCM interval was under one second. |
| Longer test with TV output muted | The receiver alternated between PCM and no decoder. A muted AC-3 control also failed to produce the desired receiver indication. | TV mute could interfere with measuring receiver lock. A valid internal event was insufficient. |
| Unmuted stock AC-3 video control | A timed picture marked the encoded interval. The receiver held Dolby Digital. | The chosen player, reference path and receiver could establish lock. |
| Unmuted silent DTS video | The receiver held DTS during the 16-second countdown. The TV produced 25 consecutive DTS samples at 48 kHz and a matching event 5 on output 3. | A demonstrated end-to-end core lock. Audio quality still needed listening. |
| Audible DTS video | The listener heard eight distinct sounds aligned with their flashes. Repeated manual starts of a local file sounded as synchronized as the Dolby control. | Subjective synchronization on the tested cue channel. |

The 16 seconds of DTS data occupied seconds 4–20 of the silent video. The C5 kept its non-PCM output selected for 18.526 seconds. During the middle of that run the underflow counter remained at 819 across 22 readings. It increased around teardown. A retained format after the end of the file is one reason to measure an interval inside the program.

The muted and unmuted tests also used different playback and monitoring methods. They do not isolate the effect of mute alone. Receiver mute and TV transmitter mute have different effects on what can be observed.

### A lip-sync anomaly worth keeping

The initial single pass sounded synchronized. During a continuous file containing repeated cue sequences the listener first suspected a growing error, then described a roughly constant **250 ms lead**. The C5 held non-PCM for 279.776 seconds with one DTS start. The file did not restart its audio track at each repetition.

Offline decoding put all 400 first cue sounds within 0.4 ms of their corresponding flash timestamps. The mean offset per repetition was stable. This measures alignment in the file. It does not measure speaker arrival or display latency. Manual playback of the separate local clips did not reproduce the problem.

The player path, length, video encode and restart behavior differed. No fixed TV delay correction is justified by these tests. A stronger experiment would measure sound and displayed light against a common external clock while varying one factor at a time.

## How MA was established

A professionally encoded 5.1 soundtrack supplied the clearest evidence.

| Observation point | Result |
|---|---|
| Source audio program | Direct six-channel DTS-HD stream at 48 kHz |
| C5 HDMI receiver | `DTS_HD` with a 192 kHz carrier |
| Driver | Decoder 1 running codec 51, status 7 accepted on output 3 |
| LG output | A 192 kHz non-PCM format report about 98 ms after acceptance |
| Receiver and listener | Explicit **DTS-HD Master Audio** indication and clear playback |

The receiver's subtype indication is the decisive observation for MA. Neither the 192 kHz rate nor the generic TV label identifies the lossless extension. The program rate and transport rate describe different things. [How the numbers fit](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Codec-and-clock-reference)

### Why an experimental MA file was inconclusive

One generated lossless test clip repeatedly cut out. The TV sometimes labeled it `DTS_HD_HRA`. A second version used different core and lossless framing. There was no independent listening result for that second version.

Both generated clips reconstructed the reference PCM locally and passed offline burst-packing checks. The player and content both changed before the successful commercial sample. The early issue could not be assigned to the encoder, player or TV from that comparison. A decoder accepting a file locally is a different test from a receiver locking to the HDMI presentation.

## Switching formats and inputs

On a stable output, transitions among DTS, DTS-HD, Dolby and PCM worked in the tested material. Another controller revision covered 12 playback windows in 83 seconds, including pauses and seeks. During two early receiver-observed input tests, both TrueHD and MA returned with sound without a playback command. Later tests recorded [timed returns and failure cases](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Route-changes) separately.

In the [standalone trial](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial) a single resident driver handled both silent formats, with PCM between them, using LG's own eARC profiles. Those runs verified the TV's output and were not repeated listening tests.

## Starting late and resuming playback

When the player was already sending a rejected stream, [a TV-local retry](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Loading-options#can-the-tv-make-the-decision-on-its-own) restored both formats without restarting the HDMI integration service. The initial MA movie recoveries took nearly ten seconds from rejection to an eARC callback. In a separate [resident trial](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial#resident-playback-after-late-loading), a subsequent change to MA with the module already present took 1.602 seconds from the first observation of DTS-HD to a matching callback. Each timed 20-minute interval stayed locked. The two starting events and playback sources differed.

During [active standby](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake), the same driver remained available while LG opened the decoder again on wake. Both Quick Start+ settings produced a new matching event for each format. The video and input clock checks, carrier measurements and TV callbacks establish the TV side of the path. Acoustic onset was outside these silent wake tests.

**Still open** · Multi-hour movie playback, wake after deep suspend or a fresh boot, absolute lip sync, general compatibility with other sinks and encoders, and [DTS:X metadata preservation](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/HDMI-badges).

**Evidence** · [Recorded and live validation](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/VALIDATION.md) · [HDMI output verifier](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/output.rs) · [Resident C module](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/resident/README.md)
