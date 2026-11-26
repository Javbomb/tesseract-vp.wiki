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
- **"This Cube runs kernel 5.4.125-ab20…"** (or another `ab` number) or **"This Cube needs Fire OS PS7718.5826N or PS7711.5272N"**: the Cube is unlocked but on an older Fire OS than those. Tesseract VP needs PS7718.5826N (kernel `ab35`), or PS7711.5272N (kernel `ab20`; PS7669, PS7685 and PS7699 also report `ab20` but differ). **New Cube › Download the PS7718.5826 update** gets Amazon's full update. Flash it in TWRP as the unlock thread's update steps describe, flash Magisk again, then install. See [Installing](Installing).
- **"This Cube runs PS77xx.xxxx; Tesseract VP runs on PS7718.5826N or PS7711.5272N. Let it update online…"**: a Cube that isn't unlocked yet is on an older Fire OS than those. Let it update online until **Settings › My Fire TV › About** shows PS7718.5826, allowing Amazon's update hosts if you blocked them, then block them and run **Check and prepare** again. If its update apps are off, **New Cube › Turn Amazon's updates back on so this Cube can reach PS7718.5826** turns them back on after a warning. Never unlock it on older firmware.
- **Windows SmartScreen** warns about Tesseract-VP-Setup.exe because the installer is new and not code-signed. Choose **More info › Run anyway**.
- **The unlock** only works on firmware up to the version it was made for. Prepare a new Cube before it ever updates ([[Installing]]).

Found something not listed? [Open an issue](https://github.com/Javbomb/tesseract-vp/issues/new/choose).
