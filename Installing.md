## What you need
- A **Fire TV Cube, 3rd generation** (model AFTGAZL). Other Fire TV devices aren't supported.
- The Cube **unlocked and rooted** (Magisk). Tesseract VP Setup can run the community unlock for you, or install straight onto a Cube that is already rooted.
- A **Windows 10 or 11 PC** for Tesseract VP Setup. Mac and Linux use one command (below).
- **ADB debugging** turned on on the Cube: **Settings › My Fire TV › Developer options**. (If Developer options is missing, open **Settings › My Fire TV › About** and click the Cube's name seven times.)

> **Firmware matters.** The unlock only works on firmware up to the version it was made for (proven on PS7718.5826). A Cube that updates past that can't be unlocked. Prepare a new Cube **before it ever goes online** (next section).
>
> **Tesseract VP needs PS7718.5826N, or PS7711.5272N.** PS7718.5826N (kernel `5.4.125-ab35`) is currently the newest build. Support for PS7711.5272N (kernel `5.4.125-ab20`) is new and not yet tested on a Cube. A Cube that ships with **other, older** firmware (an older PS7718 build, or PS7669, PS7685 or PS7699, which also report `ab20` but differ) has to reach 5826 first: check **Settings › My Fire TV › About**. If it shows one of those, let it update online until it reads PS7718.5826, then block the update servers as below. The block is only there to stop builds newer than 5826. **Check and prepare** stops on older firmware and says this too. If an earlier run turned Amazon's update apps off, you choose: press **New Cube › Turn Amazon's updates back on so this Cube can reach PS7718.5826** (it warns first: if Amazon releases something newer than 5826, the Cube could update past it and can no longer be unlocked, so watch **About** and block the update servers once it shows 5826), or leave them off and follow the unlock guide by hand.
>
> **Already unlocked on older firmware?** Install stops with *This Cube needs Fire OS PS7718.5826N or PS7711.5272N*. Use **New Cube › Download the PS7718.5826 update**: it downloads Amazon's official full update (867 MB, MD5-checked) into **Documents › Tesseract VP › firmware**. Flash it yourself in TWRP, following the update steps in the [unlock thread](https://xdaforums.com/t/unlock-magisk-twrp-firetv-3nd-gen-cube-gazelle-ps7718.4800530/), and flash Magisk again before restarting. Then press **Install**. Setup never flashes firmware for you.

## 1. Keep a new Cube from updating
Before the Cube first connects to the internet, block Amazon's update servers on your router or Pi-hole:

```
d1s31zyz7dcc2d.cloudfront.net
amzdigital-a.akamaihd.net
amzdigitaldownloads.edgesuite.net
softwareupdates.amazon.com
updates.amazon.com
```

Then set the Cube up on that network and turn on ADB debugging. Once Tesseract VP is installed it turns Fire OS updates off for good, so the block is only needed until then.

## 2. Install Tesseract VP Setup
1. Download **[Tesseract-VP-Setup.exe](https://github.com/Javbomb/tesseract-vp/releases/download/stable/Tesseract-VP-Setup.exe)** and run it. It installs for your Windows account only, with no administrator prompt.
   - Windows may say it "protected your PC", because the installer is new. Choose **More info › Run anyway**.
2. The first time Setup opens, it offers to download Google's Android platform-tools (about 8 MB). It needs them to talk to a Cube.
3. Press **Find Cubes**, or type the Cube's address (**Settings › My Fire TV › About › Network** on the Cube).
4. The first time, the TV asks to allow USB debugging: tick **Always allow from this computer**, then **Allow**.

Or paste this into PowerShell, which downloads and opens the same Setup:

```powershell
irm https://github.com/Javbomb/tesseract-vp/releases/download/stable/go.ps1 | iex
```

## 3. Unlock (skip if your Cube is already rooted)
Setup runs the community unlock by Pro-me3us. The unlock is a third-party tool and isn't included: download `gazelle_unlock_v1.5.tar.gz` or newer from [its XDA thread](https://xdaforums.com/t/unlock-magisk-twrp-firetv-3nd-gen-cube-gazelle-ps7718.4800530/), and put it in your Downloads folder or next to Setup.

The simplest way is the button at the top of Setup, **New Cube › Set up a new Cube: backup, unlock and install**. It runs every step below in order, with your choices for the launcher, Amazon extras and display set once at the start.

Or go step by step, under **Or, step by step**:
1. **Check and prepare**: checks the model, firmware and free space. It stops on firmware older or newer than PS7718.5826, before anything is unlocked.
2. **Put the unlock files on the Cube.**
3. **Back up**: the unlock factory-resets the Cube, so this saves your apps, their data and (if you tick it) your app logins. Backups go to **Documents › Tesseract VP › backups**. **Restart the Cube after this backup.**
4. **Unlock and root this Cube**: read the final warning and confirm. Never run the unlock twice. With **Install Tesseract VP automatically** ticked, Setup waits while you finish the Fire OS setup, then installs as soon as root is ready.

During the unlock, the unlock tool prints some red lines of its own (such as `PHYSICAL_ENDPOINT_FAIL` or `HARD_POWER_REQUIRED=YES`). They're expected. What counts is Setup's line **Root confirmed; the unlock script ran**, after which the Cube resets by itself and restarts once more on its own.

### After the factory reset
The Cube starts a fresh Fire OS setup. Common snags:
- **The remote won't pair:** hold **Left + Back + Menu** together for about 12 s, re-seat the batteries, then hold **Home** for about 10 s. Or finish setup with the Fire TV phone app.
- **Stuck on "Checking for updates":** hold **Back + Menu** together for about 3 s until VoiceView turns on. That breaks out of the loop. Finish setup, then turn VoiceView off in **Settings › Accessibility**.
- **Setup says the Cube is "unauthorized":** accept the debugging prompt on the TV, ticking **Always allow from this computer**.
- Turn **ADB debugging** back on after the reset.

## 4. Install and set up
If you used the one button, this is already done. Step by step:
1. **Install › Install or update Tesseract VP**: tick the launcher if you want Tesseract VP's home screen, and pick which groups of Amazon extras to turn off (Alexa, ads, screensaver and so on; one tick box each, and you can change your mind later under **Debloat**).
2. **Apps & Restore › Restore the backup**: your apps, Kodi and (if saved) app logins come back.
3. **Display & control › Set up for the display**: your screen's peak brightness, colour space, HDR out, Netflix frame rate, Kodi and your HDMI devices. See [[Your first film|Your-first-film]].
4. **Lossless audio**, if you have an AV receiver. See [[Sound]].
5. **Restart the Cube.**

The control page is then at `http://<cube-address>:8090/` in any browser on your network.

## Mac or Linux
Download `tesseract-vp.zip` from the [latest release](https://github.com/Javbomb/tesseract-vp/releases/tag/stable), unzip it, then:

```bash
bash prepare.sh <cube-address>     # a new Cube, before the unlock
bash install.sh <cube-address>     # a rooted Cube
```

The `README.md` in the zip describes every step and option.

## Kodi FEL (optional)
For Dolby Vision films with a full enhancement layer, Setup's **Apps & Restore** page installs Kodi FEL and can copy your Kodi library, settings, skin and add-ons into it. See [[Dolby Vision and FEL|Dolby-Vision-and-FEL]].

## Removing it
- **Roll back** the last update: control page, **Profiles › Backup › Roll back update**.
- **Uninstall** with Setup's **Manage › Uninstall Tesseract VP**, then restart the Cube. Tick **Also remove settings and undo the Fire OS tweaks** to remove everything.
- To remove Setup from the PC, use **Windows Settings › Apps**. Your Cubes keep running.
