# LG C5 HDMI audio field guide

**[DTS Passthrough for webOS v0.1.7](https://github.com/mihir-io/LG-C5-DTS-Passthrough/releases/tag/v0.1.7)** has passed both loading policies on the running C5. The C5 passed DTS core and DTS-HD MA over eARC in both playback orders. The app refreshed stale input profiles, released its driver and restored `TrueHD` and all four original HDMI profiles before removal. See [automatic HDMI refresh and safe release](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Installation-and-removal#automatic-hdmi-refresh-and-safe-release) and the [TV sound checklist](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Installation-and-removal#tv-sound-checklist).

**[Automatic shutdown and wake](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Persistent-launcher#automatic-shutdown-and-wake)** passed in LG Active Standby. The C5 removed the driver, renewed permission and recovered the continuing stream after wake. Power-on restored DTS core and first-stream restored DTS-HD MA. The [timing breakdown](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Persistent-launcher#why-wake-took-about-nine-seconds) shows why recovery took longer than an ordinary track start.

**Can the C5 forward a DTS bitstream that its stock software refuses?** Yes, on the tested firmware. With temporary changes, the receiver identified DTS core and DTS-HD Master Audio over eARC. DTS core also played over regular ARC and Optical. The C5 could forward a compressed stream even when its own HDMI information panel had no name for it.

This wiki follows the signal through one **LG OLED77C5PUA**, firmware **33.31.69**, webOS **10.3.1-3007**. It records an engineering experiment. It makes no compatibility claim for other builds. Installing and enabling the audio software adds a Homebrew startup entry. The hardware checks described here ended with that entry removed.

![Four independent questions follow the path from the advertised input profile to the receiver. The example shows DTS core, codec 48 and status 5.](https://raw.githubusercontent.com/wiki/mihir-io/LG-C5-DTS-Passthrough/figures/signal.png)

## What reached the far end?

| Route | DTS core | DTS-HD MA | Strongest evidence |
|---|---|---|---|
| [eARC](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/eARC) | Confirmed | Confirmed | Receiver format indication and listening. Later silent trials independently checked C5 output events. |
| [Direct ARC](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/ARC-and-Optical) | Confirmed | Excluded from the tested policy | Eight clear cues in sync and fresh 48 kHz callbacks. |
| [Optical](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/ARC-and-Optical) | Confirmed | Excluded from the tested policy | Stable DTS indication followed by an audible sync test. |
| [Bluetooth](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Route-changes) | Silent in diversion test | Silent in diversion test | Audible PCM control. Both encoded inputs were muted on this route. |
| TV speakers and internal apps | Unestablished | Unestablished | Switching away and returning to HDMI tested recovery. Local DTS decoding is a separate question. |

**DTS:X remains open.** A DTS:X-bearing stream played as compatible DTS-HD Master Audio. No measurement at the eARC output established whether object metadata survived. [What the badge can say](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/HDMI-badges)

## Three results worth remembering

1. **An EDID is an invitation.** The stock TV knew the connected eARC endpoint accepted DTS. Its HDMI inputs still omitted DTS. When the source finally sent it, the kernel rejected the codec independently. [Follow the two decisions](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/HDMI-and-EDID)
2. **An active decoder can forward compressed audio.** Its running state is part of LG's routing machinery. A decoder label of PCM or unknown can coexist with a valid compressed output. [See the driver and DSP graphs](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Driver-and-DSP)
3. **The selected output matters.** With Optical selected, stock software accepted a TrueHD input and emitted Dolby Digital stereo in the measured case. The paired DTS-HD experiment found no comparable automatic core extraction. [Compare Dolby](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Dolby-reference) · [Inspect the packet experiment](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/DTS-HD-core-extraction)

## Choose a reading path

| Question | Start here | Then read |
|---|---|---|
| How is the C5 built? | [Audio architecture](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Audio-architecture) | [Codec and clock reference](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Codec-and-clock-reference) |
| Why does sound disappear? | [Trace a silent stream](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Troubleshooting) | [Inputs, outputs and cables](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Route-changes) |
| Which parts run on the TV? | [Supervisor and recovery](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Supervisor-and-recovery) | [Standalone trial](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial) |
| Could one app support more firmware versions? | [Packaging and firmware compatibility](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Packaging-and-compatibility) | [Configuration and boot](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Configuration-and-boot) |
| What survives a restart? | [Configuration and boot](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Configuration-and-boot) | [Evidence and limits](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Evidence-and-glossary) |
| When can the TV load the driver? | [Loading options](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Loading-options) | [Supervisor and recovery](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Supervisor-and-recovery) |
| What was actually tested? | [Experiment catalogue](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Test-catalogue) | [Source map and glossary](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Evidence-and-glossary) |

## Where the project stands

**The driver can recover a stream already in progress.** The Rust listener verified LG's failed start and retried just the audio path. The source kept playing. The latest silent trials measured **4.22 seconds for core and 4.49 seconds for MA** from rejection to confirmed eARC output. Each driver then handled the other format without reloading. Earlier video tests showed no visible interruption. [First-stream and resident timing comparison](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Loading-options#first-stream-listener-in-ram)

The [64-second standalone trial](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial) used LG-generated eARC profiles, one driver instance and a Rust controller with its command input closed. It completed both codec checks, returned to PCM and restored the original configuration. Its timer deliberately ended the test. The separate badge prototype and the direct ARC and Optical trials have different evidence.

The [40-minute resident trial](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial#resident-playback-after-late-loading) kept one module loaded for 20 minutes of core, a short PCM interval and 20 minutes of MA. Neither timed interval showed an underflow increase. The later [standby and wake study](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake) found that both formats returned on their own with Quick Start+ off and on. LG stayed in Active Standby during these short tests.

The [overnight stock control](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake#overnight-with-quick-start-off) produced a new boot after about six hours with Quick Start+ off. The original process and RAM marker were gone. The earlier [power-loss trial](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Configuration-and-boot) covered a completed model save with no module loaded. No permanent launcher was installed in either test.

Open questions include extended movie playback, deep suspend, overnight startup with a persistent launcher, the first EDID a source reads during a route change and recovery when a driver is unavailable.

**Reading convention.** “Observed” describes hardware or file readback. “Heard” and “displayed” describe human observations. “Replayed” means a controlled offline test. “Proposed” describes an unimplemented design. [How to interpret the evidence](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Evidence-and-glossary)
