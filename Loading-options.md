# When can the C5 load DTS support?

The [persistent Rust launcher](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Persistent-launcher) implements both loading preferences and a separate boot guard. Both options passed [delayed starts in RAM on the C5](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Persistent-launcher#delayed-starts-on-a-running-c5). This page records the earlier on-TV evidence behind those decisions.

There are two races at power on. **The source chooses its audio format from the HDMI capabilities it reads. LG then tries to start a decoder for the signal it receives.** Winning either race alone can still leave a movie playing in stereo or with no sound.

This page tracks the options considered for the OLED77C5PUA on firmware 33.31.69. It separates observations on a running set, offline results and designs that have never run at boot. No automatic boot loader has been installed.

**A running C5 can recover a missed decoder start without restarting `extinput-integration`.** We observed this on eARC with both DTS core and DTS-HD Master Audio. The source was already transmitting DTS. If the source chose PCM because of an earlier HDMI offer, the same procedure has no DTS stream to recover. [Jump to the hardware evidence](#hardware-evidence)

```mermaid
flowchart TD
    A[Source reads HDMI capabilities] --> B{Source sends DTS?}
    B -->|No| C[Source can keep PCM or Dolby until playback reopens]
    B -->|Yes| D{LG HDMI service allows DTS?}
    D -->|No| E[LG can request decoder stop]
    D -->|Yes| F{Driver ready at codec selection?}
    F -->|Yes| G[Start decoder and check output route]
    F -->|No| H[Codec rejected, input can still be live]
    H --> I[Verify driver and same incoming stream]
    I --> J[One audio recovery attempt]
    J --> G
    G --> K[Check actual data movement, routing and output]
```

## The measured window

One snapshot startup gave the following times. A snapshot can contain processes and state prepared earlier. These values help us rule out some ordering assumptions. They are neither deadlines nor measurements of the earliest possible source read.

| Time after boot | Observation | Meaning |
|---:|---|---|
| 1.17–1.30 s | systemd read the initial unit definitions | Files on a later application mount cannot participate by mere presence. |
| 1.97 s | Audio firmware helper reported success | A candidate prerequisite for a readiness check. The DSP and audio objects still need verification after restore. |
| 3.00 s | Audio services started | These timestamps repeated across captures. |
| 5.76 s | An input application process already existed | Preloading makes process discovery unreliable as a playback trigger. |
| 11.35–11.45 s | Application media mounted, HDMI app requested, then writable storage reported ready | The app request preceded the storage milestone. |
| 12.49–12.51 s | Basic target, then `extinput-integration` | The interval was about 26.5 ms. A fixed sleep cannot guarantee driver readiness. |
| 14.17 s | First retained HDMI audio source selection | Waiting for the external input manager alone can miss this event. |
| 14.42 s | External input manager and ARC controller started | This is where receiver and profile checks become useful. |
| 15.21 s | All four HDMI EDID checksums were already readable | Linux service ordering alone cannot prove what the source saw first. |
| 17.55 s and about 27.93 s | Developer service and Homebrew marker | Both appeared after external input integration in this capture. |

On a fully booted C5 with no incoming audio, we inserted the driver in RAM. The time from the layout report to the active message was about 47 ms. Activation and checks observed by Rust took about 143 ms. Loading succeeded with both decoders stopped, the output present and the clock ready. Neither interval establishes a boot-time bound. [Idle trial and ordering evidence](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/b2b9d379943688b169f86e29e2ef2e850ab4d208/C5-core-offline/supervisor/IDLE-STARTUP.md)

## Loading options

| Approach | Evidence and trade-off | Disposition |
|---|---|---|
| Manual RAM load after startup | A diagnostic can check the precise build and audio objects, then an independent guard owns the resident driver. The driver handles later format changes. | Working reference for tests. Requires an external start. |
| Installed webOS app, manual enable switch | An app could report compatibility, enable a bounded session and restore the single owned model value. A foreground app alone cannot cover playback before launch. | Useful future control and uninstall interface. |
| Developer or Homebrew startup script | Convenient for starting a resident supervisor once the system is usable. Existing startup markers arrive too late to assure the first codec request. | Candidate for late recovery and ordinary operation. |
| systemd service before the HDMI services | The full supervisor asks those services for the model, route and receiver. Ordering them after this same supervisor produced a dependency cycle in both verifiers. | Reject this ordering for the current supervisor. |
| Split systemd startup | A small early job checks the firmware and audio hardware and completes driver preparation. The later Rust supervisor queries LG and manages routing. Both systemd verifiers accepted an inert model of this order. | Promising if a reversible entry in the initial boot transaction and independent recovery can be proven. No such installation has been tested. |
| Start after the kernel audio driver, firmware helper or device event | These can signal availability. They cannot alone prove that the restored audio objects are ready. The recorded udev startup was already later than HDMI integration. | Use as readiness evidence with bounded checks. Do not delay normal LG startup indefinitely. |
| Include the load in snapshot preparation or a resume hook | A restored snapshot can precede ordinary launch logic. Driver state, DSP state and receiver capabilities may have changed while asleep. | The driver survived [short active standby](#what-happens-on-wake) with Quick Start+ off and on. Deep suspend, snapshot restoration and cold startup with the driver remain separate questions. |
| Modify the boot image, initial filesystem, kernel or LG audio module | The driver could be present before user space. A mistake could prevent the TV reaching a usable recovery service. Firmware updates also change the code we depend on. | Excluded from this design. |
| Move the native implementation from a DTS-capable generation | A native audio path could avoid this startup dependency. No matching set of donor components with demonstrated C5 compatibility has been established. A different kernel, DSP and service stack make a binary transplant hazardous. | Reference material for behavior only. |
| Kernel trampoline or first-codec callback that requests a module | Something must install the trigger earlier. Loading synchronously while LG is handling an audio request can introduce waits and lock dependencies. Deferred work may miss that request. | No demonstrated advantage over preparing the resident driver once. |
| User-space listener that loads on the first DTS signal | The listener waits through ordinary playback and verifies LG's first failed request. The same module stays available for subsequent DTS streams. | [Tested in RAM on eARC](#first-stream-listener-in-ram). An installed service still has to arm the listener at startup. |
| Resident module with one recovery check | Verify whether an incoming DTS stream was already rejected. Recover only that stream. Leave healthy streams and later codec switches to LG. | [Local retry worked](#can-the-tv-make-the-decision-on-its-own) for core and a DTS-HD MA film. Boot and resume remain open. |

## How the source learns about DTS

These choices affect what the source sends, independently of when the module loads.

| Strategy | What we learned |
|---|---|
| Boot with stock `TrueHD`, announce DTS after readiness | Reduces exposure before the module is ready. A player may retain its original PCM selection until the track is reopened. |
| Save `TrueHD+dts` and prepare the driver early | The completed setting survived a controlled restart and a power interruption. Neither trial tested the driver at boot or interruption during a flash write. LG can initially present a previous profile in either direction. |
| Ask LG for a volatile value, shadow the file in RAM or mount an overlay | The tested volatile setting left the effective value at `TrueHD`. A file overlay does not update a service's cached copy and could hide unrelated writes or be replaced by a rename. No shadow database is deployed. |
| Use LG's normal profile generation | The bounded RAM trial carried both formats using LG's generated profiles. It cannot guarantee the first offer during boot. The receiver, selected port and current output still matter. |
| Publish an edited audio block per HDMI input | Tested for specific dynamic profiles. Avoids a global HDMI service restart. A new offer can cause that source to renegotiate. A duplicate offer may do nothing. |
| Modify LG's generator or replace a stock table in memory | Offline work checked proposed profiles and receiver limits. A previous offer can already exist in hardware or cached controller state. A single fixed DTS-HD table would mishandle ARC, Optical and some receivers. |
| Delay hot-plug or withhold the first offer until ready | Could force the first read to wait if a sufficiently early control point exists. This can delay video or leave a source without a display after a failure. No verified early control point exists on this build. |

[HDMI capabilities](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/HDMI-and-EDID) · [Configuration and boot](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Configuration-and-boot) · [First EDID analysis](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/5234211d328820b6371b95b87d167ba4a3919cb9/C5-core-offline/supervisor/FIRST_EDID.md)

## If the first request was missed

Restarting `extinput-integration` can make LG rebuild more than the decoder. Doing it at every power-on would disrupt ordinary viewing even if the source never sends DTS. Waiting until the first DTS title would move that disruption into playback. Repeating it on stream changes risks interruptions during seeking, menus and track changes. The project has also observed loss of other HDMI audio during earlier service and profile experiments. Those observations do not isolate a single cause.

The controller's ordinary `changeCodec` action targets its audio decoder. The installed service declarations expose no confirmed external entry for that action. A raw Start can be skipped by a stale service state or refused because the kernel cleared its codec selection. In the [offline decoder experiment](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/f33693c5f63951108e489733a41c6ee59461dcb5/C5-core-offline/supervisor/DECODER-RETRY.md), selecting the codec and starting the decoder succeeded in 16 of 16 combinations but restored compressed bypass in zero. Evaluating the output **after** the decoder started restored bypass in all 16. Reversing that order failed.

A source restart, input reselection, audio-format transition or a per-port renegotiation can produce another event. These are useful controls during diagnosis. A test that reopens the source cannot demonstrate recovery of the original uninterrupted stream.

### Hardware evidence

The [standalone trial](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial) established playback with the driver already present. This trial deliberately reversed the order. We selected HDMI 3, established stock PCM and temporarily set the effective LG model to `TrueHD+dts`. The stock EDID on the selected input remained unchanged and still omitted DTS. A controlled source supplied each verified silent stream anyway. This let us isolate a rejected codec request from the question of which format a player would normally choose.

For each format the C5 first rejected the codec and failed to start decoder 0. The controlled source kept the same process and continued writing the same stream through the entire recovery. The test checked 19 source samples and obtained six fresh progress confirmations per format. The TV also required the correct HDMI clock and signal, the same decoder and service identities, a known receiver, the same output and a recent matching rejection.

```mermaid
sequenceDiagram
    participant S as HDMI source
    participant L as LG HDMI service
    participant A as Audio decoder
    participant R as Rust test guard
    participant E as eARC output
    S->>L: Continuous DTS or DTS-HD MA
    L->>A: Select codec and start
    A-->>L: Unsupported codec, start failed
    R->>R: Confirm rejected stream and load driver
    Note over A,E: Decoder still stopped, output still PCM
    R->>A: Select the same codec and start once
    A-->>R: Running but muted
    Note over A,E: No automatic bypass match in the observation window
    R->>E: Reapply the unchanged audio output selection once
    A->>E: DSP bypass of the compressed stream
    E-->>R: Matching non-PCM status and output callback
    S-->>R: Original stream still progressing
```

| Observation | DTS core | DTS-HD Master Audio |
|---|---|---|
| Rejected decoder request | 48 | 51 |
| 810 ms after driver readiness | Stopped and muted | Stopped and muted |
| 1.25 s after selecting and starting | Running, muted, PCM route | Running, muted, PCM route |
| After reevaluating the same output | DSP bypass `dts`, event 5 | DSP bypass `dts_hd_ma`, event 7 |
| eARC non-PCM carrier | 48 kHz, two transport channels | 192 kHz, eight transport channels |
| Rejection to eARC callback | 6.24 s | 6.45 s |
| Bypass match to eARC callback | 34.5 ms | 110.1 ms |

**Why the third step matters.** The DSP recognized the codec on its main audio path after Start. The output was still using PCM. Reapplying the current eARC selector let the output evaluate the now-running decoder. In both trials the DSP then reported the compressed bypass path, the decoder was unmuted and the TV reported Pass Through. The menu setting stayed the same. We issued no explicit unmute and did not toggle eARC.

The long intervals include the preliminary diagnostic, two deliberate observation periods and repeated source checks. The short intervals begin when bypass already matched. Neither interval is a prediction of normal startup time or a lip-sync measurement. Underflow counters rose by 12 for core and four for HD around the transition, then held steady through eight checks. Both streams retained the ambiguous decoder field `CurCodec=UNKNOWN`.

### Did the picture change?

**A viewer watched both recoveries and saw no flicker, blackout or pause during loading, audio recovery or unloading.** The first trial had the display blanked. We repeated it with one continuous 48 fps H.264 video showing a moving sailboat, a sweeping gold marker and a frame counter. On-screen labels identified each step. The deliberate switches into and out of HDMI 3 bracketed the test and were excluded from the observation.

An initial attempt stopped early when two source readings reported the same write count. The guard restored the original setting. The external controller then sampled more often within the same deadline and still required fresh progress before each action. The C5 software stayed the same.

During the completed repeat, the source rendered all 2,219 decoded frames in 46.24 seconds. Both formats reached the correct DSP bypass and eARC callback. All four HDMI profiles returned identical hashes, the HDMI service stayed up and no DSP reset occurred. This provides a viewer observation and a separate source-side check. Individual panel frames were not recorded. This visual trial used silent samples and a muted receiver.

[Moving picture test and timing](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/9af05f0862a79221bfd0a8984c3ed51bd0c57dbe/C5-core-offline/supervisor/DECODER-RETRY.md#moving-picture-repeat)

Each stream returned to PCM before the temporary driver was removed. An independent guard restored `TrueHD` after the second run. Both configuration databases and the saved EDID cache matched their original hashes. HDMI 3 had LG's full stock profile after selection, where an earlier idle capture showed the reduced stock profile. HDMI 1 returned to normal PCM. All six monitored services retained their process IDs and the DSP reset count remained zero.

[Hardware report and measurements](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/efe6f197e531fb0e2a3681af520547ce902ac270/C5-core-offline/supervisor/DECODER-RETRY.md) · [Guard and tests](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/efe6f197e531fb0e2a3681af520547ce902ac270/C5-core-offline/supervisor/src/device/driver/late.rs)

### When did the sound return?

**The listener heard both DTS core and DTS-HD MA in a separate audible repeat.** A continuous video displayed a number for each alternating rising or falling chirp, using the source's HDMI audio clock. The chirps were 256 ms apart. Each stream was already playing when the module loaded.

| Measurement | DTS core | DTS-HD MA |
|---|---:|---:|
| Initial rejection to C5 output callback, including intentional test waits | 6.91 s | 6.04 s |
| Bypass match to C5 output callback | 34.9 ms | 107.8 ms |
| First sound reported by the listener | Heard, timing unknown | Around tone 38 |

The HD output acknowledgment appeared at 6.24 s on the source clock. Tone 38 appeared from 9.51 to 9.78 s. Allowing for the C5's output callback, the listener's estimate suggests roughly three seconds from that callback to first sound. The clocks, panel and listening position were not measured together. The test cannot separate the contributions of the TV, the eARC adapter and the receiver.

An initial wait for sound is compatible with good lip sync once a stream is playing. This test measured startup behavior only. The diagnostic waits also make these numbers unsuitable as predictions of everyday boot time. [Audible trial and timing limits](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/c6ad855ea5e8a08cbb7e13526c28892eee63cf54/C5-core-offline/supervisor/DECODER-RETRY.md#audible-repeat)

### Can the TV make the decision on its own?

**Yes, for a recently rejected stream on the tested eARC route.** In the follow-up trial a fresh Rust process started after the first request had already failed. The process had no standard input. The external controller handled the player and made independent observations. The worker received no commands to select a decoder, retry a codec or approve a route.

```mermaid
sequenceDiagram
    participant P as HDMI player
    participant H as LG HDMI service
    participant R as Rust worker on C5
    participant D as Audio driver
    participant E as eARC
    P->>H: Begin continuous DTS or DTS-HD
    H->>D: Configure and start the decoder
    D-->>H: Unsupported codec, start failed
    Note over R: New process starts after rejection
    R->>R: Verify LG failure, port, clock, InfoFrames and stopped slot
    R->>D: Audit and load the driver
    R->>D: Select codec and start that same decoder once
    opt Still on the known PCM fallback
        R->>D: Reapply the unchanged eARC output selection once
    end
    D->>E: Compressed passthrough
    E-->>R: Verify status, rate and stable output
```

The TV matches a recent pair of decoder errors to the running HDMI process and the same task. The worker checks the active port, receiver capabilities, actual HDMI offer, audio clock, decoder ownership and mixer state. Both Audio and AVI InfoFrame counters must advance. A relock, changed source or conflicting decoder operation can cancel the attempt. InfoFrame activity alone cannot establish that the player is feeding valid audio samples.

| On the running C5 | DTS core | DTS-HD MA film | Film repeat |
|---|---:|---:|---:|
| HDMI input and decoder | 3, slot 0 | 1, slot 1 | 1, slot 1 |
| Rejection to worker start | 0.85 s | 1.06 s | 1.05 s |
| Rejection to eARC callback | 9.63 s | 9.76 s | 9.90 s |
| Final output reevaluation to callback | 34 ms | 107 ms | 106 ms |
| Stable observation after callback | 10.95 s | 10.86 s | 11.93 s |

The film player stayed in playback with an active DTS-HD track. Video presentation timestamps advanced. Each run produced one decoder start, one bypass match and one accepted status. The underflow counter stayed steady during the observation. These times include the module audit, safety checks and deliberate waits. They measure the C5 output callback. Audibility at the receiver was outside this measurement.

The lab stops the stream and unloads the module at the end. A first attempt at cleanup caught LG starting the decoder again about 250 ms after stopping it. The guard now checks for a stable idle interval before release. In another run the idle player left an anomalous PCM rate. A menu sound established normal 48 kHz PCM. The final trials verified the original `TrueHD` model, all four profiles, the configuration databases and cache. The driver and temporary processes were gone, with no DSP reset or restart of the six observed services.

[Standalone implementation](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/e781571c0118b6bfb38505de33e7daef63debb36/C5-core-offline/supervisor/src/device/driver/late/local.rs) · [Detailed tests and limitations](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/e781571c0118b6bfb38505de33e7daef63debb36/C5-core-offline/supervisor/DECODER-RETRY.md#standalone-recovery-on-a-running-tv)

### What happens on wake?

See [Standby and wake](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake) for the LG power log, source continuity, the difference between the service timestamp and the sampled state, and the cleanup repeat.

The C5 returned to DTS over eARC on its own in four short standby checks. Each test began with a running driver and a verified HDMI input. The source kept transmitting while the TV was in standby. A network wake request brought the TV back. The supervisor observed the existing driver and LG's new decoder start without issuing another audio command.

The later [automatic release and reload experiment](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Persistent-launcher#automatic-shutdown-and-wake) tested the alternative. The owner unloaded during Active Standby, then a new owner loaded on wake. A continuing stream recovered in both tested modes. The delay from LG's rejection includes time spent waiting for the TV to finish waking.

| Quick Start+ | DTS core | DTS-HD MA |
| --- | --- | --- |
| Off | Passed after 30.3 seconds in standby | Passed after 66.9 seconds in standby |
| On | Passed after 30.5 seconds in standby | Passed after 66.8 seconds in standby |

Both options produced LG's **Active Standby**. The same supervisor process, driver instance and HDMI services survived each cycle. The input clock advanced throughout. Each wake required fresh evidence of a matching decoder and eARC output, event 5 for core or event 7 for MA. The silent test signals do not establish audible wake latency.

The first longer MA run also exposed a teardown race. Two PCM route callbacks occurred near module removal. The kernel confirmed removal, but the original guard could not verify its expected message sequence. The revised test waits for the decoder and counters to settle together. The repeat passed the strict cleanup check. [Test procedure, timing and limitations](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/supervisor/STANDBY.md)

The kernel recorded zero suspend cycles during those short tests. In a [separate overnight control](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake#overnight-with-quick-start-off) with Quick Start+ off and stock audio, the C5 began a fresh session. An installed launcher must distinguish a surviving instance from a new boot before deciding whether to load the driver. The first-stream option would still need a listener to start in the new session.

## What this changes for standalone operation

The least disruptive candidate is a resident driver with one check when it becomes ready. This check would address an already missed request. It would leave ordinary playback transitions with LG. No repeated service restart is required by the tested sequence.

| State at readiness | Proposed behavior |
|---|---|
| No active audio, PCM or Dolby | Leave playback alone. A player may need to reopen the track if it chose another format. |
| DTS already routed correctly | Make no requests. |
| Same live DTS stream, fresh rejection, stopped decoder, verified eARC route | Try one guarded selection and start. Allow LG to route it first. Reevaluate the identical output once only if it remains in the recognized fallback state. |
| Signal lost, slot changed, user changed an output, unsupported receiver or ambiguous progress | Cancel. Avoid operating on the new stream or changing the user's selection. |

For a future installation, retaining `TrueHD+dts` while enabled would give LG the opportunity to advertise DTS before the driver loads. Explicit disable should restore the original owned setting. The RAM trials temporarily set the model through LG's flash-backed API and supplied a measured profile on one input. They did not prove the first EDID after cold startup or resume. A source that already selected PCM may stay on PCM.

Both processes need an initial observation of the failure before it is 14 seconds old. The revised launcher can finish checking that same stream up to 18 seconds after the failure. An actual cold start can still miss the first observation. A [one-use timing job](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Persistent-launcher#real-homebrew-job-timing) measured startup on stock settings. The first HDMI offer during boot or wake and late recovery over ARC or Optical still need separate validation. No automatic driver job remains installed.

### A possible app setting

A future management app could let the user choose when the service first loads the module. Both policies would keep the module resident for the rest of that boot, verify ownership on resume and respect the same disable and rollback controls. Neither policy is installed.

| Proposed choice | What the user would experience | What must run before the movie starts |
|---|---|---|
| At startup | The service can do its checks while the user is navigating menus. A source already playing DTS can still require the one-time retry. | A guarded background initializer waits for LG's audio objects. It must leave ordinary LG startup free to continue on failure. |
| On first DTS playback | Boots with no DTS content avoid a module load. The first encoded stream may begin in silence while the worker loads and restores the audio path. | An HDMI listener must be ready early enough to recognize the failed request. The source still needs an appropriate DTS offer. |

The earlier movie measurements of **9.76 and 9.90 seconds** used a new process and the original retry timing. The [resident test](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial#resident-playback-after-late-loading) measured **1.60 seconds** from the first DTS-HD input observation to confirmation with the driver already present. A later experiment repeated the same two silent clips in opposite orders to compare first and subsequent starts.

### First-stream listener in RAM

**The C5 recovered a first DTS core stream in 4.22 seconds and a first DTS-HD MA stream in 4.49 seconds.** Both results start at LG's rejection and end at the matching eARC output callback. The TV was already running. There was no HDMI service restart. No one listened for audible onset in these silent tests.

```mermaid
flowchart TD
    A[Verified HDMI and eARC session] --> B{When to load?}
    B -->|Power on| C[Wait for healthy audio objects]
    B -->|First stream| D[Read HDMI status with driver absent]
    D -->|PCM, Dolby or no clock| D
    D -->|DTS or DTS-HD| E{Fresh matching LG rejection?}
    C -->|Playback already started| E
    C -->|Ready before playback| F[Guarded load before first request]
    E -->|Yes| G[Audit and load, then retry audio once]
    E -->|Uncertain| H[Skip the retry and reassess]
    G --> I[Verify eARC and retain the driver]
    F --> I
    I --> J[Handle subsequent formats with the same driver]
```

The two hardware sessions used the same HDMI input and the same audio payload for each format. Each began with the module absent. Ordinary PCM preceded the first encoded stream. A second PCM interval separated the two encoded streams. Each confirmed format then ran for at least six seconds with advancing counters and no further underflow in the stable interval.

| What the TV measured | DTS core | DTS-HD MA |
|---|---:|---:|
| Earlier resident trials, from LG rejection | 8.86–9.12 s | 9.01–9.08 s |
| New listener, from LG rejection | **4.22 s** | **4.49 s** |
| New listener, from first sampled HDMI input | 4.25 s | 4.51 s |
| Already resident, from first sampled HDMI input | **1.53 s** | **1.68 s** |

The last two rows use the same starting event. A resident driver avoids the failed request entirely. These observations favor loading at power-on when minimizing initial silence matters. Choosing first-stream loading would keep the module out of the kernel during sessions that only use other formats. A real boot also has to establish the receiver, EDID and services. The resident row measures playback after readiness.

The listener observed the first rejection after 6.43 seconds in the core-first session and after 59.60 seconds in the MA-first session. The latter exceeded the earlier 52-second fixture limit. The current hardware fixture has a 96-second source deadline. The listener itself has a cancellation callback and a moving log window so it need not retain the entire boot history. A six-hour idle was exercised offline. An unattended day-long session remains open.

**When the service starts late**, it can share the same recovery logic. A fresh process launched 0.19 seconds after a rejected MA start produced verified output in 4.59 seconds from launch, or 4.78 seconds from rejection. This tests a missed request on a running TV. It leaves the true cold-boot order unmeasured.

**The largest savings came from scheduling.** Readiness acknowledgments and measured fallback state replaced blind delays. The supervisor checks actual packet movement while reading the route and checks both the receiver and the session from the same fresh observations. The independent owner still audits the image, reconstructs the stream identity and verifies driver registration. Compiler optimizations saved about 4 ms per full 2,249-decision replay with no consistent improvement to live read-only snapshots. The release keeps size optimization and overflow checks.

**A previously unseen stock behavior appeared on HDMI 4.** Changing the model regenerated the unselected empty input's profile. Two initial attempts stopped before loading. The offline EDID generator reproduced that change byte for byte. The fixture accepts the measured change only while HDMI 4 is disconnected and still verifies its original EDID on release. No profile was sent directly to that port. A connected source there still needs a separate test.

[Detailed timings, validation and compiler measurements](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/525b99b44a9a8b16db1146f1218b924e02770d45/C5-core-offline/supervisor/FIRST-STREAM.md) · [Rust listener](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/525b99b44a9a8b16db1146f1218b924e02770d45/C5-core-offline/supervisor/src/device/driver/late/local/first.rs)

## Recovery before taking a boot risk

* **One-use test permission.** Consume a single opt-in before attempting the early load. An interrupted first attempt should leave the next boot with the experiment disabled. Offline Rust tests cover the state transitions. This need not become a flash write on every ordinary boot.
* **Physical power key.** LG distinguishes local and remote power reasons. A local veto would need controlled cold-start and resume tests before relying on it.
* **USB marker.** In the observed boot, USB hub discovery and physical device management followed HDMI startup. No storage drive was attached. A later disable marker could block rearming, but an early guard must work without USB.
* **Homebrew failsafe, SSH or app.** These can help only once their dependencies are alive. They cannot protect against a failure that occurs before they start. A timer can recover from a dead controller while the kernel still runs. It cannot fix a frozen kernel.
* **Model rollback.** Any eventual disable flow should restore only a value the project owns and preserve unrelated configuration. A one-use module permission by itself cannot undo an earlier flash-backed setting.

[Recovery design and timing](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/e960fd5d392914b841b2a63c8749f127871844b0/C5-core-offline/supervisor/BOOT_TRIAL.md) · [Supervision and recovery](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Supervisor-and-recovery)
