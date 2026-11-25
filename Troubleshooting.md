# Troubleshooting

Start with the **health line** on the control page's **Info** tab: it names the last update, restart or problem and what to do next.

## The control page won't open
- Use `http://<cube-address>:8090/` (http, not https). The address is under **Settings › My Fire TV › About › Network**.
- The Cube must be awake and on the same network. Phones on a guest Wi-Fi often can't reach it.
- Right after a restart, give it a minute.

## Setup can't find or talk to the Cube
- Turn on **ADB debugging** (**Settings › My Fire TV › Developer options**). After a factory reset it's off again.
- Accept the prompt on the TV, ticking **Always allow from this computer**. If you dismissed it, restart the Cube and try again.
- Type the address yourself if **Find Cubes** misses it.

## The picture looks too dark or too bright
- Check **Your screen › Peak brightness**. A wrong peak is the usual cause. See [[Your first film|Your-first-film]].
- Check your display is in the right mode: its SDR film mode for **SDR** out, its HDR mode for **HDR10** out.
- Then adjust **Brightness**, **Shadows** and **Highlights**; 0 is the tuned picture.

## Colours look washed out or too strong
- **Colour space** must match the display: BT.2020 for a display left in BT.2020, Auto for a TV that follows the signal. See [[Output and frame rate|Output-and-frame-rate]].
- **Range:** Limited for almost every display. Crushed blacks or grey blacks usually mean a range mismatch.

## Netflix shows an error or plays in HD after a frame-rate change
Set **Input & Output › Frame rate › Netflix: match the film** to **Auto** or **24p at launch**. Netflix can recover to 4K after a while. See [[Output and frame rate|Output-and-frame-rate]].

## The frame rate doesn't change
- **Refresh rate** must be **Match the film**.
- In Kodi, check that Kodi's own refresh-rate switching isn't fighting it; Setup's **Kodi: set it up for Tesseract VP** sets Kodi up for you.

## The display or receiver turns on by itself, or doesn't turn on
**Input & Output › Devices** (or Setup's **HDMI-CEC devices**) sets what wakes and sleeps with the Cube. By default nothing wakes except for a remote press or a scene.

## The page picture is noise, or Measured peak is empty, while the display is off
With the display in standby, an AV receiver often tells the Cube it's a 1080p screen without HDR. Fire OS then draws the video itself instead of passing it to Tesseract VP, and players drop to 1080p. Turn the display on before judging the picture; everything returns to normal.

## "Unable to Detect Your Remote" covers the picture after a restart
That's a Fire OS message. Press **OK** on the remote to close it.

## An update didn't install
The health line says why. Check the Cube can reach github.com, then **Profiles › Updates › Check now** again. If a new version misbehaves, **Profiles › Backup › Roll back update**.

## Still stuck
[Open an issue](https://github.com/Javbomb/tesseract-vp/issues/new/choose) with the version, your display and receiver, what was playing, and the health line.
