Everything you need is on this page: from a Cube in its box to your first film. **Tesseract VP Setup** on a Windows PC does the work, including the unlock. You don't need any other guide.

**Which Cube do you have?**

| Your Cube | Start at |
| --- | --- |
| New, or never unlocked | [Step 1](#1-block-amazons-updates-first) |
| Already unlocked and rooted, on any Fire OS up to PS7718.5826 | [Step 3](#3-get-setup-ready), then [Already rooted](#already-rooted) |
| Tesseract VP is on it and you want the newest version | [[Updates and roll back|Updates-and-roll-back]] |

## What you need
- A **Fire TV Cube, 3rd generation** (model AFTGAZL). Other Fire TV devices don't work.
- A **Windows 10 or 11 PC** on the same network. For a Mac or Linux, see [the end of this page](#mac-or-linux).
- About **an hour**. Most of it is waiting.
- **1.5 GB free** on the Cube, or 2.5 GB if it still has an older Fire OS.

**Read this before you buy or switch on a Cube:** the unlock works on Fire OS up to **PS7718.5826**. Amazon closed it in **PS7719**. A Cube that has updated itself to PS7719 or newer can't be unlocked, and there is no way back. An older version is fine, Setup brings it to the right one.

**The unlock can't be undone and it wipes the Cube.** It can also leave a Cube that no longer starts. That's rare as far as I know, but it's your own risk.

## 1. Block Amazon's updates first
Do this **before the Cube is plugged in for the first time**. A new Cube can join your Wi-Fi by itself if Amazon knows your Wi-Fi password.

Block these six addresses in your router, in Pi-hole, or with a DNS service like NextDNS that your router uses:

```
d1s31zyz7dcc2d.cloudfront.net
d1s31zyz7dcc2d.cloudfront.prod.ota-cloudfront.net
amzdigital-a.akamaihd.net
amzdigitaldownloads.edgesuite.net
softwareupdates.amazon.com
updates.amazon.com
```

- In most routers this is called *website filter*, *URL filter*, *parental controls* or *blocklist*. Block both http and https if it asks.
- **The rest of the internet stays on.** The Cube needs it to sign in to your Amazon account.
- **Check that it works:** with your phone on the same Wi-Fi (mobile data off), open `https://softwareupdates.amazon.com`.
  - *Can't connect*, *site not found* or your router's own block page: the block works.
  - *Website Temporarily Unavailable*, *403* or *Forbidden*: that is Amazon answering, so the block does **not** work yet.
- Some routers only filter the devices you pick, so make sure the Cube is covered too.
- You can take the block off again when Tesseract VP is installed. It switches Amazon's updates off on the Cube itself.

## 2. Start the Cube
1. Plug it in and go through Amazon's setup screens: remote, network, your Amazon account.
2. **If it hangs on "Checking for updates" or says it can't update:** that's your block doing its job. Hold **Back + Menu** together for about 3 seconds until a voice starts to read the screen (VoiceView). That gets you past it. Finish the setup, then switch VoiceView off in **Settings › Accessibility**.
3. On the home screen open **Settings › My Fire TV › About** and look at the Fire OS version:
   - **PS7718.5826 or older:** good, go on.
   - **PS7719 or newer:** stop here. This Cube can't be unlocked. If you can, return it.
4. In the same **About** list, click the Cube's name seven times. **Developer options** now appears under **My Fire TV**. Open it and turn on **ADB debugging**.
5. Write down the Cube's address, under **About › Network**. It looks like `192.168.1.50`.

## 3. Get Setup ready
1. On the PC, download **[Tesseract VP Setup](https://github.com/Javbomb/tesseract-vp/releases/download/nightly/Tesseract-VP-Setup.exe)** and run it. This is the Nightly one, on purpose: it has fixes for the unlock that the Stable doesn't have yet.
   - Windows may say it *protected your PC*, because the program isn't known to it. Choose **More info › Run anyway**.
   - Norton and other virus scanners may stop it as well. If you downloaded it from the link above, allow that one file. Don't switch your virus scanner off.
2. When Setup asks for Google's **platform-tools**, say yes. It can't talk to the Cube without them.
3. Get the **unlock file**, `gazelle_unlock_v1.5.tar.gz` or newer. It's at the bottom of the first post [here](https://xdaforums.com/t/unlock-magisk-twrp-firetv-3nd-gen-cube-gazelle-ps7718.4800530/). It was made by Pro-me3us, so it isn't included in Setup, and that's deliberate. **You only need the file, not the instructions there.** Leave it in your **Downloads** folder and don't unpack it.
   - If it disappears again, Windows Security has removed it. Get it back under **Virus & threat protection › Protection history › Allow on device**.
4. **Only if your Cube is older than PS7718.5826:** Setup downloads Amazon's update (867 MB) from one of the addresses you've just blocked. Allow `d1s31zyz7dcc2d.cloudfront.prod.ota-cloudfront.net` for the **PC only**, or do it this way: unplug the Cube, take that one address off the block, press **New Cube › Download the PS7718.5826 update**, wait until it's done, block the address again and plug the Cube back in.
5. Press **Find Cubes**, or type the Cube's address.
6. The TV asks to allow USB debugging. Tick **Always allow from this computer**, then **Allow**.

## 4. Unlock and install, with one button
Open the tab **New Cube**. Tick what you want, then press **Set up a new Cube: backup, unlock and install**, and confirm.

The ticks can be changed later, except **Back up and restore app logins too**: after the wipe it's too late for that one. If you're not sure, leave them as they are. One to know: with **Appstore** ticked you can't install new apps on the Cube until you untick it.

Setup now does six things in a row. Keep the TV on, you're needed at 4 and 5.

| | What Setup does | What you do |
| --- | --- | --- |
| 1 | Checks the Cube | Nothing |
| 2 | Puts the unlock files on it | Nothing, or choose the file if it asks |
| 3 | Backs up your apps and settings to **Documents › Tesseract VP › backups** on the PC | Nothing. If you had things on the Cube you want back, read what it says it saved |
| 4 | Restarts the Cube | When the TV asks, tick **Always allow from this computer** and press **Allow** |
| 5 | Unlocks it. The Cube wipes itself and starts like new | Go through Amazon's screens again, turn **ADB debugging** back on, press **Allow** again (all as in step 2) |
| 6 | Brings Fire OS to PS7718.5826 if it's older (5 to 15 minutes), installs Tesseract VP, puts your backup back | Nothing. Keep the Cube plugged in |

- **The unlock can take 15 minutes or more** before anything seems to happen. Don't unplug the Cube, don't press **Stop** and don't close Setup. It can still start late.
- Red lines like `PHYSICAL_ENDPOINT_FAIL` or `HARD_POWER_REQUIRED=YES` are normal. The line that counts is **Root confirmed; the unlock script ran.**
- After the wipe Setup waits up to an hour for you.
- **If Magisk opens on the TV:** press **OK**, then **Next**. Leave *Recovery Mode* unticked, choose **Direct install** and let it restart. Setup waits for it.

> **Once the Cube has wiped itself, never press *Set up a new Cube* or *Unlock and root this Cube* again, whatever happens after that.** The unlock is done then. A second one can break the Cube for good. If something stops after the wipe, go to [Setup stopped after the wipe](#setup-stopped-after-the-wipe).

When Setup says **One-button setup finished**, restart the Cube once.

## 5. Your first film
Open `http://` + the Cube's address + `:8090` in a browser on your phone or PC, for example `http://192.168.1.50:8090`. That's the control page. [[Your first film|Your-first-film]] shows the few settings to start with, and [[Sound]] is for people with an AV receiver.

To move from the Nightly to the Stable later, see [[Updates and roll back|Updates-and-roll-back]].

---

## If Setup stops
First ask yourself one thing: **has the Cube wiped itself?** It has if you had to go through Amazon's first setup a second time.

### Setup stopped before the wipe
Nothing has been unlocked in these cases. Fix what it says, then press **Set up a new Cube** again.

| Setup says | What to do |
| --- | --- |
| **Can't reach the Cube** | Is ADB debugging on? Same network? Has the address changed? Then look at the TV, it may be asking to allow the PC. |
| **unauthorized** or **this PC was not allowed in time** | On the TV tick **Always allow from this computer**, then **Allow**. If the question doesn't come, turn ADB debugging off and on again. |
| **...is newer than PS7718.5826** | This Cube can't be unlocked. Don't try it. |
| **No gazelle_unlock file found**, or **is too old** | The unlock file isn't in Downloads, was unpacked or removed, or is an old one. See step 3. |
| **Only ... GB free** or **Not enough space** | Remove some apps or files from the Cube. |
| **The /sdcard copy came back empty or incomplete** | Check the Cube's network, a cable is best, and try again. |
| **The Cube never went offline** or **did not come back in time** | Unplug the Cube for 5 seconds, wait for the home screen and allow the PC on the TV. |
| **The Cube answers root, but Magisk is not installed** | That root is only borrowed for the backup. Restart the Cube. |
| **The temporary root did not take, so the unlock did NOT run** | Restart the Cube, leave it on the home screen for a few minutes. It can take a few tries. |

**These three are different. Don't press anything yet:**

| Setup says | What to do |
| --- | --- |
| **Could not confirm the unlock ran** | Leave the Cube alone for 20 minutes and watch the TV, the unlock can still start. If the Cube wipes itself, go on below. If not, open the log Setup names and search for `TESSERACT-UNLOCK-BEGIN`. **Not there:** restart the Cube and try again. **There:** ask first. |
| **An unlock was already started on this Cube** | Don't run it again. Ask first. |
| **The unlock tool stopped without restarting the Cube** | Don't restart the Cube and don't run it again. Ask first. |

### Setup stopped after the wipe
The unlock is done. **Never press *Set up a new Cube* or *Unlock and root this Cube* again.** Do the rest by hand, in this order:

1. Finish Amazon's setup on the TV, turn **ADB debugging** on and allow the PC (step 2). In Setup press **Find Cubes**, the Cube may have a new address.
2. **Magisk:** on the TV open **Settings › Applications › Manage Applications › Magisk › Launch Application**. Press **OK**, then **Next**. Leave *Recovery Mode* unticked, choose **Direct install** and let it restart.
3. **Older Fire OS than PS7718.5826:** press **New Cube › Update to PS7718.5826**. Keep the Cube plugged in for the 5 to 15 minutes it takes.
4. Press **Install › Install or update Tesseract VP**.
5. Press **Apps & Restore › Restore the backup**.
6. Restart the Cube.

| Setup says | What to do |
| --- | --- |
| **did not answer within 60 minutes**, or **did not return with a verified identity** | The Cube probably has a new address, or the PC isn't allowed yet. Start at 1. |
| **No root yet**, **not rooted yet** or **Magisk root was still not ready after 20 minutes** | Start at 2. |
| **The installed Magisk APK is not a flashable recovery package** | Open the **Magisk** app on the Cube once and let it finish. Then 3. |
| **The download could not start** or **The update file isn't there** | Your block also covers the PC. See step 3 of the guide, point 4. Then 3. |
| **This Cube needs Fire OS PS7718.5826** | 3, then 4. |
| The update to PS7718.5826 stops, or the Cube isn't back after 25 minutes | Don't unplug it. Ask first. |

### Other things
**The remote won't pair after the wipe:** hold **Home** for about 10 seconds. If that doesn't help, hold **Left + Back + Menu** for about 12 seconds, take the batteries out and put them back, then hold **Home** again. The Fire TV app on your phone works as a remote too.

**The Cube has a new address after the wipe:** Setup looks for it by itself. If it doesn't find it, type the new one from **About › Network**.

**Still stuck?** Ask in the [forum thread](https://www.avsforum.com/threads/tesseract-vp-my-own-dynamic-tone-mapping-on-a-fire-tv-cube-3-streaming-apps-hdmi-in-free.3357959/) or [open an issue](https://github.com/Javbomb/tesseract-vp/issues/new/choose), and add the newest log. Press **Windows + R** and paste `%APPDATA%\TesseractVP\unlock-logs` for the unlock, or `%APPDATA%\TesseractVP\logs` for everything else. Have a quick look before you post it and take out what you don't want to share.

## Already rooted
You don't need the unlock, and you must not run it again.
1. Get Setup ready as in [step 3](#3-get-setup-ready), without the unlock file.
2. On an older Fire OS than PS7718.5826, press **New Cube › Update to PS7718.5826**. It takes 5 to 15 minutes, and your apps, logins and Kodi stay. Keep the Cube plugged in.
3. Open the tab **Install**, tick what you want and press **Install or update Tesseract VP**.
4. If you have a backup, press **Apps & Restore › Restore the backup**.
5. Restart the Cube.

## Mac or Linux
Setup is for Windows. The easiest way is to borrow a Windows PC for the unlock and the install. After that you don't need one: updates come through the control page.

Without one, you can do it by hand if your Cube is on **exactly PS7718.5826**. An older one needs the Windows Setup. Do steps 1 and 2 above, then [[unlock by hand|Unlock-by-hand]].

If the Cube is already rooted and on PS7718.5826, download [tesseract-vp.zip](https://github.com/Javbomb/tesseract-vp/releases/download/nightly/tesseract-vp.zip), unzip it and run:

```bash
bash install.sh 192.168.1.50
```

with your Cube's address.

## Removing it
- **Go back to the version before:** see [[Updates and roll back|Updates-and-roll-back]].
- **Remove Tesseract VP:** Setup's tab **Manage › Uninstall Tesseract VP**, then restart the Cube. There are ticks for the settings, the Fire OS tweaks and the parts you added, such as Kodi FEL. The Cube stays unlocked.
- **Remove Setup from the PC:** Windows **Settings › Apps**. Your Cubes keep running.

*Thanks to Pro-me3us for the unlock.*
