# Dolby Vision and FEL

## Dolby Vision titles from apps and Kodi
**Input & Output › Output › Dolby Vision titles** chooses what happens to a Dolby Vision film:
- **As HDR10 (ours):** Tesseract VP's own tone mapping of the film's HDR10 base. The default, and the right choice for projectors.
- **LLDV (testing):** Dolby's own processing, finished by Tesseract VP's tone mapping.
- **Dolby Vision to the display:** Dolby Vision end to end, for a Dolby Vision display.

This works through an AV receiver too.

## HDR10+
HDR10+ films are tone mapped from their HDR10 base, like any HDR10 film.

## Dolby Vision with a full enhancement layer (FEL)
Some UHD Blu-ray rips carry Dolby Vision profile 7 with a full enhancement layer: a second layer that rebuilds the full 12-bit picture. A player that supports it is needed: **Kodi FEL**, VLC FEL or Wholphin FEL.

Tesseract VP Setup installs Kodi FEL in one step: **Apps & Restore › Kodi FEL**.
- **Copy Kodi's library, settings and add-ons** brings your Kodi as it is into Kodi FEL.
- **Make it the only Kodi** turns plain Kodi off, so Kodi FEL takes its tile.
- **Plain Kodi back** undoes that.

FEL films are then sent as Dolby Vision to the display, or tone mapped by Tesseract VP, following the same **Dolby Vision titles** setting.

## The HDMI input
The HDMI input takes HDR10 and SDR. Dolby Vision and HLG from a console aren't supported.
