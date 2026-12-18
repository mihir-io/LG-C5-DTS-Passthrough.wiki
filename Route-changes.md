# What happens when the route changes?

A user can switch inputs, change a setting, unplug a cable or choose another audio output. All can interrupt sound, but they invalidate different pieces of evidence. **Keep the driver loaded** and **keep the source delivering a valid stream** are separate test objectives.

This page combines several iterations. The cable, display, Bluetooth and timing campaigns predate the latest standalone controller. Each table records a particular setup. The times are observations, not performance guarantees.

## 1. The original loss of all HDMI sound

In three failed returns the picture was live. The TV reported a running TrueHD decoder and unmuted eARC. Nevertheless `AudioData`, rate, N and CTS were zero across all 12 post-return clock samples in each failure. Even PCM could remain silent until a TV restart.

The comparisons narrowed the cause.

| Control | Finding |
|---|---|
| Driver loaded, original HDMI formats | Two successful returns. Loading the module alone did not reproduce the failure. |
| Driver loaded and DTS advertised | Both working and failed returns occurred. Ten DTS action counters stayed unchanged across 240 checks in one failed run. |
| Driver absent throughout a fresh boot | Two switches succeeded in one profile session. A stock switch succeeded after rollback. A later profile reapplication and switch reproduced persistent loss. |
| Source observations | The player resumed and video advanced. During a later silent PCM interval the source hardware counter advanced 768,000 frames in 16.001 seconds. A similar count followed recovery. There was no wire capture of the failed input. |

This rules out a requirement for an active DTS module in that failure. The association with repeated profile and service changes motivated a less disruptive design. The precise failure point inside the HDMI link remains unknown. A local source counter can advance while sending silence.

### What improved

The earlier method refreshed service state to propagate a model change. A more targeted experiment published the desired audio block on one input, preserved unrelated capabilities and left the HDMI services running. Five TrueHD return tests agreed on the EDID at both ends. Some brief PCM intervals still occurred, including in stock controls.

A later comparison kept the same resident driver and changed only the input to visit. Each detour lasted 30 seconds. The times below run from the request for HDMI 1 to the first matching C5 output event.

| Continuing program | Via HDMI 3 | Via HDMI 2 | Later observations |
|---|---:|---:|---|
| DTS core | 0.249 s | 0.214 s | DTS held on both returns. |
| DTS-HD MA 5.1 | 0.457 s | 0.374 s | HD held on both returns. |
| TrueHD 6.1 | 0.585 s | 0.904 s | Brief PCM intervals of 0.648 and 0.676 s, then automatic TrueHD recovery. |

HDMI 2 was the return socket. Visiting it was not sufficient to break recovery. A subsequent [native eARC trial](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial) used LG's profiles directly on the measured receiver without the per-input publication.

## 2. Sound settings

Each of these excursions lasted roughly five seconds. Times start at the successful webOS reply to restore the setting and end at the C5's encoded callback. They include the source's deliberate wait and reopening. The steady observation windows at the end of all twelve trials had stable underflow counts.

| Round trip | Core | MA | Recovery action in that campaign |
|---|---:|---:|---|
| HDMI Input Audio Format, Bitstream → PCM → Bitstream | 4.835 s | 5.089 s | LG restored the offer. |
| Digital Sound Output, Pass Through → PCM → Pass Through | 8.656 s | 9.004 s | One targeted repair per trial. |
| Sound Out, HDMI return → TV Speaker → HDMI return | 21.947 s | 22.606 s | Wait for eARC and repair the selected profile once. Core passed on retry. |
| eARC Support, On → Off → On | 15.309 s | 15.565 s | LG regenerated the lists. MA passed on retry. |
| SIMPLINK, On → Off → On | Continuous | Continuous | No observed route or offer change in this setup. |
| Match Screen and Sound, Bypass off → on → off | Continuous | Continuous | No new stream or PCM fallback observed. No acoustic delay measurement. |

The source waited 1.2 seconds on the two PCM paths and 10.5 seconds on the speaker and eARC paths after the relevant capability checks. Do not interpret the total times as decoder delay.

Separate **Auto** comparisons recovered core in 8.05 s and MA in 8.48 s on HDMI 3. An **Optical** diversion in the same campaign returned to eARC core in 12.52 s and MA in 13.15 s. These verified return to eARC. [Playing core on Optical itself](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/ARC-and-Optical) required a different test.

### Why Play could restore the picture without the sound

In four HDMI 1 comparisons, two Auto and two Optical, Play alone restored video without a confirmed new encoded stream. A fresh opening produced DTS-HD. All eight confirmed HD starts across those comparisons produced encoded output on the restored C5 route. The data does not assign the failure to a particular player component. A useful TV-side bug report requires proof of a newly clocked input that the C5 failed to forward.

## 3. Why a faster source exposed a race

When eARC Support was restored, the output acceptance could precede an independent reading of physical eARC On. An early controller rejected that sequence. A later version held one candidate briefly, requiring the expected link, announced capabilities, source and clock, an inactive Optical transmitter and a fresh physical confirmation. A second candidate or conflicting evidence ended the trial.

![Four eARC return trials plotted on a common clock. In several cases the encoded output callback happened before physical eARC On was observed.](https://raw.githubusercontent.com/wiki/mihir-io/LG-C5-DTS-Passthrough/figures/switching.png)

| Re-enable trial | First clocked input | Encoded callback | eARC On sampled |
|---|---:|---:|---:|
| MA, faster source | 4.36 s | 5.97 s | 6.30 s |
| MA, later source | 5.75 s | 6.39 s | 6.28 s |
| Core, faster source | 4.31 s | 5.81 s | 6.39 s |
| Core, later source | 5.73 s | 6.39 s | 6.41 s |

All three columns are relative to the webOS re-enable acknowledgement. The source had its own clock. This tested one off/on transition per run with different restart timing. Repeated toggles before an earlier transition settled were not exercised.

A separate issue was stale settings data. In two failed returns an empty settings reply followed by a retry left the last observation 5.29 or 5.26 seconds old. Rescheduling the read earlier and checking freshness again at completion allowed the retest to pass without treating old settings as current.

## 4. Video options can change the audio offer

| HDMI 3 mode | What changed | Audio result |
|---|---|---|
| PC mode off → on → off | Picture mode changed between `hdmi_tv` and `hdmi_pc`. RGB 4:4:4 changed as expected. | Both formats remained continuous. |
| Game Optimizer on → off → on | Two distinct 512-byte EDIDs, both preserving the DTS pair. | Both formats reacquired after each link interruption. |
| Deep Color 4K → off → 4K | The EDID shrank from 512 to 256 bytes and expanded again. | Both formats reacquired. Both DTS descriptors survived. |

The six trials used the same temporary driver, with 14 encoded starts and no corrective EDID command. The controlled source waited 4.8 seconds on interrupted transitions. The active Deep Color setting was the per-input `other.uhdDeepColor` scoped to the input. A hidden legacy field reported Off even when the active HDMI 3 value was 4K.

## 5. Physical cable events

**Inactive input.** While HD played on HDMI 3, HDMI 1 was disconnected. HD continued. Core opened while HDMI 1 was absent and stayed active when it returned. The driver identity, acceptance count and underflow count did not change at the cable edges.

**Active input.** Unplugging HDMI 3 removed the clocks and could open webOS Home. An early controller stopped on an unexpected screen. A revised version recognized the loss and tolerated a transient empty app identifier. Choosing another app or source cancelled automatic selection.

**Return cable.** Removing the eARC connection caused a switch to TV Speaker and a reduced capability profile. The controller waited for physical presence and rechecked the selected output. It could explicitly restore the prior return route when LG stayed on its speakers.

In the final automated cable comparison the driver remained loaded across both cycles. Times below start at the operator's release after reconnection. The absence interval comes from sampled 5 V presence. Human cable-handling time is excluded from the return timings.

| Removed connection | Absent | C5 action | First MA callback | Full route verified |
|---|---:|---|---:|---:|
| Active HDMI 3 input | 14.66 s | Reselect HDMI 3 at 0.62 s | 1.68 s | 3.20 s |
| HDMI 2 return link | 26.70 s | Reselect external ARC at 0.62 s | 12.78 s | 8.88 s |

Core passed after MA in each case. The controlled source watched the connector and reopened its audio endpoint. Neither return needed another EDID write, service restart or reboot. The MA callback preceded full validation in the first case, as the source could start its checks earlier.

## 6. Bluetooth and long diversions

The active Bluetooth route was checked with real audio. The listener heard the rising PCM chirps clearly. During encoded input the C5 reported HDMI mute and the listener heard silence without garbled audio.

| Input | Submitted duration | Live samples with Bluetooth streaming | Listener |
|---|---:|---:|---|
| PCM | 7.39 s | 33 | Clear chirps |
| DTS core | 4.03 s | 12 | Silent |
| DTS-HD MA | 3.94 s | 9 | Silent |

These results concern this tested route. They do not establish the presence or absence of an internal DTS decoder. Separate three-minute diversions to TV Speaker, Optical and Bluetooth recovered encoded eARC output in 12.647, 12.740 and 13.150 seconds respectively after return. Three minutes on another output is not a three-minute test of continuous DTS.

**Related** · [Recovery design](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Supervisor-and-recovery) · [Fault isolation](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Troubleshooting) · [Rust transition logic](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/resident.rs) · [Validation](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/VALIDATION.md)
