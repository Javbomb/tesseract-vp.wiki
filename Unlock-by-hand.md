This page is for a **Mac or Linux** PC. On Windows, [[Tesseract VP Setup|Installing]] does all of this for you.

It only works for a Cube on **exactly PS7718.5826**. An older one has to be brought to that version afterwards, and only the Windows Setup does that. PS7719 and newer can't be unlocked.

Do steps 1 and 2 of [[Installing]] first: Amazon's updates blocked and the Cube set up.

> The unlock can't be undone, wipes the Cube, and can leave a Cube that no longer starts. It's your own risk. **Never run it twice.**

You need [tesseract-vp.zip](https://github.com/Javbomb/tesseract-vp/releases/download/nightly/tesseract-vp.zip), unzipped, Google's [platform-tools](https://developer.android.com/tools/releases/platform-tools) (`adb`) and the unlock file `gazelle_unlock_v1.5.tar.gz` or newer, from the bottom of the first post [here](https://xdaforums.com/t/unlock-magisk-twrp-firetv-3nd-gen-cube-gazelle-ps7718.4800530/). It was made by Pro-me3us. Don't unpack it. In the commands below, use your Cube's address and the name of your file.

**1. Connect, and allow the PC on the TV**

```bash
adb connect 192.168.1.50:5555
```

**2. Save what you want to keep.** The Cube is wiped. This saves your own apps and files (Kodi too), but not the logins of your apps. In the unzipped folder:

```bash
bash backup.sh 192.168.1.50
```

Look at the size it says it saved before you go on. On a Mac, if it shows an error there instead, check that `sdcard.tar` in the backup folder isn't empty.

**3. Copy the unlock file to the Cube**

```bash
adb -s 192.168.1.50:5555 push gazelle_unlock_v1.5.tar.gz /data/local/tmp
```

**4. Open a shell on the Cube.** The prompt changes to `gazelle:/ $`. Everything up to step 7 is typed here.

```bash
adb -s 192.168.1.50:5555 shell
```

**5. Unpack it.** Lines with *Permission denied* for `chown` are normal.

```bash
tar -xzvf /data/local/tmp/gazelle_unlock_v1.5.tar.gz -C /
```

**6. Get temporary root.** This can take 15 minutes or more.

```bash
/data/local/tmp/gazl_ghostlock
```

- It worked when the prompt ends in `#` instead of `$`.
- If the Cube restarts or the connection drops, nothing was changed. Wait until it's back, do step 4 and then this one again. Only try once per start of the Cube.

**7. Unlock.** Only when the prompt ends in `#`, and **only once**.

```bash
/data/local/tmp/gazl_unlock.sh
```

The Cube restarts by itself, wipes itself and comes back with Amazon's first setup. Don't unplug it. *Terminated* at the end is normal.

If it says **Cache partition is in use**, it stopped before it changed anything: Amazon was downloading an update. Check your block, restart the Cube and go back to step 4. For anything else, don't run it again.

**8. Set the Cube up again.** Go through Amazon's screens, turn **ADB debugging** back on and allow the PC. If the **Magisk** app wants to finish its setup, press **OK**, then **Next**, leave *Recovery Mode* unticked, choose **Direct install** and let it restart.

**9. Install Tesseract VP and put your backup back**

```bash
bash install.sh 192.168.1.50
bash restore.sh 192.168.1.50
```

Restart the Cube once.

If something doesn't look like this, stop and ask before you go on. [[Installing]] says where.
