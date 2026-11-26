Control page: **Calibration**. There are two sets, **HDR** and **SDR**, each picked by what is playing; the card at the top shows which is in use.

## Levels and white balance
![Calibration during a film: levels and white balance, test patterns, the greyscale as sent and each colour's response](images/calibration.jpg)

- **Black level, White level, Gamma.**
- **White balance:** red, green and blue **gain** for the bright end and **offset** near black.

They work in the Cube's output, held for every source and the menus, in steps finer than most displays' own controls. The **Greyscale** strip and **Response** chart show the result.

## Gamut guardrail
**Input & Output › Output › Display gamut:** BT.709, DCI-P3, all of BT.2020, or your display's measured primaries (CIE 1931 x,y for red, green and blue, read with a meter in your film mode). Film colours beyond it are mapped in along constant hue instead of being clipped by the display.

## 3D LUT and greyscale tables
Each set takes its own **3D LUT** and a **greyscale and gamma table** in front of it. Upload them under **Calibration software and LUTs**, and remove them there.

## Calibration software
**In testing.** The Cube speaks the network pattern protocols that calibration software uses (Resolve, PGenerator and UPGCI), for Calman, HCFR, DisplayCAL and ColourSpace. Checked with protocol test tools; not yet confirmed with each program. Open **Calibration software and LUTs** for the connection details; the card says when software is connected.

## Test patterns
**Test patterns** shows ramps, windows, average-light patches, black and white clipping and single-pixel 4K checks, in BT.709 or BT.2020, SDR and HDR, through your settings. Press **Show**, then **Stop**.

## Your screen's peak
Calibration and tone mapping both work from **Your screen** (the peak in nits). Measure full white with a meter and set it under **Tone Mapping › Picture**.
