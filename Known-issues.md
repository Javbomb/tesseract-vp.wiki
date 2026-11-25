# Known issues

Last updated for Stable **20261126**.

## Being worked on
- **Netflix may stream in HD after leaving a switched film.** If Tesseract VP switched a Netflix film's frame rate, leaving it (Home or another app) could interrupt Netflix's copy protection and make it stream in HD (1080p) for a while. Netflix also picks an HD stream on its own for some titles and starts, so an HD stream isn't always this. It needs **Match the film** on and the film actually switched, so it's most likely with **Always try** or **24p at launch**, through an AV receiver. It clears by itself. Until the fix reaches Stable, if it bothers you, set Setup's **Display & control › Netflix frame-rate matching** to **Off** (Netflix then stays at the usual rate). Fixed in the nightly from 26 November. Disney+ isn't affected.
- **Netflix frame rate through slower AV receivers.** On **Auto**, Netflix stays at the usual rate through some receivers. Use **24p at launch** to get 23.976 for most films on any receiver. Setting the right rate before every film starts, on every receiver, is next on the roadmap.

## Limits of the hardware
- **The HDMI input** takes HDR10 and SDR. Dolby Vision and HLG from a console aren't supported.
- **Variable refresh rate (VRR)** can't be carried by the Cube's HDMI output.
- **Sharpening, debanding and 4K-to-1080p downscaling** aren't in yet: the hardware can't run them at full quality, so they stay out until it can.

## Installing
- **Windows SmartScreen** warns about Tesseract-VP-Setup.exe because the installer is new and not code-signed. Choose **More info › Run anyway**.
- **The unlock** only works on firmware up to the version it was made for. Prepare a new Cube before it ever updates ([[Installing]]).

Found something not listed? [Open an issue](https://github.com/Javbomb/tesseract-vp/issues/new/choose).
