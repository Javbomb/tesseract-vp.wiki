## Lossless audio
Tesseract VP sends **Dolby TrueHD Atmos, DTS-HD Master Audio and DTS:X** to your AV receiver untouched, bitstreamed. Dolby Atmos from Netflix and Disney+ (Dolby Digital Plus) reaches the receiver as Atmos. It is built in: nothing else to install, and it updates with Tesseract VP. The audio module is Tesseract VP's own, [open source under MIT](https://github.com/Javbomb/tesseract-vp/tree/main/audio), with thanks to signde, whose Fire TV AV research showed how it could be done on the Cube 3.

To set it up, in Tesseract VP Setup:
1. **Lossless audio › Lossless audio passthrough**. If an older separate audio module is installed, Setup can remove it for you.
2. **Display & control › Set up for the display** with **Kodi: audio passthrough to an AV receiver** ticked. It turns on Kodi's passthrough for Dolby, DTS, TrueHD and DTS-HD.
3. Restart the Cube.

The control page's **Out** line shows the sound format going to the receiver: codec, channels, and Atmos or DTS:X.

## Volume and the receiver
With HDMI-CEC, the remote's volume and mute can go to your receiver, and the receiver can switch to the Cube's input when it wakes. See [[Remotes, scenes and automation|Remotes-scenes-and-automation]].

## If something sounds wrong
- **Only stereo, or PCM where you expect Atmos:** check the receiver's display first. Netflix and Disney+ title pages often play a stereo preview; the film itself plays Atmos.
- **No sound after a frame-rate change:** report it, with the receiver model and what was playing.
