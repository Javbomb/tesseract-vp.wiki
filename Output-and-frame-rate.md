Everything here is on the control page under **Input & Output**.

## HDR out
![Input & Output › Output during a film: HDR out, resolution, colour space, gamut, range, colour detail and scaling, with the HDMI link beside them](images/input-output.jpg)

- **SDR, tone mapped:** the usual choice for projectors.
- **HDR10, tone mapped to the peak:** for TVs that are brighter in their HDR mode. Menus and subtitles are converted in at the right brightness.
- **HDR passthrough:** no tone mapping.

## Resolution, colour and bit depth
- **Resolution:** As source, 2160p or 1080p.
- **Colour space:** BT.2020, Auto or BT.709 (see [[Your first film|Your-first-film]]).
- **Display gamut:** what your display can really show inside BT.2020 (all of BT.2020, DCI-P3 or your measured primaries). Colours beyond it are eased in along constant hue instead of being clipped by the display.
- **Range:** Limited (almost every display) or Full.
- **Colour detail out, Colour format, Bit depth:** **Best** sends the most the HDMI link can carry: 4:4:4 12-bit for films, lowered automatically where HDMI 2.0 runs out of room. The **HDMI link** card shows what is used and what is left.

## Scaling
- **Upscaling** (1080p and smaller to 4K): Lanczos 4 by default; Lanczos 3, Bicubic, Soft and the super-scaler are there too. It runs in the video hardware.
- **Chroma upsampling:** smooth, for 4K films' colour.
- **Kodi colour upgrade:** rebuilds full 4:4:4 colour for Kodi's 1080p and smaller films on the Cube's GPU.
- **Kodi 4K upscaler (Nightly, off by default):** Kodi's 1080p SDR films up to 30 fps upscaled to 4K on the GPU, with no ringing, edge steps and colour taken straight to 4K. **Upscaling 4K**: Edge steps, Lanczos 4 or Off (the default for now); **Colour 4K**: Guided (default) or Lanczos 4. It needs the Kodi colour upgrade on. Geometry correction takes priority over it. Everything else keeps the hardware scaler.
- **Kodi sharpening and debanding:** with the colour upgrade on, light, medium or strong sharpening and low or high debanding, off by default.
- **Downscaling:** Sharp, Balanced (Fire OS's own) or Soft, for uncompressed sources such as the HDMI input.

![The same settings on the Cube's own full-screen page, worked with the remote](images/tv-output.jpg)

## Match the film's frame rate
**Frame rate › Refresh rate: Match the film** plays each film at its own rate: 23.976, 24, 25, 29.97, 50 or 59.94. 23.976 and 24 are told apart. Streaming apps are included, with the sound kept through the switch.

### Netflix and AV receivers
After a frame-rate change, the HDMI link has to re-check its copy protection. Netflix checks it again on its own and, through some slower AV receivers, that check can fail. **Netflix: match the film** chooses what to do:
- **Auto** (default): switches where the HDMI handshake is quick, and stays at the usual rate through slower receivers.
- **24p at launch:** sets 23.976 as Netflix opens, before any film starts. Works through slower receivers too; most Netflix films are 23.976.
- **Always try:** always switches. Through a slow receiver Netflix may show its error and play in HD for a while.

Disney+ and the other apps switched on every chain we tested.

## Dolby Vision titles
See [[Dolby Vision and FEL|Dolby-Vision-and-FEL]].
