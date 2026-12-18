# How the HDMI information panel chooses a codec badge

The tested C5 already contains display logic for **DTS**, **DTS-HD** and **DTS:X**. The problem was the information that reached the panel. During verified DTS playback, LG's HDMI service knew the input mode while the badge field remained unknown.

![The HDMI service can see dts_hd while the native badge report remains unknown. A temporary fallback uses two fresh observations to resolve DTS-HD beside the resolution.](https://raw.githubusercontent.com/wiki/mihir-io/LG-C5-DTS-Passthrough/figures/badges.png)

## Which screen?

The experiment concerned the expanded HDMI detail view. Opening the input label and then expanding it shows the aspect ratio, resolution and any audio indication. The ordinary Dolby Audio logo was the positive control. The automatic test used the input application's existing `toggleInfo` launch parameter.

A receiver display reports a downstream decode. This webOS panel reports the input application’s view. The two displays can legitimately have different levels of detail.

## Observe the service and the screen together

Each completed HDMI 3 comparison used a verified stream on the same eARC route. After the first four seconds, 35 samples per format agreed.

| Input | `signalInfo.audio.input.mode` | Decoder report | Codec field used for the badge | Actual stock panel |
|---|---|---|---|---|
| AC-3 | `ac3` | `ac3` | `AUDIO_CODEC_AC3_DOLBY` | Dolby Audio logo |
| DTS core | `dts` | `unknown` | `AUDIO_CODEC_UNKNOWN` | No audio badge |
| DTS-HD MA | `dts_hd` | `unknown` | `AUDIO_CODEC_UNKNOWN` | No audio badge |

The diagnostic client used the foreground application and matching audio resources. The service `com.webos.service.extinputs.hdmi/status` exposed the input mode, decoder audio information and `dingbatAudioInfo`. Its codec getter agreed with the badge field. The separate application-facing UTP getter returned “No resource” for the external IDs supplied by the diagnostic client. The experiment did not intercept the application's own subscription.

During the DTS runs the decoder resource could read `NONE` and rendering could look unready. The hardware still had a matching active decoder, unmuted HDMI return and a verified format event. Making the fallback depend on that service's decoder-ready flag would have hidden the working route again.

## Where LG makes the display decision

The inspected input application lives under `/usr/palm/applications/com.webos.app.inputcommon/qml/`. The following names identify relevant components on this build. They are a reading map, not a distribution of LG's application files.

| Component | Responsibility |
|---|---|
| `Interfaces/InputBannerInterfaces/AppServices.js` | Requests `com.webos.service.utp.extinputs/getCurrentAudioCodecType` for a pipeline. |
| `InputBannerInterfaces.qml` | Supplies the input audio information to the panel. |
| `InputDetailBannerController.qml` | Handles monitored input and missing audio, then maps the codec value in `inputAudioInfoUpdated`. |
| `DetailInfoBanner.qml` | Arranges the information items alongside the resolution. |
| `BannerItems/BannerIcon.qml` | Distinguishes badge text from an icon-font glyph. Dolby uses a separate icon item. |

### Mappings found in the controller

| Explicit information | Label |
|---|---|
| Recognized AC-3 family | Dolby Audio, with separate handling for other Dolby indications |
| `AUDIO_CODEC_DTS` | DTS |
| `AUDIO_CODEC_DTS_HD`, `AUDIO_CODEC_DTS_HD_MA` or `AUDIO_CODEC_DTS_EXPRESS` | DTS-HD |
| `AUDIO_CODEC_DTS_X_P1` or `AUDIO_CODEC_DTS_X_P2` | DTS:X |

No separate MA badge was required. The DTS:X mapping worked with explicit synthetic values. The ordinary tested input path did not produce a distinguishing value.

## How the temporary fallback worked

1. A separate observer confirmed the foreground port, clocks, stream format, decoder, accepted event and physical route. The test controller wrote a small record atomically in RAM.
2. The QML reader followed the active HDMI application and pipeline. The reader consumed the data only while the native codec was missing or unknown. Any explicit native label had priority.
3. The reader required **two consecutive serial numbers** with the same mode and socket. A repeated identical record did not count as a second observation. A changed or expired session cleared the candidate.
4. The timestamps came from the TV. The observed whole-second age had to be between zero and two inclusive. Future readings, reversed timestamps, invalid XML and unknown modes cleared the fallback. A `NONE` record explicitly withdrew the offer to show a label.
5. When the panel opened the reader checked freshness again. It could display a previously confirmed current format immediately. The UI could neither select an output nor change the stream.

A synthetic record illustrates the data contract. Its timestamp is illustrative and would be stale in a real session.

```xml
<audio>
  <reading socket="3" mode="DTS_HD" serial="42" observed="1700000000"/>
</audio>
```

A preloaded app initially resumed an older controller instead of reading the temporary view. A guarded fresh launch resolved that issue. The panel also lacked access to the diagnostic service. The separate RAM record allowed a display-only experiment without changing the installed permissions.

### The apparent delay

Polling only after opening the panel left the audio position empty at first. The revised reader gathered evidence in the background on the active input. During both successful timing checks the label was ready about 6.2 seconds **before** the panel opened. The observer saw DTS and DTS-HD appear alongside the resolution. The 6.2 seconds describe when the panel was opened, not rendering time.

The ordinary Dolby logo still appeared. The live prototype was limited to HDMI 3 with a 115-second test window. The earlier offline replay covered 105 observations. A permanent publisher tied to the resident TV service has not been demonstrated.

## What happened with a DTS:X program?

The full public demo was independently identified as an eight-channel 48 kHz XLL X presentation. It lasted 86.805 seconds. The prepared 8,138 bursts reproduced the original compressed payload after unpacking and hash comparison. This verifies the prepared source data up to the tested boundary.

All 112 C5 observations reported DTS-HD at 192 kHz. Passthrough stayed active and the underflow count did not rise. The panel displayed DTS-HD. The receiver recognized the compatible MA presentation and the listener heard normal sound.

There was no capture of the outgoing compressed payload and the endpoint could not verify object decoding. The experiment neither proves nor disproves metadata survival. A definitive DTS:X indication needs an explicit report or independently verified evidence of the extension. A generic HD input remains **DTS-HD**.

**Source** · [Display-only QML](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/badges/HdmiBadge.qml) · [View composition](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/badges/compose.mjs) · [Recorded badge and DTS:X comparisons](https://github.com/mihir-io/LG-C5-DTS-Passthrough/blob/05a55b3398db1ca3e44d15f30c7700f21478266d/C5-core-offline/supervisor/VALIDATION.md) · [Transport identifiers](https://github.com/mihir-io/LG-C5-DTS-Passthrough/wiki/Codec-and-clock-reference)
