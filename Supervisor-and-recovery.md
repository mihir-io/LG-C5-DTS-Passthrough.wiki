# What the supervisor owns

The audio module handles a narrow decision at the point LG routes or reports audio. The Rust supervisor sees the context the module cannot infer from one call, including the selected input, current return mode, other output choices, receiver capabilities and whether a profile still belongs to the experiment.

The project used several generations of instrumentation. Early tests used separate source and TV helpers. A later Rust policy initially used a Python device adapter. The native C5 path now runs a single Rust executable in several process roles, plus a C kernel module. The test workstation still generates stimuli and collects observations.

![The C5 observer renews local driver and configuration guards. Driver release precedes profile restoration. The external test controller receives the observer log.](https://raw.githubusercontent.com/wiki/mihir-io/LG-C5-DTS-Passthrough/figures/guards.png)

## Process boundaries

| Responsibility | Implementation in the measured build |
|---|---|
| Early acceptance and routing | Firmware-specific C module associated with LG's audio driver. It records qualifying matches, audio starts and accepted statuses. |
| Device inspection | Rust readers retrieve input, decoder, transmitter, configuration and service observations. They check ownership before and after a sample. |
| Policy | Rust evaluates events, counters and transitions. The recorded-decision interface can run without a device. |
| Independent recovery | Child processes of the same binary own the driver, temporary model and specific setting changes. They have separate command pipes and deadlines. |
| External stimulus | A lab controller selects inputs, operates a source, observes the source-side EDID and records results. In the native standalone trial the TV observer receives no commands from this controller. |
| Temporary badge experiment | A separate display-only prototype. It was not integrated into the final standalone audio trial. |

The Rust crate forbids unsafe code in its own sources. This scope excludes dependencies, the C component, the kernel and LG firmware. Changing language does not remove the possibility of a blocking driver call.

## Which process is running?

During the 40-minute trial, all three project processes resolved to **one executable** in a randomly named directory under `/tmp/c5-rust.*/c5-supervisor`. The C5's mount table identified `/tmp` as `tmpfs`. The launcher transferred the verified program and audio module into that private directory for the trial. The parent started its helpers using `/proc/self/exe`, which refers to the same mapped executable. The three command lines distinguish the work each process performs.

| Observed role | Endurance argument | Standby equivalent |
|---|---|---|
| Main controller and observations | `--c5-endurance` | `--c5-standby` |
| Independent model and profile restoration | `--c5-endurance-guard` | `--c5-standby-guard` |
| Driver owner and verified unload | `--c5-endurance-driver` | `--c5-standby-driver` |

The [guard implementation](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/src/device/guard.rs) uses dedicated command pipes. The audio module itself runs in the kernel. Closing a terminal, finding a filename or counting user processes alone cannot establish whether the module has unloaded. Check module presence, the restoration messages and the actual output path.

### LG's servicemanager

The stock executable `/usr/sbin/servicemanager` belongs to `servicemanager.service`, with PID 1 as its parent. The measured unit in `/etc/systemd/system/servicemanager.service` starts after the Luna hub and the volatile mount service. It has a restart-on-failure policy. The registered Luna name is `com.webos.service.servicemanager`. Its internal API lists status, launch and close operations for prerequisite services, plus priority controls.

Those observations identify LG's own service. The experiment had no registration with that service, no unit of its own and no installed launcher. The service's restart policy therefore says nothing about the lifetime of `c5-supervisor`.

## Anatomy of a bounded session

1. **Inspect stock.** Check target software, expected module identities, absence of a previous driver, menu state, foreground input, known EDIDs, receiver capability and unmuted PCM. The measured compatibility checks include eight stock module references.
2. **Arm configuration recovery.** The configuration guard captures the preimage before a temporary model request. A separate guard owns the eARC setting during a required refresh.
3. **Prepare the profile.** Validate the effective model and configuration file. Use the [actual driver EDID](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/HDMI-and-EDID) as evidence. A proposed secondary profile can wait for input selection.
4. **Acquire the audio driver.** A diagnostic validates the target and returns to PCM. The active guard verifies the expected module instance, self-tests and counter scope. Do not assign an existing unrelated driver to this session.
5. **Observe the live route.** A separate fast sampler watches the counters while slower calls query webOS. A failed read invalidates provisional state. A fresh output acceptance must match the active input, slot, transport and format.
6. **Close in order.** End the active session and release the driver. The configuration owner waits for the driver to be absent, restores the saved model and refreshes stale LG profiles when the measured conditions allow. Compare the final state and verify PCM independently.

An early callback during a known route transition can be held temporarily. A nominally correct EDID and a menu acknowledgment alone cannot authorize indefinite operation.

## Keeping the worker across wake

The [standby test](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake) separates a planned power transition from a fault in a playing stream. Once the initial recovery is verified, the normal fast playback sampler ends. The standby observer monitors the expected power sequence and driver counters, renews the two guards locally and checks for new output evidence after wake. It does not extend the ordinary playback outage allowance. A frozen CPU cannot send a heartbeat. Only the standby test uses a clock that excludes CPU suspension for the guard deadlines.

The guard still demands a quiet path before releasing the driver. After a wake the decoder may settle before LG finishes its last PCM route callbacks. The revised test also checks that the routing counters have stopped changing and rechecks the foreground before releasing. See [the cleanup repeat](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake#why-the-first-ma-run-was-repeated).

## Which safeguards are experiments?

| Keep as an engineering property | Bound to the lab |
|---|---|
| Check compatibility, actual input and selected output. | Pinning the exact sources, input sequence and measured receiver profile. |
| Keep driver ownership and teardown verifiable. | End the standalone exercise after 64 seconds. |
| Withdraw unsupported advertising on disable or failure. | Restore the factory setting after every completed temporary session. |
| Reject stale evidence and avoid conflicting with a user change. | Simulated remote commands, fixed reopen delays and per-test source deadlines. |
| Know when a new stream actually starts. | Require a complete diagnostic log interval to certify every acceptance. |

The final row matters particularly for long use. The original diagnostic recorded the first five accepted formats. A single output-switch test produced six. The current C5 experiment retains the first **32** for verification. A future indefinite implementation needs a reliable event or state interface independent of kernel log retention. Reading diagnostic text forever would turn a successful stream into a false failure when the log wraps.

## What motivated the recovery design?

### A control return is weaker than an applied change

In offline driver tests a setter could return success with the cache updated while an independent DSP query still reported the old property. An inactive query could also succeed without writing a value. The early audio adapter initialized a sentinel, checked the response and required a separate observation of the change.

The hardware mute routine wrote a cached mute value into two output-bank copies. Other setup routines could write the banks during a format change. A mixer mute, a DSP property, the hardware shadow and the receiver's physical mute are different observations. None of the software checks measured acoustic silence by itself.

### A blocked request can outlive a deadline

Saved driver branches requested waits of 25 or 1,250 ticks. With the measured 250 Hz kernel configuration these represent 100 ms or 5 s. That calculation is a branch-specific wait request, not a measured DSP response time.

In offline fault tests, 14 modeled cleanup operations with 100 ms delays reached a verified muted stop in 104.0–124.8 ms. Four permanently outstanding calls were among the unresolved cases. A second worker can help only when it can acquire the required locks and get independent replies. Sharing a blocked driver is not equivalent to having an independent physical cutoff.

One earlier live format transition left audio threads and diagnostic readers blocked inside stock kernel operations. Recovery required a TV restart. Later monitoring used narrower passive fields. A separate process can handle a failed userspace controller. It cannot promise recovery from a hung kernel or power failure.

### What was actually interrupted?

| Controlled trial | Observation | Limit |
|---|---|---|
| PCM source with a deliberately missing reply | The source released its dedicated silent track 4.262 ms after the logical deadline, 53.329 ms before the receive call returned. | One source-side timing result. No forced kernel stall. |
| Muted PCM → AC-3 → PCM | The output controller reported mute in all 291 observations. | Sampling did not measure physical clicks or prove uninterrupted electrical mute. |
| Worker exit during a partial route change | The independent observer still saw a stopped decoder, fallback route and mute. Running stereo returned roughly 814 ms after it detected the exit. The original mute state returned later. | A controlled interruption during a stock transition. |
| Native guard rehearsal | Release, closed control pipe, missing renewal, invalid message and absolute expiry all terminated as expected. | Dry process tests. No simulated power cut while writing configuration. |

## Two failures in the native trial

An initial error path sampled the clock twice while constructing an unsigned elapsed time. The second value could be later than the first, causing an underflow on the very first retry. The driver was removed and the model restored, but the surviving guard could no longer launch its setting helper from the temporary pathname. The saved configuration was correct while the EDIDs were stale.

The revised timer uses the same timestamp for initialization and comparison and rejects reversed time. A surviving guard can start another role from its own running image after temporary file cleanup. The five dry cases passed on the TV under that condition. The original stale profiles were cleared and compared against the saved baseline.

A second trial lost the start of the relevant kernel log between callbacks. The verifier now scans overlapping intervals, withholds progress across gaps and refuses to skip an unverified acceptance. The [successful run](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial) discarded two observations during real switches, verified both formats and closed locally.

**Source** · [Guard processes](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/guard.rs) · [Live sampler](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/live.rs) · [Configuration restoration](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/profile.rs) · [Resident limits](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/resident/README.md) · [Boot recovery](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Configuration-and-boot)
