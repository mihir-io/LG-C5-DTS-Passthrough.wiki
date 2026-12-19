# Power-on and first-stream loading

**Both loading options recovered DTS core and DTS-HD MA in [delayed starts on a running C5](#delayed-starts-on-a-running-c5).** The experiments reproduced the timing gap from a [stock restart](#stock-c5-startup-timing) using a temporary launcher in RAM. The C5 has no automatic DTS startup job. Actual boot scheduling and shutdown remain untested.

[Implementation and validation report](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/685c3d968b9c5f55b5e202c5f0c81ef7bab06412/C5-core-offline/supervisor/LAUNCHER.md) · [Earlier playback timings](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Loading-options#first-stream-listener-in-ram) · [What survived standby](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake)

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
    H -->|Recurring and clean stop| Y[Authorize one future attempt]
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

## What a real boot must establish

1. Measure both processes in a real startup job against LG's first decoder request. Confirm the first observations arrive within 14 seconds even when the TV is busy.
2. Verify a harmless one-use startup and a second start that correctly skips it. Then test the real driver with ordinary audio and with a source already sending DTS.
3. Check whether normal shutdown gives the guard time to retire the driver while the audio graph is still observable. Without a clean stop after loading, recurring mode stays off on the next fresh start.
4. Verify disable, the original `TrueHD` field, actual HDMI readback and ordinary audio. A restored setting and the EDID already cached by a source can differ.

The guard can prevent another attempt on a fresh launch when its durable record survives. It cannot recover a frozen kernel, guarantee that firmware has not already read the model, or prove that a resumed snapshot will run the guard again.
