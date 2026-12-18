# Stock Dolby behavior as a control

Why spend time on Dolby in a DTS project? A format that already works lets us test the input, the selected output, receiver lock and the measurement method without depending on the experimental DTS route. It also tests a tempting assumption that the TV always forwards exactly what its HDMI input advertises.

## Control 1 · Does TV output mute preserve a recognizable bitstream?

A known AC-3 stream was sent with the TV output muted. All 500 source packets were written, with no source underrun. The C5 requested non-PCM for 15.595 seconds. All 757 mute observations agreed that the output was muted. The receiver showed no decoder and then PCM.

A later timed AC-3 video ran with the TV output unmuted. All 48 passive observations reported mute off. The receiver held Dolby Digital through the timed section. The unmuted DTS control then held DTS.

The player and monitoring method also changed. This comparison establishes that the muted setup was an unreliable test of receiver lock. Isolating just the physical effect of that mute would require matching all other variables.

## Control 2 · Can HDMI accept TrueHD when Optical is selected?

**Yes, in the tested stock configuration.** A source on HDMI 3 read the same Optical EDID as the TV driver, with digest prefix `08cd84dc0e43`. Its audio block was `2c 095707 150750 570701 670407`. The last descriptor appeared to the source as MLP, eight channels at 48 kHz.

Direct ARC had a different stock list, `26 095707 150750`. Treating the two outputs as having a common “low-bandwidth EDID” would have predicted the wrong result for Optical.

The Optical experiment used the unmodified `TrueHD` model, Pass Through, no custom driver, no model override and no EDID editor. The HDMI source and output measurement were separate.

### What the saved LG code requested

In offline execution, `libumi`'s `setOutputTypeForPassThrough` consulted re-encode priority. The Optical codec and mix selectors built a five-field request for `Sndout OPTIC Outputtype`. Replaying the corresponding driver code with that request produced the following graph choices.

| Source label | Measured request in replay | Requested data path |
|---|---|---|
| TrueHD or TrueHD Atmos | `2 2 0 0 1` | MAT decoder → mixer → AC-3 encoder → Optical at 48 kHz |
| Dolby Digital Plus | `2 2 0 0 1` | AC-3 encoder → Optical at 48 kHz |
| Dolby Digital with matching decoder information | `2 2 0 0 0` | Compressed path → Optical, without an encoder |
| PCM | `2 1 0 0 1` | PCM output, without an encoder |

For both TrueHD labels the code requested an AC-3 encoder, connected the mixer to it and connected it to Optical. The same decision held for both slots, two HDMI channel readbacks and ten decoder information values per label. The harness supplied an available encoder and modeled hardware responses. Replay can establish the decision and requested connections. It cannot count output speakers.

### What the live TV and receiver did

| Time or interval | Observation |
|---|---|
| Start | A verified 48 kHz TrueHD program was sent for 30 seconds. The HDMI link carried MAT at 192 kHz. |
| 0.63 s | The C5 reported TrueHD input. |
| 1.01 s | The decoder reported PCM output and the Optical transmitter reported DD with mixing enabled. |
| 1.01–29.80 s | All 73 observations agreed. The underflow count was fixed at 68 after acquisition. A fresh status callback showed AC-3 at 48 kHz. ARC and eARC were inactive. |
| Independent repeat | The program decoded as 5.1 locally. The C5 reported two channels at decoder input and PCM output. The receiver's input-channel display confirmed **Dolby Digital 2.0**. |

The second run held DD from 1.04 seconds through the final observation at 29.75 seconds. The exact stage that reduced the channel count remains unresolved. This is a result for one encoded presentation and output combination. It does not establish that every TrueHD program is reduced to stereo.

## Why the two-channel label was ambiguous

A direct 5.1 Dolby Digital control showed six source channels at the C5 decoder, direct compressed output and mixing disabled. Its callback also contained `OPTIC ac3 2 ch 2 acmod 48000 Hz`. The same carrier description can accompany different encoded programs.

This is why the TrueHD study needed the receiver's input-channel display. A receiver can unpack a multichannel AC-3 program carried in two transport slots. In the measured TrueHD conversion, the receiver specifically identified a stereo program.

## Control 3 · Does changing input break only DTS?

No. TrueHD sometimes failed to reacquire after earlier profile changes even on a boot during which the DTS module was never loaded. In those failures both HDMI audio clock fields were zero. The later per-input method and native profile approach reduced unnecessary profile changes. [What the input-switch controls isolated](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Route-changes)

## What this predicts for DTS

LG can advertise a high-rate source format because it has another way to deliver usable audio on a narrower output. The experiments found a real AC-3 encode path for the Dolby case. A DTS mixer value or a parser that recognizes a core boundary does not establish an equivalent transformation. [Core extraction investigation](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/DTS-HD-core-extraction)

**Evidence** · [Stock TrueHD replay and measurements](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/STANDALONE.md) · [Optical controls](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/VALIDATION.md) · [Clock interpretation](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Codec-and-clock-reference)
