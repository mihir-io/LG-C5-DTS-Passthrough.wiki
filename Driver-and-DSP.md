# From a live HDMI clock to an encoded output

A successful DTS route on this C5 required four things to agree. LG had to admit the decoder request, start the HDMI processor, connect the compressed output and accept the DSP's format event. Changing just the advertised capabilities solved none of the last three.

## Follow the stock rejection

In the first diagnostic the player offered the same prepared bursts twice. Its original audio selection produced PCM at the TV. Enabling a direct DTS track at the source changed the transmitter to DTS. Both trials used an EDID with DTS present. A separate stock AC-3 control verified the ordinary path.

| Observation on the same input | Stock driver receiving DTS | Stock AC-3 control |
|---|---|---|
| HDMI reception | DTS, 48 kHz | AC-3, 48 kHz |
| Active candidate | ADEC1 on `HDMI_PORT3` | Same slot and port |
| Decoder result | Unsupported codec 48, no codec set for start | Running, six source channels |
| HDMI processor | Stopped, data drop asserted | Running with compressed input advancing |
| Input byte counter | Zero during the established interval | 551,936 to 11,790,336 in the sampled interval |
| Mixer branch into output 3 | `mixer_0_out0` | `mixer_0_out100` |
| Output evidence | PCM mode and no confirmed DTS callback | Pass-Through and a fresh AC-3 callback |

In the rejected case the HDMI change was logged at 5157.3903 seconds of TV uptime. The refusal in `alsa_decoder_codec` and the failed `alsa_decoder_start` appeared at 5157.3909. Eight subsequent observations agreed on the stopped and muted state. The source finished 750 bursts, yet the TV continued showing a DTS label after playback. Counting labeled samples would have exaggerated the time spent carrying data.

Offline replay of the saved kernel identified a support decision for decoder IDs 48 through 53. The project exercised core 48 and HD 51. Replaying the same decision with TrueHD left the tested calls, properties and return values unchanged. The comparison isolates admission. It cannot reproduce physical HDMI negotiation.

## A decoder container can be part of bypass

The logical driver graph seen in the compressed route is

`HDMI input → decoder container → renderer → mixer → output controller`

LG's compressed connections use port numbers displayed with a `100` suffix, corresponding to `0x100` in the tested routing code. The output sink takes input 0. One observed sequence included `renderer_0_out100 → mixer_0_in100` and `mixer_0_out100 → output_3_in0`. A gain-to-bypass connection existed in the renderer branch.

Two observations prevent a misleading interpretation of this graph.

- Some PCM captures also contained these connections. A link can exist while a different format travels through it.
- An ADEC slot can be open and running while its own output field reports PCM or its codec name is unknown. The stock AC-3 control and the HDMI badge comparison both showed versions of this problem.

The driver-level graph expresses ownership and routing. The DSP's internal graph answers a different question, namely which buffer is actually forwarded.

![The DSP HDMI feed splits into parser output 0, encoded carrier output 1 and optional capture output 2.](https://raw.githubusercontent.com/wiki/mihir-io/LG-C5-DTS-Passthrough/figures/dsp.png)

### The HDMI processor in more detail

| DSP branch | Finding | Implication |
|---|---|---|
| Output 0 | The parser reads the core length and adds an extension length where present. The saved graph sends this branch toward the decoder. | A parser can recognize a core boundary and still return the entire HD frame. |
| Output 1 | The feed routine queues reordered carrier data before the parser runs. The saved graph connects it to the bypass queue. | A change in the parser's return value alone would miss the encoded data. |
| Output 2 | A conditional branch can supply an input buffer before reordering. Its counter appeared as `capture_count`. | It had no connection and zero counts in both isolated captures. No raw capture was obtained. |

These branch numbers are local to the HDMI processor. **DSP output 2 is unrelated to the Optical transmitter's output type 2.** See [the matched-packet comparison](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/DTS-HD-core-extraction).

## What the temporary C module contributes

The high-level sequence below describes the C5-specific policy. It was validated against one software build. No addresses or firmware images are required to understand the decision.

1. **Compatibility and admission.** The supervisor checks the measured software and driver scope. The temporary module audits the LG audio routines and records ownership of its change to the DTS support decision. This decision is global during the trial. The downstream checks narrow where the experiment will act.
2. **Input handling.** The route needs a live HDMI processor with the correct codec and ES or HBR mode. Input drop, output drop, start and mute are independent state. A matching codec alone cannot prove the DSP is consuming audio.
3. **Output selection.** During `_set_output` handling the module matches a tested decoder slot, open and started flags, codec and single output mask. For a matching compressed stream the route selects the existing encoded branch. It does not software-decode the soundtrack.
4. **Mute behavior.** A targeted input-mute decision can keep a qualifying HDMI bypass path from remaining muted. Receiver mute and the TV's output mute are independent controls.
5. **Status handling.** The output status logic correlates the DSP event with the correct endpoint and running decoder. The HD status and name handling account for values outside LG's stock accepted range. This does not teach the HDMI application how to label the codec.

### How it distinguishes outputs

| Route | Mixer mask | Output type | Qualifying ADEC and event |
|---|---|---:|---|
| HDMI return, core | `0x20` | 3 | Codec 48 with event 5 |
| HDMI return, HD | `0x20` | 3 | Codec 51 with event 7, subject to confirmed capable eARC in the controller |
| Optical | `0x02` | 2 | Codec 48 with event 5, only on the previously matched slot |
| Other or compound outputs | Outside these two cases | Varies | No automatic qualification by these rules |

The resident C policy stores the slot and transport together. A later Optical event cannot reuse a match for HDMI return or vice versa. Losing the match retires the old route. The HDMI return handler has a provision for an early status before the first match. Optical requires the explicit match. Both must still satisfy the outer checks before a trial is credited.

The shared HDMI mask is an important limit. The kernel match alone cannot guarantee that an HD stream is headed to eARC. The direct ARC trials constrained the source to core and checked physical mode separately.

## How the first successful event was identified

The saved DSP1 firmware predicted event 5 for DTS. The kernel's stock comparison stopped at 4. On the first live core pass the C5 accepted event 5 from the active slot for output 3. The hardware interface requested non-PCM at 48 kHz about **0.786 ms** later. Event 0 followed the decoder stop, and the output returned to PCM about **759.7 ms** after the non-PCM request.

That short interval was enough to establish the event mapping. A later, longer run was needed to establish [receiver lock and listening](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/eARC).

## Which decisions were checked in Rust?

An [offline comparison](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/resident/hybrid/README.md) ran six calculations against their C equivalents. They select a slot and output route, match status events, check unmute and start eligibility, and decide which input properties to preserve. Each architecture ran the same 4,836,531 input cases. Native x86-64 and emulated AArch64 both produced zero differences. This is one matrix repeated across architectures. It does not represent millions of independent streams.

The [module audit](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/984e34eb4e03571957156f38803c22a1ac5d42fe/C5-core-offline/resident/hybrid/AUDIT.md) separates those calculations from live state. The caller still owns the timing and lifetime of a decoder, the coherence of the sampled state and any action taken after a decision. A slot can be reused. A correct decision on a stale snapshot can affect the wrong stream. Instrumentation on the host covered user-space harnesses. It cannot check a running TV kernel or prove that a callback has finished during unload. The live trials retained the tested C module.

## Why an apparently successful write can fail

In isolated replay the eARC control returned success even when the harness failed each of four modeled connections in turn. A separate test produced a changed mixer cache despite a failed DSP send. A started flag also survived a missing decoder identifier. The test doubles supplied DSP replies and connection outcomes. These experiments identify limits of the return values, rather than a measured frequency of real hardware failure.

On a live system, correlate slot identity, current input, status event, physical output and stable counters in a fresh interval. Revalidate after every source or output change.

**Source** · [Resident C rules](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/resident/c5_output.h) · [Integration changes](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/resident/driver.patch) · [C policy tests](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/resident/rules_test.c) · [Rust driver checks](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/driver.rs) · [Output verifier](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/output.rs)
