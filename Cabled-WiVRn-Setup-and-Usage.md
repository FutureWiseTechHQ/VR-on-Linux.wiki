# Cabled WiVRn Setup and Usage

> Recommended: A cable and PC port with at least 5GBps throughput.

Try cabled WiVRn if your WiFi setup between PC, Quest 3, and nearest WiFi point, is less than ideal, or you're experiencing poor motion smoothness and/or poor graphics quality with the wireless version.

> This page's tutorial assumes you've already actioned all the steps in the wireless WiVRn tutorial.

# Only Do These Steps If you have NOT set up ALVR before:

## 1) Install ADB on Linux Mint, if not installed already

```bash
sudo apt update
sudo apt install android-tools-adb android-tools-fastboot
```

> If Terminal response says adb and fastboot are already the newest version, and set to manually installed, then you already installed them during the ALVR setup portion of this Guide, and can probably skip the rest of this section, resuming at "Next: Do These Steps In Any Case" below).

## 2) Enable Developer Mode for the Quest 3 if you haven't already

Use the Meta Horizon app on your phone and make sure Developer Mode is enabled for the headset.

> If you already followed the cabled ALVR setup steps in this guide, your Quest 3 is already in Developer Mode.

## 3) Connect the Quest 3 to PC via cable

> Make sure it's at least USB 3.0 with at least 5Gbps throughput in terms of cable and PC port. Avoid the front panel, generally.

## 4) Initial connection steps

- Start WiVRn dashboard on desktop
- Connect the cable
- Allow USB debugging / click the USB Detected notification in-headset
- Optional if needed: Check the Quest 3 is detected with Terminal command "adb devices" - should be listed there as "device" rather than "unauthorized"
- Launch the WiVRn app in-headset; you should see your PC's name there
- Back on desktop WiVRn, click "Connect (wired)" next to USB. If successful, you'll see a grid of games in your headset and the desktop WiVRn dashboard will show, under Headset Status, "Headset : Meta Quest 3 : Disconnect".
- Optional: Turn off Wi-Fi on the Quest 3 and return to WiVRn app. It will still work. 

### Now sort audio:

- Launch pavucontrol from the Cinnamon Menu, aka "PulseAudio Volume Control".
- Click the Output devices tab and click the green tick to the right of the WiVRn entry.
- Optionally check the Input Devices tab and set it to WiVRn in the same way, if needed.

### Now put your headset on and test a game / some games

Native SteamVR games tested:

- Beatsaber
- Ragnarok
- Bootstrap Island
- Wrath: Aeon of Ruin VR - Brutal Edition

Once you've confirmed everything functions, optimise the graphics:

## Reference 2.2: Best Graphics settings for WiVRn Gaming

- Launch WiVRn in headset
- Ensure you're not connected to PC from the Quest 3 app
- Motion-controller-click Post Processing and set both OpenXR options to Quality

Now click Settings, and ensure the following:

- Refresh rate: 90
- Render resolution: Slide all the way to the right (max) which is 150%
- Leave Foveated encoding at default (50%)
- Code: AV1, 10-bit
- Slide Bitrate all the way to the right (200Mb/s)
- Enable High power mode
- Optionally keep microphone enabled
- Deselect hand and body tracking if not needed

> Now, test a graphically demanding game and notice the difference! Huge difference for me testing Bootstrap Island before and after applying these settings!

If you encounter any instability, experiment with lower bitrates and if still not stable, try changing the codec.

## Reference 2.3 - Cabled WiVRn Connection Steps Each Time

With everything disconnected and apps closed:

- Start WiVRn dashboard on desktop
- Connect the cable from PC to Quest 3
- In headset, click the USB Detected notification. A file manager window should appear on the desktop.
- Launch the WiVRn app in-headset; you should see your PC's name there
- Back on desktop WiVRn, click "Connect (wired)" next to USB. 

> If successful, you'll see a grid of games in your headset and the desktop WiVRn dashboard will show, under Headset Status, "Headset : Meta Quest 3 : Disconnect".

- Optional: Turn off Wi-Fi on the Quest 3 and return to WiVRn app. It will still work.
- Play!

## Reference 2.4: WiVRn in-game usage guide

Copied from the previous page, for convenience...

> To **MOVE any WiVRn windows**, in-headset, point your touch controller at it, hold the grab button, and move it.

> To **open the WiVRn menu while in game**, click in both thumbsticks.

> To **quit the current game** from the WiVRn menu, open it and click the red "X" on the first screen.

## 5) UEVR modded games

See [UEVR Guide for Linux VR](UEVR-Guide-for-Linux-VR) and replace each "ALVR" reference with WiVRn.

## 6) Getting a thin and tall overlay, useful for streamers

See [How to Add and Pin a Window in game using WayVR](How-to-Add-and-Pin-a-Window-in-game-using-WayVR) for the full WayVR usage guide, including notes specific to WiVRn, which gives much more functionality than ALVR does!

---
## *Navigation*

Next Page: [How to Add and Pin a Window in game using WayVR](How-to-Add-and-Pin-a-Window-in-game-using-WayVR)

[← Back to Contents page](VR-on-Linux-Mint-v1.2)