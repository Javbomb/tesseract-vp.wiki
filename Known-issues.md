Last updated for Stable **20261126-920300e**.

## Fixed
- **Setup's Back up stopped on a brand-new Cube** ("The /sdcard copy came back empty"). Fixed in Setup from 26 November midday: download Tesseract-VP-Setup.exe again.
- **Green lines on video below 4K** (the start of Netflix and Disney+ films, menu trailers, Netflix HD streams), in builds before 20261126-920300e. Fixed: update to the current Stable.

## Being worked on
- **Netflix sometimes streams in HD (1080p).** Netflix picks an HD stream on its own for some titles and starts, even with no frame-rate switching. If a film you expect in 4K plays in HD, try starting it again. On the first Stable (20261126-b8c0e98), leaving a Netflix film whose frame rate was switched could also keep Netflix in HD for up to about an hour; update to the current Stable, which fixes it.
- **Netflix frame rate through slower AV receivers.** On **Auto**, Netflix stays at the usual rate through some receivers. Use **24p at launch** to get 23.976 for most films on slower receivers too. Setting the right rate before every film starts, on more receivers, is next on the roadmap.

## Limits of the hardware
- **The HDMI input** takes HDR10 and SDR. Dolby Vision and HLG from a console aren't supported.
- **Variable refresh rate (VRR)** can't be carried by the Cube's HDMI output.
- **Sharpening, debanding and 4K-to-1080p downscaling** aren't in yet: the hardware can't run them at full quality, so they stay out until it can.

## Installing
- **"This Cube runs kernel 5.4.125-ab20…"** (or another `ab` number): the Cube is on older Fire OS. Tesseract VP needs PS7718.5826N (kernel `ab35`). Update Fire OS to 5826, root again if needed, then install. See [Installing](Installing).
- **Windows SmartScreen** warns about Tesseract-VP-Setup.exe because the installer is new and not code-signed. Choose **More info › Run anyway**.
- **The unlock** only works on firmware up to the version it was made for. Prepare a new Cube before it ever updates ([[Installing]]).

Found something not listed? [Open an issue](https://github.com/Javbomb/tesseract-vp/issues/new/choose).
