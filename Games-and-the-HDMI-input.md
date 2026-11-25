# Games and the HDMI input

The Cube's HDMI input takes a console or another player, and Tesseract VP tone maps it live.

- **HDR10 consoles:** each frame gets a curve made from that frame.
- **Low latency (HDMI):** Off, On or Auto. In game mode, about **7 ms** from a frame's arrival to the screen (against 41 ms with the film look-ahead). **Auto** follows the console's auto-low-latency (ALLM) flag.
- **Genlock:** the output follows the source's timing exactly, so no frame is dropped or shown twice. It locks within about 40 s.
- **EDID builder:** choose what the console is told about your screen: resolutions, refresh rates, HDR formats, peak and black, 4:2:0 and bit depth. Your receiver's sound formats and Atmos pass through untouched.
- **Lag:** the delay Tesseract VP adds is measured live and shown while the input runs.

Settings: control page, **Input & Output › HDMI input** and **EDID**.

## Limits
- HDR10 and SDR in. Dolby Vision and HLG from a console aren't supported.
- The Cube's HDMI output can't carry variable refresh rate (VRR).
