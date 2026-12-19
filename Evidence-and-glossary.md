# How to read and reproduce the evidence

The [audio guide](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Home) combines observations from one C5, comparisons of LG's own software behavior, recorded controller decisions and human checks at the far end. These have different strengths. The [experiment catalogue](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Test-catalogue) groups the trials by the question they address.

The original guide uses [revision 05a55b3](https://github.com/mihir-io/LG-C5-DTS-Passthrough/tree/05a55b3398db1ca3e44d15f30c7700f21478266d). The [standby revision 984e34e](https://github.com/mihir-io/LG-C5-DTS-Passthrough/tree/984e34eb4e03571957156f38803c22a1ac5d42fe) includes subsequent work on loading, EDID generation and longer sessions. Each implementation link stays pinned to the code that explains that result.

## Evidence added after the first standalone trial

| Question | Record | Scope |
|---|---|---|
| How much logic could move out of C? | [Six decision functions](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/resident/hybrid/README.md) and [module review](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/resident/hybrid/AUDIT.md) | Host and emulated ARM comparisons. The active TV still used the C module. |
| Can the first EDID be limited to the route and receiver? | [Receiver policy](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/GENERATION.md) and [two possible handoff points](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/FIRST_EDID.md) | Offline generation, writer and readback experiments. Live interception remains open. |
| Can an idle driver load on the running TV? | [Idle trial](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/IDLE-STARTUP.md) | Already initialized LG audio services. No claim about the earliest boot phase. |
| What prevents a repeated failed start? | [Recovery timing](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/BOOT_RECOVERY.md) and [one-use permission](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/BOOT_TRIAL.md) | Measured ordering and an offline design. No installed boot guard. |
| Can a rejected stream recover during playback? | [Decoder retry](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/DECODER-RETRY.md) and [loading alternatives](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Loading-options) | Controlled video and audible checks, then an autonomous TV decision and two separate movie playbacks. |
| Can the module stay loaded across a format change? | [40-minute trial](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/ENDURANCE.md) | One driver and two timed intervals separated by PCM. |
| What survives a power transition? | [Worker report](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/STANDBY.md) and [LG power events](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake) | Active standby with both Quick Start+ settings. The timing references differ. |

## How strong is a result?

| Evidence | Example from this project | What remains open |
|---|---|---|
| Configuration readback | The model reports `TrueHD+dts`. | Has every downstream service refreshed? |
| Input EDID | The driver's actual bytes include both DTS descriptors. | Has the source read this version? |
| Source readback | The source reports the new profile or matching raw bytes. | Is it permitted to use the format and has the application opened it? |
| HDMI input | Audio is clocked, the codec and rate match, the decoder is active. | Is the selected transmitter carrying this stream? |
| C5 output | A fresh matching format event, running transmitter, proper mute state and stable counter interval agree. | What does the receiver decode? Were all payload bits preserved? |
| Receiver | A separate display indicates DTS or DTS-HD Master Audio. | Are the channels correct, and is timing acceptable to a listener? |
| Listening | Eight distinct cues are clear and align with their matching flashes. | What is the absolute delay in milliseconds? Are all speaker positions correct? |
| Byte comparison | Original compressed payload and a recovered payload agree at a named point. | Does the match span the entire TV? The source-side DTS:X comparison stops before the HDMI input. |
| Offline execution | Captured decisions agree across CPU targets or a parser reproduces a reference result. | Real interrupt ordering, display negotiation, hardware latency and acoustic output. |

**Use the observation that answers the specific question.** A receiver indication is strong evidence of format lock. It has little to say about the controller's behavior if its process exits. A precise software trace can settle the latter while leaving the listening experience entirely open.

### Time and counters

- A reported interval always needs a starting event. A setting request, a physical cable edge, a person's confirmation and the first complete observer sample can occur seconds apart.
- A first positive sample bounds a transition. It does not locate it exactly. Slow service reads and a fast driver sampler can place two related events in different observations.
- A callback count belongs to a driver instance. Compare the change since the last valid baseline and the matching route. An accepted status from a previous track remains in the log.
- Underflow is cumulative in the relevant output section. Establish the baseline after lock and before teardown. A steady high number and a rising number have different meanings.
- A shortened digest identifies the exact bytes read in one capture. It should never become a universal expected profile. Distinct video modes can preserve the same audio descriptors while changing the rest of the EDID.

## Where to read the implementation

All links in this section point to the same source revision. The paths separate the TV's native controller, the C audio integration, the temporary panel experiment and standalone offline work.

| Question | Start here | Then follow |
|---|---|---|
| What runs on the C5? | [Project scope](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/README.md) and [Rust supervisor](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/README.md) | [Command dispatch](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/main.rs) and [device boundary](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/mod.rs) |
| Which fields make up an audio observation? | [Frame and status reader](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/audio.rs) | [Fixed webOS operations](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/io.rs) and [live sampling](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/live.rs) |
| Why can eARC status arrive out of order? | [eARC policy](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/earc.rs) | [Route classification](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/resident.rs) and [output transitions](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/resident/outputs.rs) |
| How are direct ARC and Optical restricted? | [ARC logic](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/arc.rs) and [Optical profile](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/optical_profile.rs) | [Optical observation](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/optical.rs) and [isolated output comparison](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/optical/dark.rs) |
| How does the TV check or change an offer? | [Audio block handling](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/edid.rs) and [test cases](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/edid/tests.rs) | [Profile recovery](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/profile.rs) and [repair decisions](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/repair.rs) |
| What is autonomous? | [Observer](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/standalone.rs) | [Per-input rehearsal](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/standalone/exercise.rs), [native trial](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/standalone/native.rs) and [standalone notes](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/STANDALONE.md) |
| Who verifies and restores the driver? | [Driver checks](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/driver.rs) | [Independent process](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/guard.rs) and [event parsing](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/output.rs) |
| Which C logic is specific to this project? | [Resident driver notes](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/resident/README.md) | [Route rules](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/resident/c5_output.h), [integration changes](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/resident/driver.patch) and [offline checks](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/resident/rules_test.c) |
| Which code was reused? | [Origin and attribution](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/upstream/README.md) | [Original audio module](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/upstream/kmod/target/aud-hal/earc_route.c) and [project copy of its license](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/upstream/kmod/LICENSE) |
| Where did the core extraction experiment end? | [Packet investigation](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/PACKETS.md) | [Offline Rust example](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/examples/hdmi_core.rs) |
| How was the original panel retained? | [Badge investigation](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/badges/README.md) | [QML fallback](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/badges/HdmiBadge.qml) and [view composition](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/badges/compose.mjs) |
| What could survive power loss? | [Configuration notes](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/CONFIGURATION.md) | [Boot observations](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/BOOT_RECOVERY.md) and [model recovery tests](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/tests/model_views/recovery.rs) |
| Which revisions had live tests? | [Validation history](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/VALIDATION.md) | [Standalone observations](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/STANDALONE.md) and [catalogue](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Test-catalogue) |

### What a reader can repeat offline

From a Linux checkout of the reference revision with the required Rust toolchain and dependencies, these checks exercise the published code without connecting to a TV. The last command singles out the packet example covered by the preceding all-targets run.

```sh
cd C5-core-offline/supervisor
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked --all-targets
cargo test --locked --example hdmi_core
```

The [resident C rules test](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/resident/README.md) has a separate host compiler command. It checks the output selection logic in isolation. The code can be reviewed without LG's firmware. A C test executable running on a workstation cannot establish compatibility with a particular TV kernel.

**Available publicly** · Source, the pinned upstream integration, test cases in the published tree, validation summaries and the diagrams here.

**Local evidence** · Early stage reports, raw device observations, firmware-derived inputs, private recordings, media and the earlier Python tools. The chapter figures are original explanatory drawings or plots of the reported observations. They are not captures of the LG interface. The complete 19-case replay and 34 injected failures used a separate local harness. The public unit test command alone does not reproduce them.

## Glossary

### Connections and capability

| Term | Meaning in this guide |
|---|---|
| HDMI RX / TX | A receiver accepts an HDMI signal. A transmitter sends one. The C5 receives on the selected input and can return audio on a different socket. |
| ARC / eARC | Audio Return Channel and enhanced Audio Return Channel. Both used the same HDMI return output identifier in this driver. The active protocol and capabilities were read separately. |
| S/PDIF / TOSLINK | S/PDIF is the digital audio interface used on the C5's Optical path. TOSLINK refers to the optical connection. |
| CEC / SIMPLINK | HDMI device control and LG's name for its control feature. A control event and the audio bitstream are distinct evidence. |
| DDC / EDID | Display Data Channel is the link used to read Extended Display Identification Data. The source receives the capability description for its input. |
| CTA audio block / SAD | An audio block in a CTA extension contains three-byte Short Audio Descriptors. Each descriptor describes one coding type. |
| SADB | Speaker Allocation Data Block. Its layout information is separate from the format list. |
| ELD | EDID-Like Data. An audio driver's view of the connected display's sound capabilities. Useful alongside the actual EDID. |
| HPD / 5 V | Hot Plug Detect and source presence voltage. A capability reread can be triggered while the physical cable stays plugged in. |
| N / CTS | HDMI audio clock regeneration values. Both were positive in the reference clocked input checks. Their presence does not identify the program. |

### Audio and transport

| Term | Meaning in this guide |
|---|---|
| PCM / LPCM | Pulse-code modulation and linear PCM. The reference stereo control carried uncompressed samples. |
| AC-3 / E-AC-3 | Dolby Digital and Dolby Digital Plus. AC-3 served as the compressed control for several tests. |
| MAT / MLP | Dolby MAT is a transport represented in the measured HDMI offers. MLP is the lossless coding family associated with TrueHD and a label seen in the source's capability report. A descriptor alone does not identify a playing track. |
| DTS core | The independently playable compressed component used for regular ARC and Optical. The experiments sent core explicitly on those routes. |
| DTS-HD MA / HRA | Master Audio and High Resolution Audio. The C5's generic HD indication did not reliably distinguish them. |
| XLL / DTS:X | XLL identifies the lossless extension studied in the packet work. DTS:X concerns object-based audio. Detecting one is insufficient to establish the other. |
| ES / HBR | Elementary stream and high bit rate. LG's HDMI processor used different operating modes for core and HD. |
| IEC 61937 burst | A framed unit transporting compressed audio with synchronization, type and length information and a defined delivery period. |
| Carrier / program | The transport's slot count and clock can differ from the channels and sample rate of the decoded program. [Worked examples](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Codec-and-clock-reference) |
| Passthrough / transcoding | Passthrough carries the encoded program onward. Transcoding produces a different encoded representation. The stock Optical Dolby control illustrates the difference. |

### C5 software

| Term | Meaning in this guide |
|---|---|
| Luna / LS2 | webOS service messaging. A service reply reports one component's view of the state. |
| `servicemanager` | LG's service for prerequisite and priority operations. The experiment ran [separate temporary processes](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Supervisor-and-recovery#which-process-is-running). |
| Active Standby | A state reported by LG's power service. The observed kernel and userspace continued running. Confirm a deeper suspend independently. |
| Quick Start+ | A power preference. Read back the actual power transitions before inferring what survived. |
| EIM | External Input Manager. It participates in per-input HDMI profile handling. |
| ALSA / ADEC | Advanced Linux Sound Architecture and LG's audio decoder instances. A running decoder instance can own a compressed route. |
| HAL / DSP | Hardware abstraction layer and digital signal processor. The CPU-side driver configures processing blocks and receives format events. |
| QML | The language used by the HDMI detail view in the badge experiment. |
| Supervisor / guard | The supervisor makes route and lifecycle decisions. A separate guard can act when the main process stops responding. |
| Lease | A time-limited permission to keep an experiment active. Expiry is deliberate in a bounded trial. |
| Resident / persistent | A resident driver can stay loaded across input or output changes within one boot. A persistent installation would arrange to operate across boots. The latter was outside the trial. |

[Return to the C5 audio guide](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Home) · [Architecture](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Audio-architecture) · [Troubleshooting](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Troubleshooting)
