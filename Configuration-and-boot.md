# Configuration, persistence and boot behavior

The driver ran from a temporary filesystem. **The effective model change used in the successful playback tests was flash-backed.** Its normal restoration was deliberate. Removing a temporary executable does not restore an LG setting, and restoring the setting does not necessarily change an EDID that has already been published.

## What the model key controls

The stock value observed for `tv.model.edidType` was `TrueHD`. The test value was `TrueHD+dts`. On this build the ARC capability code checks for the lowercase DTS token. The value influences LG's own profile generation and the tested playback setup. It does not by itself change the kernel's DTS codec decision.

The factory override file on this C5 was `/var/preferences/configd_factory_db.json` on ext4. The measured file included the model key and its membership in LG's `usrDefined` list. It is distinct from the main database. On this set the change added four bytes. Other sets, and this same set after other changes, may contain unrelated keys.

The guarded request changed a single LG setting through the service. The trial checked the effective readback, the expected file change and the unchanged main database. When the override was removed the original 164-byte factory file and digest returned in the measured boot tests.

## Why the obvious RAM overlay was insufficient

The saved `configd` matched the running service executable. Replaying selected service routines with synthetic storage and JSON operations identified different paths for reads, startup and saves.

| Operation | Evidence from the service analysis |
|---|---|
| Startup with valid caches | Loads main, permissions and factory state, then combines the active data. A separate path can flush queued factory changes. |
| `getConfigs` | Reads the in-memory unified database. Swapping the backing file does not inherently replace this object. |
| `reloadConfigs` | The callback reported reload completion. No factory file read was found in that callback. |
| Update after startup | Combines main, volatile and then factory data. The factory value for this key can take precedence over a volatile one. |
| Reconfiguration | Clears volatile state and reapplies the cached factory layer. |
| Factory write failure | In replay the dirty flag survived a failed flush. The upper layer could continue to update the unified view, with another flush later. |

A separate volatile request left the effective model at `TrueHD` in all four samples. The observed merge order provides a plausible explanation. A temporary file placed over the original would still need to be visible when the manager actually reads it. A changed getter value cannot prove that the write stayed off flash.

### Filesystem experiments

These tests used disposable synthetic files in a private mount namespace. They never mounted over a live configuration path. The same overall results appeared in a development environment and on the C5.

| Case | What the existing-file save did | Why it matters |
|---|---|---|
| Ordinary file | Created a temporary sibling and replaced the original. | The save uses replacement semantics. |
| Bind mount of one file | Existing open handles saw the original. New opens saw the RAM copy. Renaming the temporary sibling over the mounted target failed with a busy error. | A new reader's view changed, but a safe writable replacement was not obtained. The sibling was still created in the original parent. |
| Bind mount of the directory | Model and unrelated preferences both saved into the temporary tree. | Both changes disappeared from the normal path after unmount. |
| Overlay filesystem with RAM upper layer | The prefilled model and an initially unrelated lower file both acquired temporary versions. | Unrelated legitimate writes could vanish along with the experiment. |

A delayed copy-back process creates a further problem. A second legitimate update can arrive between copying and saving. Restoring an old complete database could then undo a newer preference. The project's offline model tests cover synthetic merge conflicts, additions, deletions and preserving unrelated values. There is no live translation layer offering atomicity or crash consistency.

## The two startup experiments

![Software restart and physical power interruption plotted from boot to first read, LG boot completion and restoration of the stock value.](https://raw.githubusercontent.com/wiki/mihir-io/LG-C5-DTS-Passthrough/figures/boot.png)

Only the model setting was active. **No custom driver, custom startup script, supervisor or badge overlay was loaded during either boot.** The test verified the saved file and completed the flush before interruption. There was no intentional interruption during a write.

| Time from the C5 boot clock | Software restart | Power interruption after completed save |
|---|---:|---:|
| System startup finished | 23.71 s | 23.18 s |
| First model read after reconnection | 32.79 s | 33.04 s |
| Model in memory and on disk | `TrueHD+dts` | `TrueHD+dts` |
| LG normal boot milestone | 35.70 s | 34.42 s |
| Last observed with override active | 33.08 s | 53.19 s |
| Original value verified | 34.29 s | 54.38 s |

In the software restart trial the model was restored before the final LG milestone. The second trial kept it enabled beyond that point. The C5 reached normal operation, recognized the input and reported working unmuted 48 kHz stereo PCM over eARC. The system boot identifier repeated across the physical interruption, so uptime, startup messages and the actual disconnect supplied stronger evidence of a new boot.

Six services were active with zero automatic restarts in the recorded checks. They were `configd`, `audiod`, `audiooutputd`, `eim`, `extinput-integration` and `arccontroller`.

### An important surprise after rollback

After the power interruption, driver readback showed LG had generated both DTS descriptors on **all four sockets**, with no custom driver loaded. No DTS track was sent during either boot test. This establishes the advertising effect and nothing about successful audio admission at boot.

After restoring `TrueHD`, HDMI 1 and 2 continued offering both formats for at least 118 seconds in one test and 124 seconds in the other. Stock restarts and selection of the inactive input recovered the original profiles. Later [standalone experiments](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standalone-trial) used a guarded eARC refresh and targeted selection to clear the corresponding stale profiles without restarting the HDMI services.

## How early could a recovery process run?

One startup history showed `configd` beginning at about 2.37 s, audio output at 3.00 s, external inputs at 12.22 s, network management at 14.40 s and the remote-login process handling the observation at 29.13 s. These are process observations. Storage readiness and the actual file read can occur later.

Audio output, video output and device reset had direct configuration-service dependencies. The network and bus had no equivalent direct requirement in that check. That does not guarantee working network recovery in a failed boot. The installed Homebrew Channel's own failsafe could skip normal startup scripts. It offered no automatic restoration of this LG key. An add-on that starts later cannot recover a failure that prevents its own startup.

## Resume and fresh startup are separate cases

The [overnight control](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake#overnight-with-quick-start-off) used stock audio and Quick Start+ off. After about six hours, the remote produced a fresh startup. The TV reported `Init` to `Active` and normal boot completion. Both the idle test process and its RAM marker were gone. The previous session's configuration survived. A working boot launcher remains necessary for unattended operation after this kind of wake.

On this C5, a normal standby request followed by network wake after roughly 30 to 67 seconds preserved the running audio supervisor and driver with either Quick Start+ setting. The power service reported Active Standby and the kernel suspend counters did not advance. LG started the decoder again for the continuing HDMI source. [Standby evidence and timing](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Standby-and-wake)

For a future installation, first identify what survived. A process can outlive its original decoder binding. A saved model value can outlive the driver. A new boot can reuse a boot identifier. Combine uptime, process start time, module identity, service generations and the current receiver state before deciding whether to load, wait or observe recovery. Reuse a verified working path. If the driver is missing, check whether the source is already sending a recently rejected DTS stream. [Loading choices](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Loading-options)

## Proposed permanent behavior

| Condition | Proposed action |
|---|---|
| Enabled and healthy, expected model already present | Leave the setting alone. Check actual route and profiles before declaring readiness. |
| Enabled, stock model, verified compatible build | Apply the one owned setting only if needed. Check the service and storage readbacks. |
| Disabled, incompatible update or driver unavailable | Keep the experimental path inactive. If ownership is known, withdraw the advertisement and verify the original model and port state. |
| Credible interrupted startup | Enter a recovery hold and avoid an automatic retry loop. Restore only an owned value when the service is available. |
| Unknown value or concurrent change | Preserve the user's current configuration and report the conflict. |

This table is a design proposal. A local disable control, independent failure handling and a complete installed boot sequence have not been proven. Two successful starts with a completed setting cannot establish zero risk across firmware versions, uncontrolled failures or interrupted storage operations.

**Evidence** · [Configuration analysis](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/CONFIGURATION.md) · [Boot observations and proposed recovery](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/BOOT_RECOVERY.md) · [Model tests](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/tests/model_views.rs) · [Recovery tests](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/tests/model_views/recovery.rs)
