
## 12. If ALVR is acting weirdly, consistently, reset its config

If pairing, video, or controls act bizarrely:

- Close ALVR, SteamVR, and Steam
- Restart the PC and relaunch everything to see if that fixes it
- Otherwise delete `session.json` found in `~/.config/alvr`
- Relaunch ALVR Dashboard and re-pair the Quest 3

## 13. If wireless graphics quality still looks significantly worse than PCVR with Quest 3 on Windows, use ALVR cabled

> But **try** applying ALVR and SteamVR settings from [Reference 1.2 Best quality ALVR and SteamVR Settings](Reference-1.2-Best-quality-ALVR-and-SteamVR-Settings) first!

ALVR has a wired USB mode. USB 2.0 works, but 3.0+ is better.

Cabled ALVR supports a higher bandwidth than wireless, and is said to be the more stable and robust cabled solution compared to an alternative Quest-3-to-Linux-PC solution called WiVRn.

> Note: WiVRn isn’t included in v1.1 of this guide due to the warnings reported with Nvidia GPUs and the time it would have taken to test it. But I will give it a shot and if it works, I'll include it in a future version of this guide.

## ALVR Cabled Installation Instructions

Pair your Quest 3 with your Meta Horizon mobile app if you have not already.

Then enable Developer Mode in the app for the Quest 3:

`Meta Quest 3 dropdown arrow → Headset Settings → Developer Mode → On`

Now install ADB on Linux Mint:

```bash
sudo apt update
sudo apt install android-sdk-platform-tools
```

Then run:

```bash
adb kill-server
adb start-server
adb devices
```

If `adb devices` says **no permissions (missing udev rules?)**, do the following:

```bash
sudo apt update
sudo apt install android-sdk-platform-tools android-sdk-platform-tools-common
sudo usermod -aG plugdev $LOGNAME
```

Now log out of Mint and log back in.

After logging back in, run:

```bash
id
```

It will show if your user is now part of the `plugdev` group.

Now restart the ADB server:

```bash
adb kill-server
adb start-server
adb devices
```

If it still says no permissions:

1. Disconnect the Quest 3 from its cable.
2. Reboot the PC.
3. Run:

```bash
adb kill-server
adb start-server
```

That **must** say daemon started successfully.

Now connect the Quest 3 via cable, click the **USB Detected** notification, allow the connection from inside the headset, and return to the in-headset ALVR app.

Now check it’s working with:

```bash
adb devices
```

You should now see a serial number followed by `device`.

Quit and relaunch the ALVR desktop app.

In the dashboard:

- under Wireless Devices, remove the Quest 3’s entry to ensure it does not connect wirelessly
- set **Wired Connection** to **ON**
- click **Launch SteamVR** if you haven't already enabled auto-connect in ALVR settings.

This will automatically launch Steam, SteamVR, and connect the Quest 3 to it.

Now desktop viewing is possible as well.

Test out a SteamVR native game now, such as Ragnarok, which for me went to a black screen after launch using the wireless connection. Keep graphics settings in Steam and ALVR the same as before for now.

For me, Ragnarok still failed after the intro graphic and still went to a black screen. I fixed it by going to:

`Steam → Ragnarok → Right-click → Properties → Compatibility → Proton 9.0`

So the lesson for each SteamVR native game you try is: **try different compatibility options until it works**.

### SteamVR games tested using Reference 1.2 settings

- Beat Saber
- Ragnarok (Proton 9.0)
- Bootstrap Island
- Half-Life 2: VR Mod
- Paradiddle (Proton 9.0 with `prev_version`)
- WRATH: Aeon of Ruin VR – Brutal Edition

---
## *Navigation*

Next Page: [Reference 1.1 Connect Quest 3 to SteamVR over Cable Using ALVR](Reference-1.1-Connect-Quest-3-to-SteamVR-over-Cable-Using-ALVR)

[← Back to Contents page](VR-on-Linux-Mint-v1.1)