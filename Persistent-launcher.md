# Power-on and first-stream loading

**The Rust launcher has passed offline tests. The C5 has no automatic DTS startup job.** Earlier experiments established that a running C5 could initialize its audio driver without a stream and recover an already-rejected DTS stream. The new code connects those two paths to one independent boot guard. A [stock restart](#stock-c5-startup-timing) now gives us a first estimate of the time available for recovery. Actual launcher startup and shutdown on webOS remain untested.

[Implementation and validation report](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/84db9d77e37cdcf4e0daa36ef76658cbf9dff5ce/C5-core-offline/supervisor/LAUNCHER.md) · [Earlier playback timings](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Loading-options#first-stream-listener-in-ram) · [What survived standby](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake)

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

The launcher accepts a verified decoder rejection only while it is less than 14 seconds old. The owner repeats that check before activating the driver. If a DTS rejection happened at the PCM request time of 18.028 seconds, the cutoff would be 32.028 seconds. That leaves **about 0.97 seconds** at the observed Homebrew slot. Waiting for the normal boot completion signal would already miss that cutoff.

For scale, an earlier DTS-HD MA test on a running TV took 2.82 seconds from worker start to the request to load the active driver. That older path would exceed this hypothetical budget by about 1.85 seconds. The new launcher has different checks. This PCM run measured neither a DTS rejection nor a failed recovery.

The next experiment should measure the actual job entry and duration of the checks without loading the driver. Keep the freshness limit while evaluating an earlier launch or a way to establish that the same rejected stream has remained on the same input. Reusing an old rejection after an input change could act on the wrong decoder.

### What returned after restart?

The C5 reported stereo PCM over eARC while the silent source was active. Six monitored audio and HDMI services reported zero restarts and the DSP reset count stayed at zero. The set of failed system units matched the pre-test baseline. The test did not assess audible output.

Inactive HDMI 1 initially used LG's shorter 256-byte EDID. Selecting HDMI 1 once restored its original profile. After returning to HDMI 3, all four EDID readbacks, both configuration databases, the EDID cache and the Homebrew startup script matched their original hashes. No profile write or HDMI service restart was required.

## What a real boot must establish

1. Measure a real startup job against the first decoder request. Determine whether the owner can validate an already-playing stream within the 14-second age limit.
2. Verify a harmless one-use startup and a second start that correctly skips it. Then test the real driver with ordinary audio and with a source already sending DTS.
3. Check whether normal shutdown gives the guard time to retire the driver while the audio graph is still observable. Without a clean stop after loading, recurring mode stays off on the next fresh start.
4. Verify disable, the original `TrueHD` field, actual HDMI readback and ordinary audio. A restored setting and the EDID already cached by a source can differ.

The guard can prevent another attempt on a fresh launch when its durable record survives. It cannot recover a frozen kernel, guarantee that firmware has not already read the model, or prove that a resumed snapshot will run the guard again.
