# What was tested on the C5?

This is a catalogue of **questions answered**, including failed attempts that changed the design. Each row groups related observations. A row can contain multiple trials and a recording can support multiple rows. The identifiers are shortcuts for referring to the experiments in this wiki.

All hardware results concern one LG OLED77C5PUA on 33.31.69. The hardware, configuration and coverage varied between campaigns. The temporary software evolved from a workstation-led experiment to a local Rust supervisor and a separate C driver.

| To evaluate a claim about… | Look for… |
|---|---|
| Source support | Actual source readback of the selected input's EDID, followed by a transmitted stream |
| C5 passthrough | Fresh input timing, running path, correct transmitter and a corresponding output event |
| End-to-end playback | Independent receiver format indication and an audible control |
| Recovery | A new stable interval after a known disruption, with the same driver identity where claimed |
| Independence | A trial in which normal operation and cleanup are decided on the TV |
| Durability | Separate evidence for restart, actual power loss, long operation and firmware updates |

## A · Establishing what each input offered

The original stage names belong to the first capability experiments. A changed proposal, a changed driver EDID and a successful stream were three separate milestones.

| ID | Stimulus and control | Result |
|---|---|---|
| A1 · Stage 1 | Change only the guarded model selection and refresh ARC policy. Compare four input images. | The controller gained core and HD in its templates after roughly 17 s. The selected HDMI 1 driver image stayed unchanged in two runs. |
| A2 · Stage 1B | Disconnect HDMI 1 at the source, wait for the updated proposal and reconnect. | The source and TV agreed on the old profile. A real disconnect did not solve the stale input offer. |
| A3 · Stage 1C | Move the same source to HDMI 3, then repeat with HDMI 3 already selected. | The first handshake had both DTS descriptors. Repeating from an active multichannel profile yielded neither. This disproved a fixed split by socket number. |
| A4 · Stage 1D | Compare ARC proposal, HDMI service, per-port controls, live driver and source on selected HDMI 1. | Refreshing the stale HDMI service propagated the full offer through all five views. Eight-channel LPCM was preserved. No DTS playback yet. |
| A5 · Stage 2 | Same prepared core bursts with different source format selection, then stock AC-3. | First PCM, then 48 kHz DTS rejected at decoder ID 48. AC-3 started and reached the output. Advertising alone was insufficient. |
| A6 · Per-input update | Observe the source independently after publishing a changed audio block on one input. | The selected offer could be changed without repeatedly restarting the HDMI services. Subsequent switch trials recovered. |
| A7 · LG generation | Allow the TV to regenerate profiles, check active and idle inputs, then select the waiting input. | Selected inputs acquired the full native eARC pair. HDMI 3 was allowed to wait for selection. No manual publication was needed in the successful standalone run. |

[How LG builds EDID](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/HDMI-and-EDID) · [The rejection in the driver](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Driver-and-DSP) · [The later native profiles](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial)

## B · Establishing the audio path and recovery boundary

| ID | Experiment | Result and qualification |
|---|---|---|
| B1 | Replay the stock admission and routing decisions for DTS and a TrueHD control. | The refusal was distinct from mixer selection and output handling. TrueHD supplied a comparison for unchanged behavior. Offline execution could not validate link timing. |
| B2 | Observe the output event after allowing the input to start. | Core produced event 5, beyond the stock accepted range. HD later produced 7. The incoming codec, DSP codec and output event belong to separate number systems. |
| B3 | Mute, change PCM to AC-3 and return to PCM. | All 291 observations showed mute asserted. This checked the reported state during a real format change. No electrical measurement was made. |
| B4 | Deliberately lose a control reply with a silent PCM source. | The source released its track 4.262 ms after its local deadline, before its waiting control call returned. This demonstrated local timing in that trial. |
| B5 | End a worker partway through a stock routing change. | The independent observer saw the stopped path and mute. Running stereo returned about 814 ms after detection. |
| B6 | Model a DSP delay or indefinitely outstanding call. | Some slow calls completed safely. Permanently outstanding cases could defeat recovery. In a separate early hardware trial, stalled audio operations required a TV restart. |
| B7 | Exercise the native process guard without audio changes. | Normal release, closed pipe, missing renewal, malformed message and lease expiry all ended the rehearsal. |

[Driver and DSP](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Driver-and-DSP) · [Number systems](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Codec-and-clock-reference) · [Supervision and recovery](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Supervisor-and-recovery)

## C · Proving eARC with a receiver

| ID | Experiment | Strongest observation |
|---|---|---|
| C1 | Compare silent DTS and AC-3 with the TV output muted. | The receiver could lose decoder lock on either format. This control invalidated a negative result based only on that display. |
| C2 | Repeat with the transmitter unmuted and timed silent video. | Both the stock Dolby control and the experimental DTS stream held the expected receiver format. |
| C3 | Play eight distinct core cues with matching visual markers. | All eight were heard clearly and judged in sync. Manual local replays agreed with the Dolby control. |
| C4 | Repeat cues within one continuously playing file. | A listener reported an apparent lead near 250 ms. The track had one start. Manual starts did not reproduce a growing offset. No calibrated delay measurement. |
| C5 | Compare a problematic generated HD sample with a separate encoded MA program. | The first sample caused interruptions. The second played normally and the receiver identified DTS-HD Master Audio. The first file's exact defect remains unproven. |
| C6 | Play a complete 86.805 s program carrying a DTS:X extension. | All 112 C5 samples reported HD and the receiver played the compatible master soundtrack. Outgoing object metadata was never captured. |

[End-to-end audio](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/eARC) · [DTS:X evidence](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/HDMI-badges)

## D · Disrupting a working route

Unless a row says otherwise, these are observations of C5 transport and reacquisition. Some sources held an open stream. Others closed it during renegotiation and reopened it after reading the new capabilities.

| ID | Change | Result |
|---|---|---|
| D1 | Leave HDMI 1 and return through another source input or the return socket. | With the revised input-profile approach, core, MA and TrueHD returned on both paths. Earlier repeated service changes could leave all HDMI audio silent. |
| D2 | Repeat with original formats, with DTS advertised, and on a boot without the experimental module. | The loss of input timing was also reproduced with the driver absent. Attribution to a specific function or cable remained open. |
| D3 | Pass Through → Auto → Pass Through and HDMI return → Optical → HDMI return. | A player sometimes paused or resumed video without an encoded stream. All eight verified HD openings in the four later comparisons produced C5 output. |
| D4 | Change per-input Bitstream to PCM and back. Separately select PCM digital output and return. | Both formats came back. One campaign needed one targeted profile repair per digital-output trial. |
| D5 | Divert to TV Speaker or switch eARC support off and back on. | Both formats recovered after stabilization and some retries. Rapid toggles exposed stale replies and clock acquisition before the service state caught up. |
| D6 | Toggle SIMPLINK and the sound synchronization Bypass setting separately. | No loss observed for either format in that topology. The checks did not establish equivalent behavior on every control link or measure acoustic delay. |
| D7 | Change PC mode, Game Optimizer and Deep Color on HDMI 3. | Six trials, 14 encoded starts, same driver. PC mode remained continuous. The others reacquired after link changes, including a 512 → 256 → 512 byte EDID transition. |
| D8 | Disconnect an inactive input under MA. Reconnect it under core. | Neither cable edge interrupted the selected stream or produced a new acceptance. |
| D9 | Disconnect the active HDMI source and allow Home to appear. Reconnect. | Early supervision stopped on an unexpected foreground. The revised controller tolerated the transition, reselected the lost input and confirmed MA and core without reloading. |
| D10 | Disconnect the physical eARC return and reconnect after speaker fallback. | The controller restored the return path, the source reopened and MA and core passed under the same driver. Reconnection was performed by a person. |
| D11 | Divert to Bluetooth with audible PCM, core and MA material. | The listener heard the PCM chirps. Both encoded cases were silent with no reported garbling. |
| D12 | Remain on TV Speaker, Optical or Bluetooth for three minutes, then return. | Each diversion recovered eARC in the observed run. This measured time away from the encoded route. |

[Times, retries and the distinction between recovery and uninterrupted playback](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Route-changes)

## E · Regular ARC and Optical

| ID | Experiment | Result |
|---|---|---|
| E1 | Direct ARC with a restricted input offer. Play a timed core program. | All eight sounds were clear and in sync. An additional speaker test was audible. Individual speaker assignments were not verified. |
| E2 | Direct ARC through an input switch, Auto and TV Speaker. | All three round trips passed with the native controller. The input switch retained its source stream. Menu changes involved a controlled reopen. |
| E3 | Stock Optical baseline with PCM and AC-3. | Audible PCM and a separate six-source-channel AC-3 pass-through control established the output. |
| E4 | Try the HDMI-return matcher on Optical, then use explicit Optical ownership. | The first design made 41 calls with zero matches. The revised design accepted event 5 on output 2. The receiver held DTS. |
| E5 | Play the Optical sync video. | Eight clear aligned cues. The 16.065 s steady interval had no underflow increase. |
| E6 | Change eARC to Optical and back during core playback, including separate reopenings. | One driver produced six distinct events over 55.65 s. Last frames from an old stream and fresh acquisitions were counted separately. |
| E7 | Open Optical with a stale DTS label and old matches from idle state. | Requiring new clock and acceptance evidence allowed two further runs of just over 16 s. |
| E8 | Run stock TrueHD with Optical selected and all experimental components absent. | The receiver reported Dolby Digital stereo for the audible control. The Optical input offer had retained MAT. |
| E9 | Pair an extracted core with its parent MA program while the Optical emitter was off. | Core produced a fresh event. The original MA input stayed on PCM output mode. This comparison measured internal routing only. No live core extraction was demonstrated. |
| E10 | Replay less restrictive mixer policy and packet processing offline. | 64 routing pairs and 16 bypass pairs supplied no working conversion path. A separate offline converter recovered 3,000 generated and 48 additional reference cores. No live insertion on ARC or Optical. |

[Direct ARC and Optical](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/ARC-and-Optical) · [Stock Dolby](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Dolby-reference) · [Packet-level experiment](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/DTS-HD-core-extraction)

## F · Information panel, software migration and startup

| ID | Test | Conclusion |
|---|---|---|
| F1 | Observe the native HDMI detail panel under AC-3, core and MA. | 35 settled samples per format. Mode identified each input. Stock badge data identified only the Dolby control. |
| F2 | Replay the panel logic, then use a short-lived fallback on HDMI 3. | Offline labels agreed across 105 reports. The observer saw DTS and DTS-HD immediately alongside resolution once the stream had settled. Dolby retained its original logo. |
| F3 | Replay the original supervisor recordings against Rust. | 19 cases, 2,249 matching replies. The migration also checked 445 decisions from three additional direct ARC recordings. Some cases reuse the same underlying capture. |
| F4 | Test the later standalone build offline and on ARM. | 63 Rust unit tests and lint passed on the builder. The TV replay matched the 2,249 replies, rejected 34 negative cases and reproduced eight EDID calculations. |
| F5 | Run the native C5 controller through live eARC and direct ARC changes. | Fresh callbacks followed eARC input switches and rapid toggles for core and MA. Direct ARC passed all three E2 comparisons. No repeat of the entire D series on every build. |
| F6 | Compare single-file and directory RAM overlays against the configuration save pattern. | The former obstructed replacement. The latter could capture unrelated updates. Both had unsuitable behavior for general use. |
| F7 | Restart normally and separately interrupt power after a completed model save. | Both boots recovered with the saved value. The model was restored. No audio module was loaded and no write was interrupted deliberately. |
| F8 | Exercise guarded, per-input EDID changes without a driver and end the owner's control connection. | The independent process verified the original profiles and settings. This isolated cleanup from compressed playback. |
| F9 | Run LG-generated eARC profiles with local expiry and two silent encoded programs. | One driver, core and MA events, PCM between them, 64.26 s to local expiry. Driver, model and all four profiles recovered. SSH logging remained connected. |

[Panel](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/HDMI-badges) · [Configuration and restart](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Configuration-and-boot) · [Standalone trace](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial) · [Native validation records](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/VALIDATION.md)

## G · Loading, resident playback and power transitions

| ID | Test | Evidence and limits |
|---|---|---|
| G1 | [Load with no audio](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/IDLE-STARTUP.md) on an already booted TV. | Pausing left an active PCM carrier, so that attempt correctly declined. An idle path later allowed six observations across 907 ms with neither a new start nor an accepted DTS event. The driver unloaded. Earlier boot initialization remains separate. |
| G2 | [Recover a rejected start](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Loading-options#if-the-first-request-was-missed) without restarting HDMI services. | Core and MA recovered through audio-only actions. The moving-picture checks showed no visible glitch during recovery or removal. Both audible checks produced sound. The first core tone number was unknown and the MA estimate was approximate. |
| G3 | [Move the decision to the TV](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Loading-options#can-the-tv-make-the-decision-on-its-own). | The HDMI 3 core run took 9.63 s from rejection to callback. Two independent HDMI 1 MA movie playbacks took 9.76 and 9.90 s. The source kept playing. These times include verification and deliberate waits. |
| G4 | [Keep one module for 40 minutes](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial#resident-playback-after-late-loading). | Each format ran for just over 1,200 s after lock. No underflow increase within either interval. The intentional PCM gap separates the two intervals. Waking the original source restored the final PCM check. |
| G5 | Stock power control, Quick Start+ off. | Active Standby lasted about 24.51 s. Wi-Fi wake preserved the RAM marker, HDMI process and 48 kHz PCM route. |
| G6 | [Four active standby combinations](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake) with continuous silent input. | Both codecs recovered with Quick Start+ off and on. Each cycle kept the same driver, worker and sender. The TV observed one new decoder start and one new output acceptance. The kernel suspend count stayed at zero. |
| G7 | Repeat MA after an ambiguous teardown log. | A strict check caught extra PCM route messages during unload. Independent evidence confirmed removal. Waiting for idle state and counters to settle together allowed the repeat to pass that check. |
| G8 | [Standby build](https://github.com/mihir-io/LG-C5-DTS-Passthrough/tree/984e34eb4e03571957156f38803c22a1ac5d42fe) validation. | 120 native tests and 11 targeted ARM tests passed. The two offline builds agreed on 2,249 decisions across 19 recordings and stopped on all 34 fault cases. The C5 independently matched the recorded decisions. These replays cannot establish real standby timings. |
| G9 | [Overnight stock control with Quick Start+ off](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake#overnight-with-quick-start-off). | About 6 h 11 min between observations. Uptime fell from 19,717 s to 36 s. The temporary process and marker disappeared, and LG recorded a normal boot. No test driver or startup service was installed. |
| G10 | [First-stream recovery in both orders](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Loading-options#first-stream-listener-in-ram), with PCM before and between the encoded streams. | Core and MA each triggered one guarded load. Output followed rejection by 4.22 and 4.49 seconds respectively. Reversing formats retained the driver. |
| G11 | Launch a fresh recovery process after a failed MA request. | Valid eARC output after 4.59 seconds from process entry. The C5 was running throughout. |
| G12 | [Compare four ARM release builds](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/525b99b44a9a8b16db1146f1218b924e02770d45/C5-core-offline/supervisor/FIRST-STREAM.md#compiler-comparison) on the TV. | Optimizing for speed saved about 4 ms across a complete replay. Read-only device checks showed no consistent benefit. Only the original size-oriented release controlled live audio. |

## Open coverage

- Forty minutes of instrumented playback covered two separate encoded intervals. Continuous multi-hour movie playback, a long listening session, deep suspend, overnight behavior with Quick Start+ on and cold startup with an installed launcher are still open.
- HDMI 4 had profile and offline coverage. HDMI 2 primarily served as the return connection. Neither has the live source matrix of HDMI 1 and 3.
- There is no verified live MA-to-core conversion, general internal-app decoding, DTS:X metadata capture or calibrated channel-by-channel latency measurement.
- Optical without an available HDMI recovery route, unattended installation, update handling and a second firmware remain separate projects.

For how to weigh these results and where the implementation lives, see [Evidence, sources and glossary](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Evidence-and-glossary).
