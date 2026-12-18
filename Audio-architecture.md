# Inside the LG C5 audio stack

Two flows meet inside the TV. **Capability information travels back toward the player. Audio travels from the player toward an output.** LG can get either flow right while the other fails. A third flow reports what happened to webOS and the HDMI panel.

![The C5 control path through configuration, ARC and external-input services feeds the source. The media path runs from HDMI reception through the audio driver and DSP to an output.](https://raw.githubusercontent.com/wiki/mihir-io/LG-C5-DTS-Passthrough/figures/architecture.png)

## System under study

| Property | Observed on the test C5 |
|---|---|
| Product and platform | OLED77C5PUA, `O22N3_ATSC_US`, LG1213 |
| System software | Firmware 33.31.69, webOS 10.3.1-3007 |
| Kernel | `5.4.268-329.ptl4tv.5`, AArch64 |
| Application environment | 32-bit ARM userspace. The experimental Rust program targets ARMv7 hard-float. |
| Input path | External HDMI, Bitstream selected on the active input |
| Reference sound settings | Digital Sound Output set to Pass Through, with the output and eARC support recorded separately |
| Return connection | HDMI 2 on this set. The software can also ask the ARC service which socket it owns. |

The C5 runs the Rust supervisor as a 32-bit process and the audio module in the 64-bit kernel. The project treats the exact firmware, kernel build and observed driver behavior as part of the test identity. [Why this matters for distribution](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Packaging-and-compatibility)

## 1. Control and capability negotiation

webOS services exchange state through the Luna service bus. These are useful observation points. They do not imply that the services exchange every message in a fixed sequence.

| Component | Role in the investigation | Where the evidence ends |
|---|---|---|
| `configd` | Combines the model configuration and factory overrides. The relevant value is `tv.model.edidType`. | The value returned to a client can change before every dependent service has refreshed. |
| Settings service | Holds Sound Out, Digital Sound Output, eARC Support and per-input HDMI audio choices. | A successful settings reply can precede the physical switch. |
| `arccontroller` | Reports ARC or eARC activation, receiver capability and proposed per-input audio blocks. | A proposal can differ from what a particular player reads. |
| `extinput-integration` | Hosts HDMI external-input behavior. Tracks the proposed capabilities and per-port controls and considers foreground input and audio mode. | A control record can outlive the connection that produced it. |
| `eim` and HDMI library | The external input manager supplies model and per-input data to LG's EDID generator. The generator selects and assembles the data blocks. | The generator can skip an identical write. An inactive port can wait for selection. |
| `audiod` and `audiooutputd` | Part of the stock audio service environment. Their presence and restart counts were checked at startup. | Those checks do not identify which process issued every individual mixer operation. |
| Input application | Renders signal details through the shared input panel and its codec subscription. | The panel's badge can be missing during successful playback. |

The engineering lesson was to compare the [proposed block, per-port control, driver bytes and source readback](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/HDMI-and-EDID) on the **same connection**. Blindly restarting services made it harder to tell which state had changed.

## 2. HDMI reception and audio admission

The HDMI receiver reports connection, audio data, a detected codec, rate and the N and CTS clock fields. A running video stream alone is insufficient. A retained codec line can coexist with a complete loss of audio clock.

The kernel's audio layer exposes ALSA controls and an audio hardware abstraction layer (HAL). Decoder containers are identified as ADEC slots. LG must associate the selected HDMI input with a slot, accept a codec and start the slot. On stock software the first confirmed 48 kHz DTS input reached the codec selection function and was refused before that start.

The HDMI port index and the decoder slot are independent. Both observed decoder slots participated in experiments. A stopped slot sometimes retained its former source name. [Numbering reference](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Codec-and-clock-reference)

## 3. DSP and output graph

The driver asks LG's DSP components to configure an HDMI processor, decoder, renderer, mixer and transmitter. In compressed passthrough the graph still has a decoder container and a mixer. Their presence alone says little about the bytes delivered to the output.

- A **parser branch** identifies frame boundaries and can send data toward a decoder.
- A **bypass branch** carries encoded data. In the saved DSP graph this branch receives reordered carrier data before the parser returns a length.
- A **conditional capture branch** appeared in the saved firmware. It reported no live traffic in the matched core/HD trials.

The output controller publishes format changes to the kernel. The kernel then configures a transmitter and emits observable state. A status event, a physical link and a receiver decode are three separate milestones. [Detailed graph and acceptance rules](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Driver-and-DSP)

## 4. The three output cases

| C5 route | Driver endpoint | Required distinction |
|---|---|---|
| eARC | HDMI return, output type 3 | Verify physical eARC and the negotiated downstream capability before crediting HD. |
| Regular ARC | Also HDMI return, output type 3 | Different physical mode and capability constraints. The shared mask cannot distinguish it from eARC. |
| Optical | Output type 2 | Separate routing and event handling. The C5 cannot read the remote decoder's capabilities over this optical link. |

In the tested system the external ARC sound selection covered both HDMI return modes. Seeing `ARC` in a log while eARC is active is therefore unsurprising. Compare the receiver service and physical output fields.

## 5. A worked failure and success

The first confirmed DTS input used the temporary `TrueHD+dts` model setting **with LG's stock audio driver**. The source read an EDID listing DTS and sent a 48 kHz DTS signal. The C5 received it, but the decoder stayed stopped.

In a later controlled trial, the temporary model and resident audio rules were both active. The driver accepted the running slot's DTS event and LG selected a 48 kHz non-PCM output. An audible sample and the receiver display established end-to-end behavior. [Compare experiments A4, A5 and C2–C3](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Test-catalogue)

This is why the project has a configuration component, a small low-level audio component, a controller and a separate display experiment. The [badge](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/HDMI-badges) can change without changing the signal, and the driver can work while the label is blank.

**Continue** · [How LG builds an EDID](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/HDMI-and-EDID) · [Where the C5 exposes evidence](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Troubleshooting) · [Reference source map](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Evidence-and-glossary)
