The Cube's HDMI input takes a console or another player, and Tesseract VP tone maps it live.

- **HDR10 consoles:** each frame gets a curve made from that frame.
- **Low latency (HDMI):** Off, On or Auto. In game mode, about **7 ms** from a frame's arrival to the screen (against 41 ms with the film look-ahead). **Auto** follows the console's auto-low-latency (ALLM) flag.
- **Genlock:** the output follows the source's timing exactly, so frames aren't dropped or repeated once it has locked. It locks within about 40 s.
- **EDID builder:** choose what the console is told about your screen: resolutions, refresh rates, HDR formats, peak and black, 4:2:0 and bit depth. Your receiver's sound formats and Atmos pass through untouched.
- **Lag:** the delay Tesseract VP adds is measured live and shown while the input runs.

Settings: control page, **Input & Output › HDMI input** and **EDID**.

## Limits
- Up to 4K60, up to 12-bit, 4:2:0 optional: the EDID builder sets what the source is offered.
- SDR and HDR10 in, tone mapped live. HDR10+ isn't offered, so sources send plain HDR10.
- **Dolby Vision as LLDV** (EDID › Dolby Vision › LLDV): the source maps Dolby Vision, FEL included if it rebuilds it, to the LLDV peak you choose (400 to 4000 nits) and sends PQ, which Tesseract VP tone maps like HDR10. Built, not yet tested with a real Dolby Vision source: please report how it goes.
- **Full Dolby Vision** (EDID › Dolby Vision › Dolby Vision to projector) is passed straight to a Dolby Vision display, which maps it itself. Full, display-led Dolby Vision can't be tone mapped by Tesseract VP: it is tunnelled for the display's own Dolby Vision engine. LLDV is the route through Tesseract VP's tone mapping.
- The Cube's HDMI output can't carry variable refresh rate (VRR).
