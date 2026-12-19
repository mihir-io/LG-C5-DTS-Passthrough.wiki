# When can the C5 load DTS support?

There are two races at power on. **The source chooses its audio format from the HDMI capabilities it reads. LG then tries to start a decoder for the signal it receives.** Winning either race alone can still leave a movie playing in stereo or with no sound.

This page tracks the options considered for the OLED77C5PUA on firmware 33.31.69. It separates observations on a running set, offline results and designs that have never run at boot. No automatic boot loader has been installed.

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
| Include the load in snapshot preparation or a resume hook | A restored snapshot can precede ordinary launch logic. Driver state, DSP state and receiver capabilities may have changed while asleep. | Unproven. Check cold boot, standby, Quick Start and full power loss separately. Never assume a previous instance survived. |
| Modify the boot image, initial filesystem, kernel or LG audio module | The driver could be present before user space. A mistake could prevent the TV reaching a usable recovery service. Firmware updates also change the code we depend on. | Excluded from this design. |
| Move the native implementation from a DTS-capable generation | A native audio path could avoid this startup dependency. No matching set of donor components with demonstrated C5 compatibility has been established. A different kernel, DSP and service stack make a binary transplant hazardous. | Reference material for behavior only. |
| Kernel trampoline or first-codec callback that requests a module | Something must install the trigger earlier. Loading synchronously while LG is handling an audio request can introduce waits and lock dependencies. Deferred work may miss that request. | No demonstrated advantage over preparing the resident driver once. |
| User-space listener that loads on the first DTS signal | Avoids a driver load in sessions with no DTS. A listener sees the event after arrival. LG can reject the first request and suppress duplicate codec messages. | Needs explicit recovery. A listener does not solve the missed request by itself. |
| Resident module with one recovery check after loading | Verify whether an incoming DTS stream was already rejected. Recover only that stream. Leave healthy streams and later codec switches to LG. | Current investigation. See the hardware section below. |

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

A narrower recovery would keep the video, HDMI connection and EDID in place. The controller's ordinary `changeCodec` action targets its audio decoder. The installed service declarations expose no confirmed external entry for that action. A raw Start can be skipped by a stale service state or refused because the kernel cleared its codec selection. The offline replay recovered with selection, start and a later output evaluation. [Offline decoder experiment](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/f33693c5f63951108e489733a41c6ee59461dcb5/C5-core-offline/supervisor/DECODER-RETRY.md)

A source restart, input reselection, audio-format transition or a per-port renegotiation can produce another event. These are useful controls during diagnosis. A test that reopens the source cannot demonstrate recovery of the original uninterrupted stream.

### Hardware evidence

The [standalone trial](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial) established playback with the driver already present. The separate late-loading experiment requires a recorded rejection, the same source process still advancing, an unchanged HDMI service, a verified output and a return to ordinary PCM. A decoder flag or codec badge by itself is insufficient.

## Recovery before taking a boot risk

* **One-use test permission.** Consume a single opt-in before attempting the early load. An interrupted first attempt should leave the next boot with the experiment disabled. Offline Rust tests cover the state transitions. This need not become a flash write on every ordinary boot.
* **Physical power key.** LG distinguishes local and remote power reasons. A local veto would need controlled cold-start and resume tests before relying on it.
* **USB marker.** In the observed boot, USB hub discovery and physical device management followed HDMI startup. No storage drive was attached. A later disable marker could block rearming, but an early guard must work without USB.
* **Homebrew failsafe, SSH or app.** These can help only once their dependencies are alive. They cannot protect against a failure that occurs before they start. A timer can recover from a dead controller while the kernel still runs. It cannot fix a frozen kernel.
* **Model rollback.** Any eventual disable flow should restore only a value the project owns and preserve unrelated configuration. A one-use module permission by itself cannot undo an earlier flash-backed setting.

[Recovery design and timing](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/e960fd5d392914b841b2a63c8749f127871844b0/C5-core-offline/supervisor/BOOT_TRIAL.md) · [Supervision and recovery](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Supervisor-and-recovery)
