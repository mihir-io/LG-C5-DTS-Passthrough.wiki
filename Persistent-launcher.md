# Power-on and first-stream loading

**[The development package](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/0bc1785d4a1cabcc7abb0e060981e888dc5ef1d8/C5-core-offline/webos/README.md)** offers both event-based policies in Startup. The C5 has run the interface and compatibility check. [Installing and enabling the managed audio software](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Installation-and-removal) still needs hardware validation. The measurements below come from earlier temporary jobs.

**Both loading modes recovered after [automatic release in Active Standby](#automatic-shutdown-and-wake).** The C5 restored DTS core in power-on mode and DTS-HD MA in first-stream mode. The earlier [recurring trials](#recurring-startup-after-a-clean-stop) covered two software restarts per policy after a controlled stop. Overnight shutdown with a persistent installation is still an open question.

[Launcher and test report](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/8d459c5db4492bd3a467ae1155fc2434a7f005d0/C5-core-offline/supervisor/LAUNCHER.md#automatic-shutdown-and-wake) · [Earlier playback timings](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Loading-options#first-stream-listener-in-ram) · [What survived standby](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake)

## Which option would I notice?

| Choice | During normal viewing | First DTS soundtrack |
| --- | --- | --- |
| Disabled | No load permission. When disabling an owned setup, the guard checks for safe retirement and restores the original model value. | LG handles the input with its stock capabilities once the change has reached the HDMI source. |
| Power-on | The launcher looks for a healthy eARC route and an idle audio graph or suitable stereo PCM. It waits through an unsuitable active soundtrack. | If the driver is ready, LG can start the stream normally. If playback got there first, the launcher checks for a recoverable decoder rejection. |
| First stream | A small Rust listener checks the HDMI audio indication. Silence, PCM and Dolby do not cause driver insertion. | The first valid DTS core or DTS-HD MA rejection can trigger the load and a single decoder retry. The same driver stays resident for later tracks. |

Power-on remains the preferred option for minimizing initial silence. The earlier RAM trial measured roughly 1.5–1.7 seconds to confirmed TV output when the driver was already resident and 4.2–4.5 seconds when it had to load. Those measurements exclude receiver lock and do not predict a cold start with the new program.

In either mode the source must receive a suitable HDMI offer. Enabling the feature would save the owned `TrueHD+dts` setting. The launcher checks the current receiver and selected socket. A player that already decided to deliver PCM may continue to do so. This version qualifies automatic activation for the measured eARC setup. Direct ARC and Optical have separate playback evidence.

## Why a second process?

The listener can hang or disappear. The independent owner controls both the permission and the driver. It reconstructs the current input, checks the build and repeats the evidence checks before activation. It can refuse a stale request even if the listener asks to continue.

```mermaid
flowchart TD
    S[Launch] --> Q{Valid unused permission?}
    Q -->|No| F[Skip activation and check for an owned rollback]
    Q -->|Yes| M{Loading preference}
    M -->|Power-on| A[Wait for a suitable quiet route or current DTS rejection]
    M -->|First stream| B[Wait for a current DTS rejection]
    A --> C[Owner independently verifies candidate]
    B --> C
    C --> D[Consume permission and sync directory]
    D --> E[Diagnostic, fresh confirmation and load]
    E --> R[Resident operation]
    E -->|Interrupted| X[Next launch skips the driver]
    R -->|Controller lost| X
    R -->|Stop or disable| H[Wait for quiet audio and verify removal]
    R -->|Recurring and settled Active Standby| H
    H -->|Recurring and clean stop| Y[Authorize one future attempt]
    H -->|Acknowledged standby release| Y
    H -->|Trial or disable| F
```

The two settings answer different questions. **Power-on or first stream** chooses when to attempt a load. **Once or recurring** chooses whether verified clean removal can authorize another attempt. Even a successful one-use trial stays spent. Waiting without an actual attempt leaves the permission available. Polling and format changes do not write boot records.

A lost controller starts bounded cleanup. For an ordinary stop during playback, the owner can continue supervising until the route is quiet. Removal requires at least 2.1 seconds of unchanged audio state and counters. If the evidence is insufficient the owner will not force removal or authorize another attempt. A fresh boot may be needed.

## What the builder verified

| Experiment | Result |
| --- | --- |
| Native Linux and emulated ARMv7 | All 147 native tests and 145 ARM tests passed. Two tests use native child processes. |
| Parallel launches | A 16-way race admitted one claimant. Twenty consecutive parallel launcher test runs passed. |
| Owner process killed after the diagnostic acknowledgment | Three fresh processes skipped activation. |
| Controller stopped sending heartbeats but kept its connection open | The test owner timed out after 25.05 seconds. Three fresh processes skipped activation. |
| Stop during playback followed by disable | Retirement waited for quiet and the disable request prevented renewal. |
| Audio decision regressions | Both release builds agreed on 2,249 decisions across 19 recordings and rejected all 34 injected failures. |

The filesystem and child processes were real. The audio backend in the failure tests was simulated. The tests did not operate a kernel driver, cut physical power or reproduce webOS snapshot restoration.

## Stock C5 startup timing

**LG started decoding HDMI audio about 13 seconds before the usual Homebrew startup opportunity.** This matters when a source is already sending audio as the TV starts. A movie started later, once the driver is resident or the listener is watching, has a different timeline.

We requested one orderly system restart with Quick Start+ off, the original `TrueHD` model value, eARC and a silent 48 kHz stereo PCM source on HDMI 3. The boot log reported snapshot restoration. We left the Homebrew startup directory empty and installed no observer, launcher or driver. All times below use the TV's own boot clock. These values describe one restart and may differ after standby or loss of mains power.

| Seconds | Observation |
| ---: | --- |
| 12.13 | The external input service started. Its process ID matched the later decoder request. |
| 13.61 | The audio service reported HDMI as the input, with no codec yet. |
| 14.90 | LG logged matching HDMI 3 EDID checksums. This establishes that a profile was available by then. The first read by the source remains unknown. |
| 18.03 | The kernel selected PCM and started decoder 1. |
| 18.16 | The audio output service reported HDMI PCM. |
| 28.72 | The existing Homebrew startup script began. It includes a two-second wait before running jobs. |
| 31.06 | The script started its ten-second wait immediately after processing the empty job directory. |
| 31.77 | First successful remote observation of this boot. |
| 33.04 | webOS reported normal boot completion. |
| 41.26 | We observed the Homebrew failsafe marker cleared. |

We identified the existing ten-second sleep by its parent and command line. The parent and child start times came from field 22 of `/proc/<pid>/stat` at 100 ticks per second. **31.06 seconds is an estimate for the end of the empty startup slot.** It does not measure the start of a custom job. The marker belonged to Homebrew. The independent Rust guard did not run.

### Could an early DTS rejection expire?

The original launcher required a verified decoder rejection less than 14 seconds old even at the last check before activation. If a DTS rejection happened at the PCM request time of 18.028 seconds, the cutoff would be 32.028 seconds. That leaves **about 0.97 seconds** at the observed Homebrew slot. Waiting for the normal boot completion signal would already miss that cutoff.

For scale, an earlier DTS-HD MA test on a running TV took 2.82 seconds from worker start to the request to load the active driver. That older path would exceed this hypothetical budget by about 1.85 seconds. The new launcher has different checks. This PCM run measured neither a DTS rejection nor a failed recovery.

The revised launcher separates finding a fresh rejection from finishing the checks on that same stream. Reusing an old rejection after an input change could act on the wrong decoder.

### What returned after restart?

The C5 reported stereo PCM over eARC while the silent source was active. Six monitored audio and HDMI services reported zero restarts and the DSP reset count stayed at zero. The set of failed system units matched the pre-test baseline. The test did not assess audible output.

Inactive HDMI 1 initially used LG's shorter 256-byte EDID. Selecting HDMI 1 once restored its original profile. After returning to HDMI 3, all four EDID readbacks, both configuration databases, the EDID cache and the Homebrew startup script matched their original hashes. No profile write or HDMI service restart was required.

## Delayed starts on a running C5

We let the TV reject a silent HDMI bitstream and kept the source running. A temporary test program waited the measured 13.03 seconds before the launcher began observing the input. Both the listener and the independent driver owner then had to identify the failure from the C5's own records. The test program could veto a different stream. It could never supply a launch authorization in place of either observation.

| Test build | Mode | Input | Delay before launcher entry | Final check after rejection | eARC output after entry |
| --- | --- | --- | ---: | ---: | ---: |
| First | Power-on | DTS core | 13.033 s | 17.494 s | 6.093 s |
| First | First stream | DTS-HD MA | 13.032 s | 17.353 s | 5.968 s |
| Revised | First stream | DTS core | 13.283 s | 17.286 s | 5.551 s |
| Revised | Power-on | DTS-HD MA | 13.283 s | 17.282 s | 5.597 s |

For example, in the last row LG rejected the track at time zero. The launcher entered 13.283 seconds later. The driver was ready at 17.420 seconds and LG confirmed the eARC output at 18.880 seconds. The artificial wait was part of the experiment. An ordinary movie started after the power-on load would have the driver available already.

### Why the timing changed

Both processes must observe the rejection **before it is 14 seconds old**. Each can retain its own first observation for up to five seconds of checks, with an absolute activation cutoff at 18 seconds. An ordinary later track retains its original 14-second window. The processes compare the current input, decoder slot, clock, service identities, HDMI offer, packet progress and link events. Missing history, a newer decoder operation or a different session invalidates the earlier evidence.

The first core test came within 0.14 seconds of a separate 22-second limit during the final playback observation. The revised build overlaps two independent read-only checks and still repeats the owner's check after confirmation. All recovery commands retain the age check. Final playback verification checks that the same decoder history and output remain intact after the commands have finished.

The last two tests swapped the loading modes and added a quarter-second of delay. The later of the two initial observations was at 13.642 seconds for core and 13.652 seconds for MA. That leaves **348 ms in the tightest run**. An actual boot could take longer. A late first observation cannot authorize a retry.

### What the tests established

All four runs had one decoder start and one accepted output status event. The TV reported 48 kHz for core and 192 kHz for MA, with no increase in the underflow counter during at least six seconds of sustained monitoring. These are transport measurements. The tracks were silent, so they provide no receiver lock or audible onset timing.

The one-use permission was spent in RAM in every run. After the source stopped, the driver unloaded and the guard restored the temporary model setting to `TrueHD`. Stereo PCM, all four HDMI profiles, the configuration databases and the original service identities checked out. The stock PCM check now recognizes either decoder assignment and requires the same slot to remain active while its peer is idle.

## Real Homebrew job timing

**The job started between 30.47 and 32.37 seconds after boot.** The earlier 31.06 s estimate fell inside that range. The 1.90 s spread across three restarts matters because the tightest delayed trial on the running TV had just 348 ms to spare.

For each orderly restart, we staged a [one-use Rust observer](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/c80611cf2f1a9981f678d0aed41c52cd79273852/C5-core-offline/supervisor/examples/startup_once.rs) in Homebrew's existing job directory. Quick Start+ was off. The C5 retained its stock `TrueHD` model value, eARC and HDMI 3. A source sent silent audio across the restart. We deliberately sent DTS even though the stock input profile did not offer it. This isolates what happens inside the TV when a bitstream reaches its HDMI receiver. A typical player might select PCM instead.

| Source | First relevant LG event | Job entry | Elapsed to entry | TV output during the test |
| --- | ---: | ---: | ---: | --- |
| 48 kHz PCM | PCM decoder selected at 18.239 s | 32.367 s | 14.128 s | Stereo PCM |
| DTS core | HDMI detected DTS at 18.992 s | 30.468 s | 11.476 s | Zero channels reported |
| DTS-HD MA | HDMI detected DTS-HD at 18.619 s | 32.048 s | 13.428 s | Zero channels reported |

### Why did the C5 see DTS without a failed decoder start?

The HDMI receiver can recognize a format before LG decides whether to start a decoder. On the core run, LG briefly started PCM, stopped it, then detected DTS at 48 kHz. On the MA run, HDMI detected DTS-HD with a 192 kHz transport clock. In both cases the audio output service reported no input codec. The eARC link stayed on and the TV reported zero channels. We found neither an unsupported DTS codec request nor a failed decoder start in the captured logs. The observations are consistent with a decision upstream of decoder selection. They do not identify the exact decision point.

```mermaid
flowchart TD
    A[HDMI identifies DTS or DTS-HD] --> B{Does LG request a DTS decoder?}
    B -->|No request seen in stock controls| C[No failed start to retry]
    C --> D[eARC enabled, zero channels reported]
    B -->|Request seen in earlier running-TV trials| E{Fresh rejection and same live stream?}
    E -->|Yes| F[Independent verification and one guarded retry]
    E -->|No| G[Leave the decoder alone]
```

**The 14-second clock starts at LG's rejection.** The table measures format detection for the two DTS rows. Neither row establishes how old a rejection would be when both launcher processes are ready. Using those numbers to lengthen the time limit or declare a successful boot recovery would be premature.

### What did the job change?

The observer sampled the TV's boot clock, checked the identity of its own executable, removed that single entry and synchronized the directory. This took 1.843 ms for PCM, 4.614 ms for core and 8.973 ms for MA. It then wrote a small report in RAM and exited. Homebrew's own failsafe marker was present at entry and had cleared by 42.98, 41.23 and 42.10 seconds respectively. The launcher, independent owner and driver were absent in all three runs.

We removed the reports and verified an empty job directory. The DSP reset count and the restart counters of the monitored services remained at zero. Selecting HDMI 1 restored its normal profile and confirmed stereo PCM. After returning to HDMI 3, all four EDIDs, both configuration databases, the EDID cache and the startup script matched their original hashes.

## Startup with DTS enabled in the model

We repeated both encoded restarts with `TrueHD+dts` saved once across the two trials. The HDMI source played the same silent material and its hardware counter kept advancing through each restart. Only the one-use timing job ran. Without the custom driver, LG attempted to select each codec, logged that the kernel did not support it and failed to start the decoder. The eARC link was active with zero channels reported. An unsupported-audio notification was observed during the core trial.

| Silent track | HDMI identified audio | LG failed to start decoder | Rust job entered | Age of failure | Time to 14 s cutoff |
| --- | ---: | ---: | ---: | ---: | ---: |
| DTS core | 18.361 s | 18.362 s | 30.250 s | 11.888 s | 2.112 s |
| DTS-HD MA | 18.814 s | 18.815 s | 30.296 s | 11.482 s | 2.518 s |

The last column gives the remaining time to **observe** the original failure. Activating the driver still requires both processes to agree on a live stream, the selected HDMI profile and the receiver. A newer decoder operation also cancels that evidence.

### Two requests on the first restart

```mermaid
flowchart LR
    A[18.362 s · Core rejected] --> B[30.250 s · Job enters]
    B --> C[31.411 s · HDMI loses audio]
    C --> D[31.487 s · LG stops decoder]
    D --> E[34.675 s · Core detected again]
    E --> F[34.676 s · New rejection]
```

The source saw the old profile, then a short link interruption and the complete DTS profile. LG lost the first signal just 1.161 seconds after the timing job began. A launcher acting on the original request would have to discard it. Spending a one-use permission too early could leave no permission for the second request.

On the second restart the source already had the full DTS profile and read the same profile after reconnection. LG rejected MA once in the first 48.72 seconds. The starting profiles differed, so this comparison cannot attribute the extra request to the codec.

Restoring the model alone still left two inputs advertising DTS. A stock restart with an empty startup directory and input selection restored all four profiles, including the one seen independently by the source. Stereo PCM, both configuration files, the HDMI cache and the startup script matched the original state.

## One-use driver startup

Each job removed its own startup entry before launching two Rust processes. The controller and the owner separately identified the active HDMI input, the LG service, decoder, signal and eARC path. The controller observed HDMI while staging the verified RAM copy. If the owner already saw a rejected start, it could read its own candidate while the controller checked the same stream. A match still required live verification before any claim.

### What changed on the TV during boot

With driver insertion disabled the two processes watched a profile change invalidate a core request. Both chose the replacement request at 34.678 s and finished checking it at 38.152 s. Neither spent a permission. On a different boot the kernel had already discarded the start of the 18-second log history used by the first prototype. The revised reader required coverage of every eligible start, plus the interval needed to pair LG's unsupported-codec and failed-start events.

On the first active attempt the audit found a decoder and a single renderer. LG had never created the other renderer. This was different from the fully initialized graph recorded during earlier playback. The diagnostic exited and the guard restored the original model. The revised check requires explicit confirmation of the absent renderer, its closed decoder, both hardware start flags clear, the matching renderer present, and the expected output and clock. A missing log line alone cannot qualify.

| Verified failed request | Renderer pipeline flag | PCM bypass |
| --- | ---: | ---: |
| DTS core | 1 | 0 |
| DTS-HD MA | 0 | 0 |

The launcher reads these flags after identifying the codec independently. The table describes the single-renderer configuration seen on this firmware. It cannot identify arbitrary streams.

### When did the output return?

All times below use the TV clock. The source ran continuously through each recovery. The output column records the TV's callback after an accepted event and a matching non-PCM eARC format change. The receiver was muted. Audible onset and receiver lock were outside this measurement.

| Input and policy | LG rejected | Driver active | eARC output | From rejection |
| --- | ---: | ---: | ---: | ---: |
| Core at boot, first stream | 18.676 s | 36.697 s | 38.312 s | 19.636 s |
| MA at boot, power-on | 19.029 s | 36.744 s | 38.411 s | 19.382 s |
| Core after PCM, first stream | 71.803 s | 76.029 s | 77.440 s | 5.638 s |

```mermaid
flowchart LR
    A[18.676 s<br/>LG rejects core] --> B[32.523 s<br/>First observation]
    B --> C[32.647 s<br/>Second observation]
    C --> D[34.466 s<br/>One claim]
    D --> E[36.561 s<br/>Final verification]
    E --> F[38.312 s<br/>48 kHz eARC]
```

The first-stream listener stayed unloaded during earlier PCM. After core recovered, MA followed at 114.622 s with the same module identity. In separate PCM power-on trials the driver was resident by 36.55 s and subsequent core and MA each produced the expected output event. The TV can still show an unsupported-audio notification before recovery.

The procfs channel summary stayed at zero during some verified compressed outputs. The decisive evidence was the matched decoder and accepted event, then LG's format setter and channel callback. Core used event 5 and two transport slots at 48 kHz. MA used event 7 and eight slots at 192 kHz. Neither count gives the number of speakers in the program.

### Why a successful run can still be fragile

The tested revision required both processes to observe the failure before 14 seconds of age, final verification before 18 seconds and a still-valid log pair at each retry step within 22 seconds. These were supervisor checks. An HDMI source could start a new stream hours later. The initial clock started at LG's failed Start for that stream.

Core had just 28 ms left at the second observation and 115 ms at final verification. MA had 364 ms and 428 ms respectively. An earlier attempt missed the second observation and stayed silent until a new request. A stronger design would use uninterrupted evidence for the same service, HDMI link and decoder instead of relying on boot speed. Independent process and hardware timeouts still serve a separate purpose.

### Disable, interruption and standby

* An intentional exit immediately after claiming, before insertion, left a spent permission. The next invocation skipped loading and restored the original setting. This was a process interruption with a completed write.
* A Disable request during MA left the driver active. Stable PCM allowed clean retirement and restoration of `TrueHD`.
* Quick Start+ was off. A 31-second Active Standby interval preserved both processes and the driver. The kernel suspend count stayed at zero. A fresh MA stream after wake reached the 192 kHz callback.
* All temporary package files and launch permissions were removed. A stock restart and input selection restored all four HDMI profiles. Both configuration files, the cache and the startup script also matched the baseline. The HDMI source read its original profile and the TV passed stereo PCM at 48 kHz.

The later [standby trials](#automatic-shutdown-and-wake) established when LG's audio graph could still be inspected during Active Standby. Whether a full shutdown reliably gives the owner that opportunity remains open. An unclean shutdown before renewal must leave the next fresh launch disabled.

The guard can prevent another attempt on a fresh launch when its durable record survives. It cannot recover a frozen kernel, guarantee that firmware has not already read the model, or prove that a resumed snapshot will run the guard again.

## Event-based recovery candidate

The [original event-based Rust path](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/9e35397e1c21a50c2cad3d3abca69ce4d36e8373/C5-core-offline/supervisor/LAUNCHER.md#event-based-startup-under-evaluation) was an opt-in build during testing on the C5. It is now the [default startup policy](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/ba422d572d082f46c1a4c4ddd0f91319fe3cfa19/C5-core-offline/supervisor/LAUNCHER.md#proving-the-request-is-still-current) for both loading preferences. The historical 14, 18 and 22 second age limits apply to the comparison build.

```mermaid
flowchart TD
    H[LG reports HDMI port and audio format] --> C[Same service rejects the matching codec]
    C --> S[Same decoder thread reports failed Start]
    S --> Q{Request still matches<br/>the active signal?}
    Q -->|No or missing history| X[Discard request]
    Q -->|Both processes agree| D[Verify driver and retry that decoder]
    D --> R{LG route state}
    R -->|Matched| O[Check eARC output callback and unmuted decoder]
    R -->|Stable muted fallback with advancing packets| F[Recheck request before refresh]
    F --> O
    R -->|Unresponsive| T[End attempt]
```

The recorded mode events used input types 4 for DTS and 202 for DTS-HD. The corresponding decoder codec IDs were 48 and 51. The controller and owner now reconstruct the service generation, task IDs, physical input, slot and original events independently. A missing sequence, a subsequent source change or a different decoder operation invalidates the old request. The event reader also checks for a consistent boot clock and rejects an unqualified suspend history.

The 14, 18 and 22 second limits on request age are absent from this candidate. A stream can still fail to qualify if the log rotates or LG omits evidence. The tests kept the recorded events intact while moving the observation as late as 600 seconds. This does not predict how long the TV will retain those lines.

Routing waits for either LG's own decision or a confirmed muted fallback while new packets arrive. Output confirmation requires the expected decoder and eARC callback. Timeouts interrupt stalled work. They never grant permission for a route change. Packet sampling, callback correlation, process heartbeats and quiet removal still use time where duration conveys information about stability or liveness.

The updated event build passed 162 native and 160 emulated ARM unit tests. The playback replay matched 2,249 decisions across 19 recordings on the native build, emulated ARM and the C5. Both builder targets stopped on all 34 injected playback faults. The output checker separately matched five captured eARC sequences and rejected all 30 altered versions.

## Event-based hardware results

The [same Rust revision](https://github.com/mihir-io/LG-C5-DTS-Passthrough/commit/9e35397e1c21a50c2cad3d3abca69ce4d36e8373) passed all four runs on HDMI 3 with bitstream input, eARC, Pass Through and Quick Start+ off. Each run used a one-use startup job. Power-on tests kept the encoded source playing across a software restart. In first-stream mode stereo PCM played with the driver absent and the permission still available. Only then did the source switch to DTS.

| Mode and format | What happened before recovery | Time from LG rejection to eARC output | Time from launcher entry to eARC output |
| --- | --- | ---: | ---: |
| Power-on, core | LG rejected the stream 12.16 s before launch | 19.14 s | 6.98 s |
| Power-on, HD MA | LG rejected the stream 13.89 s before launch | 20.00 s | 6.11 s |
| First-stream, core | Launcher waited through 39.88 s before rejection | 5.77 s | Includes time waiting for playback |
| First-stream, HD MA | Launcher waited through 42.69 s before rejection | 5.84 s | Includes time waiting for playback |

The endpoint is LG's eARC callback after the decoder accepted the correct status event and LG set the non-PCM format. The silent streams give no measure of audible receiver delay. In everyday use, power-on can start the driver while the viewer navigates menus. The power-on numbers above cover the harder case where the source is already streaming. Both first-stream runs include the time it took to load the driver after the first DTS rejection. No additional driver load was needed within a run.

### What changed at the old deadline

In the power-on MA test the controller and owner took their first samples 14.057 s and 14.193 s after rejection. Both would previously have been too late. The final check was also beyond the old 18 s activation limit. The C5 validated the same HDMI request, verified packet movement and confirmed event 7 followed by the 192 kHz, eight-slot output.

An earlier, deliberately delayed core experiment also exercised invalidation. The first rejection at 18.859 s was followed by NO_AUDIO and Stop. The source returned with a new rejection at 35.056 s. A pair of observers agreed on the replacement. When the one-use launcher was started at 65.149 s, it verified a request older than 30 seconds. Event 5 and the two-slot 48 kHz output followed. The interval from launcher entry to output was 5.71 s. These timestamps depend on how long the C5 keeps its event history.

### Why a PCM transition matters

In the first attempt at MA after stereo PCM, the audit found a single renderer with the pipeline flag set. In the boot MA trace that flag was clear. The owner declined to activate the driver and restored TrueHD.

The revised reader checks that LG started PCM and later stopped it on the same decoder and input. It can follow the brief DEFAULT and NO_AUDIO reports seen between formats. Both processes must agree on the PCM stop identity. The additional renderer case also requires the peer renderer and encoder to be absent, both decoders stopped and PCM bypass off. A missing or mismatched history blocks that exception. The repeated test reproduced the flags and passed. This was a supervisor change. The kernel driver stayed the same.

### Stability and removal

Each row had one permission claim, one driver load and one accepted Start. Two samples per row, 10.8 to 24.1 seconds apart, showed the same driver with unchanged underflow counts. Counts could rise during the transition. No DSP reset occurred. These short tests cover startup, with sustained playback and recurring installations outside their scope.

The temporary package was removed and TrueHD restored. A stock restart on HDMI 3 restored the EDID read by the active source. HDMI 1 still held a different profile until selected once. On return to HDMI 3 all four EDIDs, both configuration databases, the menu cache and startup script matched their baselines. Stock 48 kHz stereo PCM passed and the C5 had no test job, supervisor or driver left.

## Recurring startup after a clean stop

**Can the same setup load the driver again on the next boot?** Yes, after the owner has confirmed safe removal. The [two-boot experiment](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/9b586adad31c21755704d2ff4a832638e6de8183/C5-core-offline/supervisor/LAUNCHER.md#recurring-startup-after-a-clean-stop) ran on HDMI 3 with bitstream input, Pass Through, eARC and Quick Start+ off. Each policy had one temporary setup, two software restarts and one teardown.

```mermaid
sequenceDiagram
    participant T as Test controller
    participant C as C5 launcher
    participant O as Driver owner
    T->>C: Arm recurring once for this mode
    Note over C,O: Boot 1 with DTS core
    C->>O: Verify the current audio request
    O->>O: Claim permission and load once
    T->>C: Return to quiet PCM and request Stop
    C->>O: Wait for quiet removal
    O->>O: Verify removal and renew the same permission
    Note over C,O: Boot 2 with DTS-HD MA
    C->>O: Verify the new audio request
    O->>O: Claim the renewed permission and load once
    T->>C: Return to quiet PCM and request Disable
    O->>O: Release driver and keep permission spent
    C->>C: Restore TrueHD and decline a fresh launch
```

The test controller requested the clean stop and waited for it to complete before restarting the TV. The C5 handled renewal itself. The file identity and digest of the permission matched across each pair. The same startup job advanced to its final name at the first boot and removed itself at the second. The test controller did not reissue permission, reinstall the job or rewrite the model between the two starts. The 180-second lab timeout could only request Disable.

| Loading mode | First boot with DTS core | Second boot with DTS-HD MA |
| --- | --- | --- |
| Power-on, source already playing | 11.12 s from launcher entry to output, including HDMI renegotiation | 6.31 s from launcher entry to output |
| First-stream, initially on PCM | 5.77 s from the first core rejection to output | 5.66 s from the first MA rejection to output |

The measurement starts differ because first-stream mode deliberately waits through ordinary PCM. The endpoint is LG's eARC callback for a silent track. The test could establish TV output timing only.

On the first power-on boot LG replaced its initial request during renegotiation. The supervisor used the new failure at 34.256 s after boot. On the following boot the observers found the same MA request at ages 14.118 and 14.285 s. Both exceeded the earlier age cutoff. In first-stream mode each boot showed stereo PCM with the driver absent and permission unspent until the source changed format.

All four boots produced one accepted decoder Start each. The two core runs reached 48 kHz and both MA runs reached 192 kHz. No DSP reset occurred. The underflow counters were unchanged between the two encoded samples in each run. The webOS update service reported a failure before launcher entry on one boot and succeeded on the next boot.

After each pair, Disable restored TrueHD and a fresh launcher invocation skipped activation. The final stock restart and input refresh restored all four EDIDs. Configuration files, cache and startup script matched baseline, stereo PCM passed and the temporary package was removed.

The controller initiated the clean stop in these trials. The next test removed that step.

## Automatic shutdown and wake

**Can a continuing DTS stream recover after the driver has been removed?** Yes, in the two Active Standby cases below. The launcher recognized shutdown from the C5's power and audio state. It retired the driver, renewed permission and waited for the TV to wake. A new owner loaded a new driver and the supervisor restarted only the affected decoder. Playback kept running at the source throughout the standby interval.

| Mode | Source on HDMI 3 | LG standby interval | Permission renewed after entering standby | TV output after LG reported Active |
| --- | --- | ---: | ---: | ---: |
| Power-on | DTS core | 18.80 s | 5.88 s | 6.65 s, event 5 at 48 kHz |
| First-stream | DTS-HD MA | 18.72 s | 5.89 s | 6.30 s, event 7 at 192 kHz |

The test used bitstream input, Pass Through, eARC and Quick Start+ off. The startup job removed itself at entry. The test controller called LG's power service with the remote-key reason, then sent a network wake request. No one pressed a remote button. There was no Stop message to initiate unloading, no restart of the HDMI input service and no new permission issued from outside the TV. The host requested Disable later for cleanup.

### How the handoff works

```mermaid
flowchart TD
    P[Verified DTS playback] --> A{LG reports completed Active Standby?}
    A -->|No| P
    A -->|Yes| B{Stopped decoder slots and muted output stable?}
    B -->|Busy or waking| P
    B -->|Quiet for at least 2.1 s| C[Owner retires the driver and checks restoration]
    C --> D{Release verified and controller acknowledges?}
    D -->|No| E[Permission stays spent]
    D -->|Yes| F[Renew permission and keep the stream identity in RAM]
    F --> G{What happens next?}
    G -->|Fresh boot| H[Start from durable permission and fresh input evidence]
    G -->|Active Standby ends| I[Check current audio services and start a new owner]
    I --> J{Same HDMI mode and new LG decoder request?}
    J -->|Confirmed| K[Recheck identity and live packets, load and retry once]
    J -->|Changed or uncertain| L[Discard old request and assess current input]
```

**The HDMI clock alone gives the wrong answer.** During standby the C5 may still report DTS at 48 kHz or DTS-HD at 192 kHz. The two decoder slots and physical output tell us whether audio processing has stopped. An open HDMI decoder must be stopped and muted. A never-opened second slot has no mute flag and must match the complete unbound signature. There must be an open HDMI slot. The return audio path must be muted, the optical output quiet and the driver identity and counters unchanged. A change, failed read or sampling gap over two seconds resets the quiet observation.

The [owner](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/8d459c5db4492bd3a467ae1155fc2434a7f005d0/C5-core-offline/supervisor/src/device/launcher.rs) checks the power and audio state again before release. It confirms restoration of the original gate, module absence and audio health. Only a live acknowledgement from the controller and an outstanding Run request let the owner renew a recurring permission. A process that dies before renewal leaves the spent record in place.

### Why the first wake attempts failed

1. An unused decoder had never been opened. Its mute flag read zero. The first check left the driver in place, and LG resumed playback with that same driver. That established continuity but left removal untested.
2. After the monitor recognized this exact unused slot, it could unload. LG requested DTS again without announcing a new HDMI format. The reader rejected the sequence because LG also reported the return to idle PCM.
3. The core trial passed after identifying those reports. MA exposed another variation. The driver printed the same stopped-slot report three times. Expecting one fixed sequence left the TV silent.
4. The revised controller remembers the previously verified request and the boundaries of the active and released periods in RAM. The second MA trial reproduced all three messages and passed. The [reader](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/8d459c5db4492bd3a467ae1155fc2434a7f005d0/C5-core-offline/supervisor/src/device/driver/late/local/continuity.rs) tolerates recognized idle messages in different orders and counts. A new owner independently reconstructs its own request.

A resumed request must still have the same service generation, reader, input, decoder, codec and original HDMI mode. LG must have stopped the right decoder during the verified session, and a new decoder request and rejection must follow release. A gap, different source or conflicting operation prevents that retry. A genuinely new HDMI mode can establish a separate request.

### Why wake took about nine seconds

LG can try to start the decoder **before reporting that the TV is awake**. The first event below is the rejected Start. All times in this diagram are offsets from that event in the MA wake run.

```mermaid
flowchart LR
    A[0.00 s<br/>LG rejects MA] --> B[2.69 s<br/>LG reports Active]
    B --> C[3.20 s<br/>Wake checks pass]
    C --> D[4.81 s<br/>Controller selects request]
    D --> E[7.45 s<br/>New driver active]
    E --> F[8.98 s<br/>192 kHz eARC]
```

| DTS-HD MA measurement | LG rejection to TV output |
| --- | ---: |
| [Earlier RAM listener](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Loading-options#first-stream-listener-in-ram), TV awake | 4.49 s |
| New launcher, first stream after stereo PCM, TV awake | 5.63 s |
| Same launcher and source, wake after retirement | 8.98 s |

The difference between the last two cases is 3.36 seconds. During wake, the launcher spent 3.20 seconds waiting for Active and a healthy audio path. It then took 1.61 seconds to select the request, 2.64 seconds to reach a new active driver and 1.53 seconds to confirm eARC. The equivalent core wake interval was 9.43 seconds from rejection. These are single measurements from silent streams. The test establishes C5 output timing. It cannot establish receiver lock or audible onset.

### How far structured state can take us

| Question | Current evidence | Limitation |
| --- | --- | --- |
| Is the TV awake and the HDMI route current? | LG power and service responses, decoder and output fields, packet counters, EDID and clock readings | Two different tracks can have identical current values. |
| Was this stream verified before the owner released the driver? | A controller checkpoint in RAM, the owner acknowledgement and durable permission state | The stream checkpoint disappears on process exit. Permission alone cannot identify a track. |
| Did LG reject this same stream? | The service's ordered mode, codec and failed Start events, checked against current state | A rejection can precede the launcher. A full history of these events has not been established in an LG database. |
| Was routing accepted and the driver safely removed? | Driver counters, independent live checks, driver audit and restoration messages, LG's eARC callback | Required messages still depend on log retention. A structured driver report could cover more of this lifetime. |

### Validation and remaining limits

The power-on hardware pass preceded the final RAM checkpoint change. The final revision replayed the core transition in unit tests and passed the first-stream MA hardware run. The [test report](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/8d459c5db4492bd3a467ae1155fc2434a7f005d0/C5-core-offline/supervisor/LAUNCHER.md#automatic-shutdown-and-wake) identifies both binaries. Neither passing run recorded a DSP reset. The post-wake underflow counts stayed steady across the sampled interval. The counts could rise during the transition itself.

LG Active Standby kept the controller alive. A [separate overnight control](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake#overnight-with-quick-start-off) with Quick Start+ off produced a fresh boot. A permanent launcher would have to start again and verify permission and input from scratch. A true kernel suspend with RAM retained is a third case. The current event reader blocks late recovery for the rest of a boot that records a successful kernel suspend because it cannot safely compare the timestamps. Neither deep suspend nor overnight automatic renewal was demonstrated here.

The original `TrueHD` setting, all four HDMI profiles, both configuration files, the menu cache and the Homebrew startup script matched baseline after cleanup. One short HDMI 1 selection cleared its cached profile. HDMI 3 returned to stock 48 kHz stereo PCM over eARC. No test installation remained.
