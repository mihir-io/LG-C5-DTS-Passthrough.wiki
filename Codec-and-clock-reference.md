# Codec numbers, clocks and channel counts

The number **7** can mean DTS core in an HDMI capability descriptor or DTS-HD in a C5 output event. A report that says only “codec 7” has lost the information needed to interpret it. Always record the producer of a number alongside the value.

![DTS core and HD compared by CTA coding type, ADEC codec, DSP codec and mode, IEC burst type, output event and carrier rate.](https://raw.githubusercontent.com/wiki/mihir-io/LG-C5-DTS-Passthrough/figures/codes.png)

## A dictionary for the two tested paths

| Layer | DTS core | DTS-HD family in the MA tests | What the field describes |
|---|---|---|---|
| CTA SAD | 7 | 11 | What the input offers a player |
| HDMI input service | `dts` | `dts_hd` | What LG classified at the input |
| HDMI driver status | `DTS` | `DTS_HD`, sometimes `DTS_HD_HRA` | Current or most recently detected format |
| Kernel decoder codec | 48 | 51 | LG's ADEC selection in the matched path |
| HDMI DSP codec | 5 | 6 | Input processor's codec enumeration |
| HDMI DSP mode | 1, ES | 4, HBR | Elementary-stream or high-bit-rate processing |
| IEC 61937 data type in the paired trial | 11, DTS type I | 17, DTS type IV | Framing of these particular test bursts |
| Output event | 5 | 7 | Status emitted by the output path |
| Measured HDMI carrier | 48,000 Hz | 192,000 Hz | Link transport rate for the reference streams |
| Expected HDMI return callback | Two slots at 48 kHz | Eight slots at 192 kHz | Transport description checked by the lab |

The numbers apply to the measured paths. They are not an exhaustive enumeration of DTS variants, frame durations or professional encoders. The HD callback cannot independently distinguish MA, High Resolution Audio or an object-based extension.

### Output events are another namespace

| Event | Meaning established for the C5 |
|---:|---|
| 0 | PCM |
| 1 | AC-3 |
| 2 | E-AC-3 |
| 3 | AAC |
| 4 | MAT |
| 5 | DTS core |
| 7 | DTS-HD in the tested route |

The DSP1 analysis predicted 5 for `dts`. Live output later confirmed the prediction. The stock callback comparison stopped at 4. A label placeholder at the next position did not make the event supported. The experimental verifier correlates a numeric acceptance, the relevant slot and a fresh output callback. A string like `???` on its own is useless for classification.

The output mixer has yet another enumeration. The offline request for DTS carried codec 4. Passing the same integer into a lower encoder selection routine chose MAT. A numeric constant should cross such a boundary only through a verified mapping.

## Read a 48 kHz program on a 192 kHz input

In the receiver-confirmed MA test the player described six channels at 48 kHz. The TV received DTS-HD with a 192 kHz carrier and requested a high-rate return format. Those observations are consistent. The carrier moves compressed bursts and padding. It is a poor proxy for the program's sample rate, channel count or fidelity.

Two controls demonstrate the ambiguity.

- Ordinary E-AC-3 was observed with a 192 kHz transport while the decoder described 48 kHz source audio.
- A 5.1 AC-3 Optical control produced a callback containing `2 ch`. A different TrueHD input produced a stereo AC-3 program with a similar callback. Only downstream channel information distinguished the latter result.

For PCM, the samples themselves represent channels. For an encoded IEC burst the receiver interprets the payload. A count associated with slots in the carrier is a different measurement from the count of channels in a decoded program. [Stock Dolby comparisons](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Dolby-reference)

## What N and CTS add

N and CTS are HDMI audio clock regeneration values. In this investigation both had to be nonzero together with connection and active audio data. The measured rate had to agree with the expected transport. We used them as independent evidence of a live input.

| Combined observation | Interpretation |
|---|---|
| Connected video, program advancing, N and CTS both zero, audio data absent | Audio has not been established at the TV input. A player UI alone cannot locate the fault. |
| Format label retained, zero rate and no clock | Treat the label as stale. |
| Format and clock retained, source closed, output underflows increasing | The transmitter can be starving even though a clock remains. |
| Clocked input, running slot, matching event, stable unmuted output | Strong evidence at the TV boundary. Check the receiver separately for decode or subtype. |

## Read a mixer tuple in context

The observed eARC ALSA control 92 was named `Sndout EARC Outputtype`. The five positions in these captures described set type, codec type, channel count, sample rate and mix option. Examples included `2,1,2,0,0` during stereo PCM, `2,1,0,0,1` during a transition and `2,2,0,0,0` during an AC-3 control. A zero rate in a control tuple did not prove a zero-rate HDMI input.

ARC and eARC have separate controls. A cached control can differ from the actual transmitter and a tuple valid for one route can be stale on the next. These are observations for comparison, never universal settings to write.

**Evidence** · [Output correlation in Rust](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/output.rs) · [Audio frame reader](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/src/device/audio.rs) · [Driver status definitions](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/upstream/kmod/target/aud-hal/earc_probe.h) · [Graph and routing](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Driver-and-DSP)
