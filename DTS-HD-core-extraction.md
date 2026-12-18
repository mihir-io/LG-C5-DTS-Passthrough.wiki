# Can the C5 recover core from a DTS-HD MA stream?

**The embedded core can be recovered in software for the tested material. Automatic recovery inside the C5's live HDMI path remains unproven.** Optical showed no conversion in the isolated comparison. Direct ARC was analyzed offline with HD input. We did not forward an unrestricted HD stream to a legacy ARC endpoint.

There are three distinct engineering problems.

1. **Find** the embedded core in the input payload, when one exists.
2. **Repack** it as a valid lower-rate burst with its own header, length, padding and timing.
3. **Deliver** those new bursts to the selected transmitter with the corresponding output state. A parser that returns a shorter length solves only part of step 1.

## Hold the program constant and change the wrapper

The paired experiment began with 96 silent MA bursts. Each contained 2,012 bytes of core and 80 bytes of extensions. Extracting all cores yielded 193,152 bytes, identical to the reference core filter. The control sent those exact frames as DTS core. The comparison sent the original 2,092-byte MA frames.

Both trials used the same HDMI input and the same broad test profile. The Optical output remained open, but its light was disabled and checked repeatedly. ARC and eARC were inactive. This let us examine internal routing without sending an experimental high-rate signal downstream.

![A matched 2,012-byte core passes the optical decision when sent separately. The 2,092-byte full MA input yields no matching event.](https://raw.githubusercontent.com/wiki/mihir-io/LG-C5-DTS-Passthrough/figures/optical.png)

| Measurement | Core sent separately | Original MA stream |
|---|---|---|
| Continuous input lock | 3.679 s at 48 kHz | 3.644 s at 192 kHz |
| HDMI processor | Type 11, 2,012 bytes per frame | Type 17, HBR, 2,092 bytes per frame |
| Sampled elementary stream counters | +32 frames, +64,384 bytes | +96 frames, +200,832 bytes |
| Transmitter state | Passthrough, accepted event 5 on output 2 and 48 kHz callback | PCM mode reported during lock, no new acceptance or format event |

These counters support the conclusion that the measured parser branch still saw the whole MA payload. Its counters can stop while the separate bypass branch continues. The light was off. There is no evidence here of audible PCM, optical cable contents or a receiver lock.

## Would allowing the mixer request be enough?

Several offline experiments tested progressively lower layers. Each controls a different variable.

| Experiment | Result | What it rules out |
|---|---|---|
| Replay the audio library with different receiver capabilities | Both DTS and MA selected Optical mixer codec 4. Direct ARC with the observed limited list chose PCM. A synthetic DTS-only sink changed the requested codec. | A selected label alone cannot prove a transformed stream. |
| 32 stock control cases | Stock output controls rejected the DTS request before routing. Matched PCM requests succeeded. | Even a valid-looking upper-layer choice can stop in the driver. |
| 48 route and event combinations | An HD slot could not confirm a core event. Optical excluded HD. HDMI return used a shared mask across ARC and eARC. | A core status cannot safely be relabeled onto an active HD decoder. |
| 64 paired routing comparisons | Allowing the DTS value through the modeled request left it in the descriptor. The next conversion step treated it as unsupported and chose PCM. Routing arguments, connections and DSP property writes matched the paired PCM case. | Lifting the first restriction did not select an extractor in the tested code. |
| 16 additional bypass pairs | The observed difference after startup was the input data-drop choice. The MA codec, HBR mode and 192 kHz rate remained. | Selecting bypass did not establish conversion to 48 kHz core. |

No alternative mixer request was sent to the live TV in this series. The emulator executed saved selection and routing code with substitutes for hardware and external dependencies. A separate classification comparison covered 21 synthetic input tags and both mix choices. Known Dolby and AAC combinations produced positive controls. The DTS request classified like PCM.

## The bypass branch explains the limitation

The saved DSP graph put the parsed stream on output 0 and the pre-parser carrier queue on output 1. The bypass module forwarded its input buffer. A reformat flag was the same for the core and MA samples. The corresponding handler could skip reformatting, and neither of the two inspected registries contained a DTS handler.

A limited replay of the actual frame-size logic found the core length correctly. With an extension it then added that extension and returned the full frame length. Across 3,000 paired frames the internal boundary was usable, yet the function's final count still represented the complete frame. A shorter return from that function would leave the separately queued carrier untouched.

The possible raw capture branch on DSP output 2 had no observed traffic. The saved driver built links for 0 and 1. Nine sound-output capture choices led to two mixer, two decoder and five output choices. None selected the raw HDMI processor branch. The presence of six capture devices in the live inventory is therefore insufficient evidence of a raw bitstream interface.

## What the offline converter actually does

![A 2,092-byte MA frame contains a 2,012-byte core and 80 extension bytes. Repacking changes a 32,768-byte input period into a 2,048-byte core burst.](https://raw.githubusercontent.com/wiki/mihir-io/LG-C5-DTS-Passthrough/figures/packets.png)

The [Rust reference example](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/examples/hdmi_core.rs) starts on a burst boundary. The default case models a 32,768-byte DTS type IV, subtype 4 period with big-endian 16-bit words. An alternate mode models a 65,536-byte period of 32-bit slots using the observed reorder sequence. That slot layout is synthesized. It has not been captured from the raw branch.

The example checks the wrapper and length fields, padding, a supported core header, duration, a bounded four-byte-aligned size, extension boundary, short extension header CRC and synchronized XLL prefix. It supports a deliberately narrow 48 kHz, 512-sample profile.

A successful conversion copies the core unchanged into a fresh 2,048-byte type I burst. The length field counts bits and the remaining period is zero-filled. Both periods represent **512 ÷ 48,000 ≈ 10.67 ms**. This is a framing interval, not measured lip-sync latency. A real-time implementation must account for buffering and discontinuities.

### Offline validation

- Two 16-second generated 5.1 clips yielded **3,000 correctly recovered cores** of 1,024 or 2,012 bytes. One clip exercised 34 complete frame sizes from 2,092 to 3,472 bytes.
- Eight independent core-bearing XLL samples contributed 48 frames. All matched reference bursts. Source material included 5.1, 6.1 and 7.1 presentations.
- All three separately wrapped access units from an extension-only sample were rejected. A lossless stream without an embedded core cannot provide one by simple copying.
- Repacked data matched the independent muxer after 16-bit word ordering was reconciled. Decoded PCM matched the **original cores**. The lossless extension and any extra presentation information are outside that comparison.

The example also exercised truncated input, split reads, header damage, bad padding, unused slot bits and independent restarts. It cannot resynchronize an arbitrary stream or validate every surround representation. Passing one burst does not validate a later burst.

## What would change the conclusion?

A convincing result needs a real packet observation before and after conversion, a new core-rate carrier on the correct transmitter, a fresh event 5 tied to the correct stream, stable output and downstream confirmation. It also needs a defined response to coreless audio, loss of clock, seeking, format changes and switches away from the route. The current [ARC and Optical policy](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/ARC-and-Optical) avoids that dependency by asking the source for core.

**Evidence** · [Packet research](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/PACKETS.md) · [Matched tests and mixer replays](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/VALIDATION.md) · [Isolated diagnostic](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/optical/dark.rs) · [DSP graph](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Driver-and-DSP)
