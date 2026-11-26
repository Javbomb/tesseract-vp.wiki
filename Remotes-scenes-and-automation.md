## The Fire TV remote
![The on-screen menu over a 4K HDR10 film, captured from the projector's input](images/overlay-projector.jpg)

The on-screen menu has every control-page setting. The Cube's own **Settings › Tesseract VP** page shows them full screen:

![The settings page on the Cube](images/tv-settings.jpg)

## HDMI-CEC devices
![Input & Output › Devices: the HDMI chain in signal order, what each device answers, and the power, input and volume rules](images/devices.jpg)

**Input & Output › Devices** shows your HDMI chain in signal order, with each device's power, name and input, and the receiver's volume.
- One press of the remote's power button wakes or sleeps the display and receiver with the Cube.
- **Nothing wakes by itself:** the display and receiver turn on for a remote press or a scene, never because the Cube woke on its own.
- Choose the receiver's input when it wakes, and where volume and mute go.

Setup's **Display & control › HDMI-CEC devices** sets the same rules.

## Launcher
![The Tesseract VP launcher](images/launcher.jpg)

Its **Settings** tile opens one screen of tiles: the full-screen Tesseract VP page, the quick menu, the overlay, the home row, HDMI devices, Fire TV settings, Amazon's home and the control page's address.

![The launcher's Settings](images/launcher-settings.jpg)

Tesseract VP's own home screen: the glowing cube with the Cube's name, a clock, your HDMI devices, your apps, a **Last played** strip and one **Settings** tile for everything. Amazon's home stays one tile away. Choose it in Setup (**Install**, or **Manage › Launcher**).

## Phone app
An Android app finds every Tesseract VP on your Wi-Fi. To install it, open **[Tesseract-VP-Remote.apk](https://github.com/Javbomb/tesseract-vp/releases/download/stable/Tesseract-VP-Remote.apk)** on the phone, allow your browser to install apps when Android asks, and install it. Then: tap one for its control page, long-press for the on-screen menu.
- **One-tap scenes:** for example *Movie night* wakes the projector and receiver, picks the input and dims the lights; *Off* puts it all to sleep. From the app, a home-screen widget or a quick-settings tile.
- **Problem alerts** (off unless you turn them on): one quiet notification if a Tesseract VP is offline while you're home, an update fails, or it had to restart.

## IR remotes
**Input & Output › IR & lens:** learn any IR remote's buttons and send them through the Cube's IR blaster. Tie them to what plays: lights off when a film starts, back on when it stops.

## Home Assistant and webhooks
Every Tesseract VP has a network API on port 8090 and reports changes (source, playing, HDR type, output mode, picture shape) to Home Assistant or any webhook. `API.md` in the release zip has the details and a Home Assistant example.

## Several Cubes
The cube menu at the top left of the control page switches between every Tesseract VP on your network.
