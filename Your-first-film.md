Five settings decide most of the picture. Setup's **Display & control › Set up for the display** sets them all at once; you can also change each one on the control page.

## 1. Your screen's peak brightness
The tone mapping fits every picture to this number, so it matters most.
- **Measured is best:** full white (a 10 % window) in your film picture mode, read with a meter, in nits.
- **No meter:** a projector is usually 80 to 250 nits on the screen; a bright TV 600 to 1500.
- Control page: **Tone Mapping › Picture › Peak brightness**.
- For HDR10 out, Setup's **Find the display's peak** shows a test window you step up until it stops getting brighter.

## 2. HDR out
- **SDR, tone mapped:** for projectors and any display that looks better in its SDR mode. The usual choice.
- **HDR10, tone mapped to the peak:** for TVs that are brighter in their HDR mode.
- **HDR passthrough:** no tone mapping; HDR10 goes out as the source sends it.

Control page: **Input & Output › Output › HDR out**.

## 3. Colour space
- **BT.2020:** if your display stays in BT.2020 (many projectors with a wide-gamut film mode). Menus and SDR are converted in.
- **Auto:** for a TV that follows each signal's colour flag.
- **BT.709:** for a display that can only show BT.709. Film colours are mapped in along constant hue.

## 4. Frame rate
**Input & Output › Frame rate › Refresh rate: Match the film** plays each film at its own rate (23.976, 24, 25 …). With an AV receiver, also see **Netflix: match the film** in [[Output and frame rate|Output-and-frame-rate]].

## 5. Sound
With an AV receiver, install **Lossless audio** in Setup and turn on Kodi's audio passthrough (Setup does both). See [[Sound]].

## Then play something
Open the control page (`http://<cube-address>:8090/`) on a phone, tablet or laptop and start a film. The page shows:
- **In** and **Out**: what arrives and what leaves the Cube;
- **Measured peak**: how bright the film is, frame by frame;
- **On screen now**: the picture, with clipped or crushed areas marked if you tick them;
- the **waveform** and the **tone curve**, so every change you make shows at once.

The picture controls (Brightness, Punch, Highlights, Highlight colour, Shadows, Depth, White-hot and Clip guard) all sit in the middle for the tuned picture. See [[Tone mapping|Tone-mapping]].
