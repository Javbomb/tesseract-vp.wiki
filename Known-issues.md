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
- **Fire OS PS7719 and newer can't be unlocked.** Block Amazon's updates before a new Cube is plugged in. [[Installing]] shows how.
- **An older Fire OS than PS7718.5826** is fine. Setup brings the Cube to PS7718.5826 after the unlock, or with **New Cube › Update to PS7718.5826** if it's already unlocked.
- **Windows, Norton and other virus scanners** may stop Setup or remove the unlock file. [[Installing]] says what to do.
- **Setup stopped with a message?** See [If Setup stops](Installing#if-setup-stops).

Found something not listed? [Open an issue](https://github.com/Javbomb/tesseract-vp/issues/new/choose).
