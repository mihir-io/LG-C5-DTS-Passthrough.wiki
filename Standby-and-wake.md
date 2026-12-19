# DTS through standby and wake

**The C5 restarted both DTS core and DTS-HD MA over eARC after short standby with Quick Start+ off and on.** In all four combinations the same source kept sending, the same Rust process and driver survived, and LG started the decoder again. No playback restart, input switch or decoder command was needed to recover after wake.

The TV entered LG's **Active Standby**. The kernel recorded zero successful and zero failed suspends. These observations cover standby periods of about 30 to 67 seconds on firmware 33.31.69. They leave overnight retention, deep suspend and a fresh boot as separate questions.

## What changed during standby?

```mermaid
sequenceDiagram
    participant Source as HDMI source
    participant TV as LG power service
    participant Audio as HDMI and audio services
    participant Driver as Resident driver
    participant Guard as Rust supervisor
    Source->>Audio: Encoded signal continues on HDMI 3
    Audio->>Driver: Initial active path with verified output
    TV->>Guard: Active Standby observed
    Note over Source,Guard: Source clock advances. Process and driver remain in RAM.
    TV->>Audio: Prepare the previous input during wake
    Audio->>Driver: New decoder start and route match
    Driver-->>Audio: Accept output event 5 or 7
    Note over TV,Audio: The Active notification can precede or follow the audio callback.
    Guard->>Audio: Verify live slot, eARC, callback and input clocks
    Guard->>Driver: Confirm original owner and fresh counters
```

A running process tells only part of the story. The TV closed the active playback path during the transition. The fresh start and status counters show that LG acquired the stream again after standby. A supervisor that checked only whether its process or module still existed would miss this distinction.

## Tests and controls

A stock control ran first with Quick Start+ off. LG recorded approximately 24.51 seconds of Active Standby. The temporary RAM marker survived, the HDMI service retained its identity, the TV woke over Wi-Fi and normal 48 kHz PCM returned. No test module was present for the control.

For the encoded runs the TV started on HDMI 1 with normal PCM. The setup selected a measured HDMI 3 input and used the temporary [model and input profile](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/HDMI-and-EDID). LG initially rejected the stream, and the [late-loading procedure](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Loading-options#can-the-tv-make-the-decision-on-its-own) established passthrough **before** the standby request. That setup retry and the later wake were distinct operations.

The source sent silent, verified compressed frames under a black full-screen picture. For MA, each prepared burst included an extension and a lossless substream. Source checks tracked one player process, the HDMI offer, the non-audio flag, write progress and the hardware playback position. A single player continued across every measured cycle. The test exercised normal standby through the LG power service, followed by a network wake request. The power service recorded the off reason as `remoteKey` and the wake reason as `wakeOnWiFi`.

### Results from LG's power log

The table uses the TV's own `tvpowerd` state-change timestamps. Standby begins when the log enters `Active Standby`. The last column compares the C5 audio callback with LG's return to `Active`.

| Quick Start+ | Signal | Time in standby | Source clock samples across run | Fresh eARC callback relative to Active |
|---|---|---:|---:|---|
| Off | DTS core | 30.49 s | 97 | 0.42 s after |
| Off | DTS-HD MA | 66.92 s | 158 | 3.17 s before |
| On | DTS core | 30.22 s | 97 | 0.43 s after |
| On | DTS-HD MA | 66.93 s | 156 | 3.25 s before |

The MA row with Quick Start+ off uses the repeat after the [cleanup improvement](#why-the-first-ma-run-was-repeated). Each row represents a separate cycle. The driver was released between tests. The source clock samples include playback before and after standby.

### Why two clocks can give different answers

LG prepares HDMI and audio while the set is waking. A callback during that preparation can precede the final `Active` event. No audio output during the entire standby interval is implied. The interval from the wake request to the first audible sample was never measured.

The [Rust observer](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/src/device/driver/late/local/standby.rs) periodically reads the current state. Its first observation of `Active` can follow the actual transition. The [implementation report](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/STANDBY.md) uses that sampled observation as zero. For example, in the Quick Start+ on core trial, the callback fell about 0.43 seconds after LG logged `Active`, yet about 0.05 seconds before the observer first read it. Both describe the same run. Use the service log to order events and the supervisor readings to understand what the worker could see.

Core used a shorter standby interval than MA. One trial per setting, different durations and polling uncertainty are insufficient to rank codecs or Quick Start+ settings by wake speed. These silent trials establish TV output signaling. They do not measure receiver lock, audible delay or lip sync.

## What the supervisor checked

| Evidence | Question it answers |
|---|---|
| Active → Active Standby → Active | Did the TV actually enter standby? A blank video, power-saving display mode or screen-off command alone cannot pass. |
| Worker PID, module identity, LG service identities and start times | Did the same processes and driver survive? |
| Kernel suspend counters and the difference between boot time and monotonic running time | Did Linux suspend? The difference changed by less than a millisecond in these cycles. |
| One additional input start and one new output acceptance per run | Did LG open a new path after wake? A pre-standby codec label cannot answer this. |
| Current input, live slot, active receiver, started unmuted decoder and passthrough output | Is the output for the right stream and destination? |
| Event 5 with a 48 kHz two-channel carrier, or event 7 with a 192 kHz eight-channel carrier | Did the expected compressed format reach the TV's eARC reporting path? Carrier width and program channel count are separate. |
| Advancing audio and video counters, unchanged transport generation and stable underflow count | Did the recovered state hold during the verification interval? |

Only the standby test guards use the monotonic clock for their heartbeat deadlines. CPU suspension would otherwise consume the interval during which a frozen worker cannot send heartbeats. An independent elapsed-time bound still ends the test. The short cycles exercised the active-standby path. The separate frozen-CPU case remains untested on hardware.

## Why the first MA run was repeated

With Quick Start+ off, the first MA wake also produced a fresh valid event 7. The strict cleanup check then rejected the kernel log. Two ordinary PCM routing callbacks appeared near the unload boundary, after the decoder had already looked quiet. The module was absent, and a separate check found the expected gate-restoration and unload messages. The model, HDMI profiles and stock PCM also recovered.

The revised [driver guard](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/src/device/driver/late/local.rs) requires 2.1 seconds of unchanged idle state **and** unchanged routing counters in the standby test. It rechecks them after querying the selected input. The expected restoration and unload messages remain mandatory. The new [guard reporting](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/src/device/guard.rs) also distinguishes a child exiting without an acknowledgment from an actual timeout. The MA repeat passed, as did both Quick Start+ on runs.

## Final state and limits

The supervisor and kernel module ran from temporary storage. The TV's settings service temporarily saved Quick Start+ and the model key. At the end, Quick Start+ was off, the model was `TrueHD`, both configuration database hashes matched, and the original input profiles, HDMI cache, receiver state, sound settings and display settings matched the baseline. The source independently read its original EDID. HDMI 1 was selected with unmuted 48 kHz PCM. The six monitored LG services had zero restarts and the DSP reset count remained zero. No audio test process, module or startup installation remained.

### What an overnight observation can establish

A separate control can leave a unique marker and an idle process in temporary memory while the audio configuration stays stock. Compare process start time, marker identity, uptime, service start times and kernel suspend counters across a normal wake. The marker can survive even if a process exits. Conversely, a repeated boot identifier on this firmware cannot prove that a session survived. A missing marker alone may also reflect cleanup.

This control measures the lifetime of RAM and processes. To establish overnight **DTS** recovery, a later test must also check the loaded driver, the active source and the fresh output callback. A new boot requires separate evidence that the launcher starts and can recover a stream already rejected before it ran.

[When to load the driver](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Loading-options) · [The 40-minute trial](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial#resident-playback-after-late-loading) · [Configuration and boot](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Configuration-and-boot) · [Test catalogue](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Test-catalogue)
