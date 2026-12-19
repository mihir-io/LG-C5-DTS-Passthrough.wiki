# Trace a silent HDMI stream

A moving picture, a player saying “DTS-HD” and an unmuted output can coexist with **no incoming audio clock**. On the C5 we also observed the opposite problem. The clock and compressed data arrived, yet LG declined to start the decoder. Those failures look identical from the sofa. They separate at the HDMI receiver.

Start with three short observations of the same path. Keep one from a known working interval, one from the failure and one after recovery. Align them to the input or setting change. A single snapshot taken after a player has stopped can be actively misleading.

## First decide where the evidence stops

| Symptom | Compare next | What the comparison tells you |
|---|---|---|
| No DTS in the player's format menu | Receiver capability, LG's proposed audio block, live input EDID, then the source's copy | A missing descriptor can be localized to the first step where it disappears. [Read EDID](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/HDMI-and-EDID) |
| The player offers DTS but the TV sees PCM | The selected track, the actual output encoding, HDMI codec and clock | In the first trial the source delivered PCM even with DTS advertised. A file's codec alone is insufficient. |
| Picture resumes but the receiver shows silent stereo | Playback state and advancing position, then `AudioData`, `N` and `CTS` | A paused player and a running player with missing audio timing require different investigations. |
| DTS is clocked at the input but no decoder starts | Matching decoder slot, physical input, open, start, mute and data movement | This reproduced the stock refusal of core codec 48. [Follow the rejection](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Driver-and-DSP) |
| Decoder is running but output stays PCM | Menu mode, actual transmitter, matching output event and mute | A mixer fallback, old event, wrong transmitter or deliberate mute can all explain the gap. |
| The receiver shows no decoder during a silent sample | Did the TV itself mute the outgoing signal? Is the output actually connected? | Muting the C5 also defeated a known-good AC-3 lock. A silent encoded payload and a muted transmitter are different conditions. |
| Sound is correct but the information panel is blank | HDMI input service, selected input, panel data and freshness | A display defect can be independent of audio. [Trace the badge](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/HDMI-badges) |
| A return to Pass Through restores video only | Look for a new compressed input and a new matching output event after the change | Several restored routes waited for a new track opening. Once the input returned, the C5 passed it. [Compare transitions](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Route-changes) |

A failed or stale observation leaves a question **unknown**. For example, a missing settings reply does not mean the user selected PCM. Discard a sample that crosses a change of driver owner or active input.

## Find the correct signal

The names below are a reading guide to the project captures on firmware 33.31.69. They are private implementation details. Do not assume that reading arbitrary driver diagnostics is harmless. Some early status reads blocked inside the kernel. The later observer uses a small, known set of fields with freshness checks.

### 1. Establish the route

The [webOS client](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/io.rs) uses the following service methods. The table omits the common `com.webos.` prefix.

| Method | Question it answers |
|---|---|
| `applicationManager/getForegroundAppInfo` | Is an HDMI input in front, or is the TV on another screen? |
| `settingsservice/getSystemSettings` | Which output, digital sound mode, eARC preference and HDMI input audio choices did the user request? |
| `service.arccontroller/getARCState` | Which return connection is actually active and on which socket? |
| `service.arccontroller/getARCEDIDInfo` | What capabilities and proposals are currently available? Did the receiver report catch up with activation? |
| `service.extinputs.hdmi/getProperties` with `edidInfo` | Which proposed and currently controlled audio blocks are associated with each input? |
| `service.config/getConfigs` | What model profile does the configuration service report? |

Associate the selected socket with the driver port. On this build HDMI 1 maps to `HDMI_PORT3`, HDMI 2 to 2, HDMI 3 to 1 and HDMI 4 to 0. A decoder reporting port 3 while the picture says HDMI 1 can be exactly right. Follow the actual live EDID through to the source, especially after a device wakes or a previously idle input becomes active.

### 2. Check reception and decoder ownership

The [audio frame reader](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/audio.rs) groups these observations within one sampling interval.

| File under `/proc/lgtv-driver/audio/` | Fields | Interpretation |
|---|---|---|
| `hdmi` | `HDMIConnected`, `AudioData`, `Codec`, `SamplingRate`, `N`, `CTS` | In the measured cases, connected and audio-present flags were both 1 and the clock terms were positive. Check the codec and rate in the same interval. |
| `adec.pN` | `Connect`, `Open`, `Start`, `Mute`, `CurCodec`, `SrcChannel` | Inspect the available decoder slots. Match the input, then check open and running state and mute. Slot selection can change. |
| `sndout` | The relevant transmitter sections below | Read after comparing the desired output with actual activation. |

The Rust reader checks the driver identity at the start and end and rejects a frame taking 360 ms or longer. That is a freshness rule for this sampler. A device that takes several seconds to negotiate can still yield a valid *later* series of frames.

A nonzero clock alone cannot prove a particular payload. Look for a source that is advancing, an incoming format and rate that make sense together, and evidence that the HDMI processor consumes it. An unchanging codec name after the clock disappears is historical information.

### 3. Read the transmitter that owns the route

| `sndout` section | Useful fields | Trap observed in the lab |
|---|---|---|
| `[ARC]` | `ArcOnOff`, `Open`, `Connect`, `Mute`, `OutputCodec`, `Codec_type`, `Channel_num`, `Underflow` | The shared return path can be open with `ArcOnOff=0` during **eARC**. Read both sections. |
| `[EARC]` | `EArcOnOff`, `Codec_type`, `Channel_num` | An active enhanced link establishes the transport. The fields alone cannot identify the exact DTS-HD extension or prove receiver decoding. |
| `[OPTIC]` | `OpticMode`, `Open`, `Connect`, `Light`, `Mute`, `OutputCodec`, `Codec_type`, `Channel_num`, `Sample_rate`, `Mix_option`, `Underflow` | Light indicates an active emitter. It cannot identify the audible program. Two transport slots can carry a compressed multichannel program. |

For the experimental driver, identify a **fresh** acceptance tied to this session, opened decoder and output. The reference core path reported 5 at 48 kHz and the HD path reported 7 at 192 kHz. An old log line or the total number of accepts since the module loaded is insufficient. On stock software the experimental event log is absent. Use the stock observations and a receiver control instead.

Compare the underflow counter **within** the stable stream. In the [standalone trial](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial) 16 core observations held at 1,618 and 17 HD observations held at 1,958. Subtracting those numbers would mix in the intentional stop, input changes and new acquisition. The relevant change in each observed steady interval was zero.

## Three failures that looked alike

### A. Lost input timing

After an input round trip a TrueHD decoder looked started and the return path showed unmuted. In all 12 post-return clock samples the input data flag, rate and both timing values were zero. A related failure occurred with no experimental driver loaded during that boot. This is evidence of missing incoming timing at the C5 observation point. There was no wire capture that could assign responsibility to one end of the link.

### B. Clock present, admission denied

With the early DTS offer in place, the C5 measured 48 kHz DTS. The decoder reported unsupported codec 48, no usable codec was set for start and the compressed input counter remained zero. The matched AC-3 control advanced. Changing how the source read the EDID again would not address this particular rejection.

### C. Input and output both valid, badge absent

The receiver locked onto the expected program, the output callback matched and audible cues arrived. The HDMI details screen still had an empty space next to the resolution. The later [panel experiment](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/HDMI-badges) fixed that layer independently.

## When the problem follows standby

1. **Identify the power transition.** Check the LG power log, uptime, kernel suspend counters and service start times. A blank panel may still have an active operating system. A boot ID alone was ambiguous on this firmware.
2. **Check the source separately.** A sleeping HDMI source can leave video connected while the TV reports `AudioData=0`, `NO_AUDIO` and zero audio clock values. In the endurance cleanup and again during the standby rehearsal, waking the source and generating normal menu audio restored PCM without a TV reboot.
3. **Check what survived.** Compare the controller start time, driver owner and original profile. LG's `servicemanager` can be present even when there is no [project process](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Supervisor-and-recovery#which-process-is-running). A saved `TrueHD+dts` model alone says nothing about the driver.
4. **Require fresh evidence.** If the source clock kept running and LG reopened the decoder, look for a new start, a matching output event on the right slot, an unmuted path and advancing input counters. In the [short wake tests](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake), the MA callback could arrive before LG marked the screen fully active.
5. **Check cleanup independently.** A missing acknowledgment may mean that a guard exited, a deadline expired or an unexpected message appeared. Check whether the module is absent and the original configuration and offers are present before deciding whether further recovery is needed.

## Leave a useful report

Preserve order and timing. Use relative time, an anonymous session label and the smallest observations that distinguish the cases. Omit network identifiers, personal names, raw memory, full service dumps and media titles.

```text
C5 software / route / input socket / driver present or absent
Last working interval and one change that preceded the symptom
Time relative to change | working | failing | recovered
Foreground and actual return activation
Requested menu values and age of reply
DTS formats in source-facing EDID and source readback
Player advancing or paused, selected output format
HDMI audio present, codec, rate, N and CTS positive or zero
Decoder slot, connected port, open, started, muted
Output section, connected, mute, fresh event, underflow start and end
Receiver format / audible result / panel badge (record separately)
What recovered first and whether the source had to open a new track
Stock setting, profiles and ordinary PCM verified after cleanup
```

If a driver read stops completing, stop treating its last result as current. A blocked kernel operation defeated ordinary cleanup in one early experiment. Repeated service restarts also made other tests harder to interpret. [Recovery boundaries](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Supervisor-and-recovery) describes what the independent process could actually restore.

**Continue** · [Codec and clock reference](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Codec-and-clock-reference) · [Experiment catalogue](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Test-catalogue) · [Evidence and glossary](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Evidence-and-glossary)
