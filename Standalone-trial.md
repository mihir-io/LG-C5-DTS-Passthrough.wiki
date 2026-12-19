# Standalone eARC operation in RAM

**Follow-up** · [40 minutes of resident playback after late loading](#resident-playback-after-late-loading) · [Standby and wake with both formats](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake)

**One TV-side controller and one driver instance handled two separate encoded streams with a PCM interval in between.** LG supplied the source-facing EDIDs. The controller had standard input closed, made its own audio decisions, ended on its own timer and restored the measured baseline.

This was a bounded test of local control. A workstation remained connected for logging and supplied the equivalent of a user operating a remote and a player. There was no boot installation, indefinite service or integrated badge publisher.

![The observed input alternates between HDMI 1 and HDMI 3. The first encoded callback appears at 7.27 seconds and the second at 23.96 seconds, measured from the first observer sample.](https://raw.githubusercontent.com/wiki/mihir-io/LG-C5-DTS-Passthrough/figures/trace.png)

## What “standalone” means here

| The C5 handled locally | The external lab handled |
|---|---|
| Menu, service, receiver, clock and per-port observations | Initial transfer of the temporary executable and measured driver |
| Model preparation and profile validation | Test source selection, generating and starting the two silent programs |
| Decoder ownership, fast sampling, event correlation and guard renewals | Acting as the remote to switch between HDMI 1 and HDMI 3 |
| Session expiry, driver removal, model rollback and profile checks | Collecting telemetry, verifying the EDID independently at the source and checking video playback afterward |

The C5 supervisor required no workstation heartbeat or playback command. The open SSH connection still carried output. The experiment did not sever every network connection while playing. The executable and module ran in a temporary RAM directory. The temporary model request touched the [flash-backed factory setting](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Configuration-and-boot).

## Stage A · Let LG generate the audio blocks

A driver-free rehearsal first checked the stock software, known input images, settings, receiver and PCM route. The model was changed under the independent guard. The initial service change alone left the active input's old audio block in place. One guarded eARC refresh made LG recalculate the profiles.

| Socket | Initial stock EDID | First observed after refresh | Later observation |
|---|---|---|---|
| HDMI 1 | `29809a6e4e6c` | `dbae8a2490cc` | Full native pair while selected |
| HDMI 2 | `079c8d7d2c90` | `51ef42c97d22` | Identified as the return socket |
| HDMI 3 | `2f3ae2a131c7` | `2f3ae2a131c7` | `c150d2a9f378` on selection, also read by the source |
| HDMI 4 | `d0d56b65bc6d` | `35c6115a7885` | No source. An LG-generated change alone was not counted as live use. |

Values are SHA-256 prefixes of the **complete input EDIDs**. A common audio block does not imply identical EDIDs. Each socket can have different addressing, timings and ancillary capabilities.

The observer marked HDMI 3 `awaiting_selection` because the proposed template and layout agreed but the driver still had the original bytes. It did not publish a manual correction. Once the input was selected, LG generated the expected EDID and the source read it. No service restart or direct EDID publication was needed.

The final two sources both had the measured full audio block `32 0f7f07 150750 570600 3d1ec0 5f7e07 675400` during the respective checks. That result is specific to this confirmed eARC capability pair.

## Stage B · Two streams under a single owner

The trial clock started before the first complete observation. The following times use the **first observer sample** as zero so the sequence can be reconstructed independently from the C5 timestamps.

| Relative time | Observed milestone |
|---:|---|
| 0.00 s | HDMI 1 selected. HDMI 3 still awaiting selection. |
| 3.23 s | First complete observation of HDMI 3 with LG's full profile. |
| 7.27 s | Core callback, event 5, output 3, 48 kHz carrier. |
| 14.73 s | Discarded a sample that straddled a transition. |
| 16.37 s | HDMI 1 observed again. Blanked video and PCM verified between trials. |
| 20.98 s | Discarded a second changing sample. |
| 22.91 s | HDMI 3 observed with the same full profile. |
| 23.96 s | HD callback, event 7, output 3, 192 kHz carrier. |
| 32.59 s | HDMI 1 observed again. |

The first distinct and stable states were logged separately. The plotted boundaries indicate observation times. They do not give exact cable edge times or decoder acquisition latency.

| Source material | Matching observations | Span | Underflow counter in those samples |
|---|---:|---:|---|
| Silent DTS core | 16 | 5.451 s | 1,618 throughout |
| Silent DTS-HD MA | 17 | 5.823 s | 1,958 throughout |

The difference between those counter values accumulated **between** the measurement windows. Stability inside each window is the useful observation. The source supplied MA material. The C5 confirmed the HD family. Earlier [receiver listening tests](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/eARC) established MA playback separately.

## Stage C · Local expiry and recovery

The supervisor took **129 observations**, the fast sampler captured **2,324 counter samples**, and the test verifier completed **43 overlapping log checks**. The controller recorded two output callbacks under the same owner and ended locally at **64.26 seconds** against a 64-second observation budget.

The following checks all passed.

- The driver was absent and its guard reported removal.
- The model returned to `TrueHD`. Both configuration digests and the original settings matched.
- All four input EDIDs, service records and tracked service identities matched the preflight snapshot.
- The independent source read back its original profile.
- HDMI 1 returned to working PCM and the idle video continued with the picture blanked.
- A follow-up check found no temporary test directory.

The deliberate stop is a successful result. A production service would not expire because a 64-second timer ran out.

### Earlier attempts are part of the result

The first active attempt hit a retry-timer underflow during an input change. The model and driver recovered but a guarded refresh and input selection were needed to clear stale profiles. A subsequent attempt stopped after the kernel log rolled past a previous callback. [Both failures and their corrections](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Supervisor-and-recovery) informed the successful build.

LG's display driver also logged vertical blank wait timeouts during some switches, including a run with the audio driver absent. The kernel warning flag remained set for that boot. The first eARC negotiation populated an initially empty regular ARC fallback label with `AC3`. These runtime observations distinguish the final **session** comparison from a claim that every volatile value equaled the very first observation of the day. The active eARC capabilities and saved preferences recovered.

## Resident playback after late loading

The [late-loading experiment](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Loading-options#can-the-tv-make-the-decision-on-its-own) and the long-running Rust supervisor now share an engine. A follow-up on firmware 33.31.69 kept **one driver instance** for 20 minutes of DTS core, a short PCM transition and 20 minutes of DTS-HD MA on eARC. The test supplied a measured profile on HDMI 3 to start the stream before loading the driver. This differs from the earlier trial in which LG generated the profiles.

```mermaid
flowchart LR
    A["DTS already arriving"] --> B["LG rejects first start"]
    B --> C["Load once and retry audio"]
    C --> D["20 min DTS core"]
    D --> E["Short PCM interval"]
    E --> F["LG acquires DTS-HD"]
    F --> G["20 min DTS-HD MA"]
    G --> H["Release and restore"]
```

| Measurement | Core | Master Audio |
|---|---:|---:|
| Counted after lock | 1,200.195 s | 1,200.319 s |
| Output carrier | 48 kHz | 192 kHz |
| Timed samples | 3,292 | 3,292 |
| Underflow counter | 10,240 → 10,240 | 10,670 → 10,670 |
| Source clock observations | 1,616 | 1,605 |

Every timed observation required active passthrough and the same unmuted decoder. The underflow counter advanced during the intentional break between tracks. Neither timed interval saw an increase. The controller also took 88,140 fast samples across the full session. Its sampled resident memory stayed between 916 and 948 KiB. Its own CPU time averaged 4.83% of one core with instrumentation active, excluding child processes.

Core required one audio retry. The C5 acknowledged output 9.081 seconds after LG's rejection. The resident driver then handled MA through ordinary playback. The interval from the first observed DTS-HD input to confirmed output was 1.602 seconds. The two measurements start at different events and cannot isolate the cost of loading the driver. The source verified the MA extension and both tracks carried low-level chirps. Receiver audibility was outside the automated check.

**Cleanup had a separate source issue.** After both intervals finished, the module unloaded and the original model and profiles returned. The final automatic PCM assertion failed because the original input's player had gone to sleep. Waking it and generating menu audio produced normal 48 kHz PCM. A second check confirmed both configuration database hashes, the saved cache, `TrueHD`, all four input profiles, zero DSP resets and no restarts of the six monitored services. No boot job or test files remained on the TV.

Read the [test method and full results](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/24439211920cd4e902067052665fb8030fa43845/C5-core-offline/supervisor/ENDURANCE.md) or the [resident monitor](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/a31b792b437eb491053bf9a53bc488238258e289/C5-core-offline/supervisor/src/device/driver/late/local/endurance.rs). The test used repeated short audio samples on a black surface. Extended movie playback remains open.

## What survived standby?

The next experiment kept a source transmitting while LG entered Active Standby. Each run kept one worker, its guards and its driver. On wake LG opened a new decoder path and reported a fresh eARC format without a second audio retry. Both core and MA passed with Quick Start+ off and on. A [separate comparison of LG's power log with the observer](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake#why-two-clocks-can-give-different-answers) explains why MA output appeared before webOS reported a fully active TV.

These experiments answer complementary questions. The 64-second mode used LG-generated profiles. The 40-minute and standby fixtures supplied the measured HDMI input offer to establish the test signal. The latter two establish audio behavior after acquisition. They do not establish what a source sees at cold startup.

## Where the scope ends

The observer understands all four socket numbers. The active experiment's preparation and recovery deliberately require a known firmware, hardware layout and receiver. A broader implementation would have to discover and revalidate replacements, support late wakes and operate through output changes without a workstation. HDMI 4 was evaluated by profile and synthetic test, not live playback.

The [source revision](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/standalone/native.rs) also requires a confirmed HD-capable eARC route throughout the bounded trial. Separate native direct ARC and resident Optical tests establish those paths. They are not modes exercised by this particular run.

**Evidence** · [Native EDID investigation](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/STANDALONE.md) · [Observer](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/standalone.rs) · [Profile preparation and rollback](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/profile.rs) · [Test catalogue](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Test-catalogue)
