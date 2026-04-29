### Reference 2.1 - Satisfactory startup steps, each time

## ALVR version:

1. Make sure Quest 3 and PC are on the same network, even if the PC connects via Ethernet.
2. Open the ALVR app on Quest 3. Wi-Fi needs to be on for this, even when using cable.
3. Start Steam independently on Linux Mint.
4. Launch ALVR on PC.
5. Connect the cable from PC to the Quest 3.
6. In ALVR Dashboard on Mint, slide **Wired Connection** to **ON**, if not already.
7. In Quest 3, click the **USB Detected** notification. This should now launch SteamVR in the headset. Otherwise launch it using ALVR Dashboard on Mint.
8. From SteamVR in-headset, launch **Satisfactory**.
9. Using the mouse, open your save file or create a new one and load into the world.
10. Pause using the Escape key, alt-tab to the Terminal, and paste in this command:

```bash
SteamAppId=526870 \
SteamGameId=526870 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/526870" \
"$HOME/.steam/steam/compatibilitytools.d/GE-Proton10-17/proton" run \
"$HOME/VRonMint/SatisfactoryVR/uevrNightly01127/UEVRInjector.exe"
```

11. Review UEVR settings if needed.
12. Click **Inject**. Wait a few seconds, and Satisfactory will appear in 3D behind SteamVR’s interface. Use the SteamVR bottom panel to click the Satisfactory app icon.

Et voila.

## Wireless WiVRn version:

> Ensure your Quest 3 and PC are on the same network, ideally with the PC connected via Ethernet cable, and with a 5 or 6 GHz wireless network.

The startup steps are (for Wireless):

- 1) Start the WiVRn app on desktop.
- 2) Start WiVRn on Quest 3.
- 3) Connect to the PC from the headset.
- 4) Enter PIN shown from this screen (this is only necessary the first time, as the apps remember the pairing).
- 5) Start a VR application on the PC.
- 6) Launch **Satisfactory** from the WiVRn dashboard.
- 7) Using the mouse, open your save file or create a new one and load into the world.
- 8) Pause using the Escape key, alt-tab to the Terminal, and paste in this command:

```bash
SteamAppId=526870 \
SteamGameId=526870 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/526870" \
"$HOME/.steam/steam/compatibilitytools.d/GE-Proton10-17/proton" run \
"$HOME/VRonMint/SatisfactoryVR/uevrNightly01127/UEVRInjector.exe"
```

- 9) Review UEVR settings if needed.
- 10) Click **Inject**. Wait a few seconds, and Satisfactory will appear in 3D behind SteamVR’s interface. Use the SteamVR bottom panel to click the Satisfactory app icon.

Et voila, aussi!

## Cabled WiVRn version:

With everything disconnected and apps closed:

- 1) Start WiVRn dashboard on desktop
- 2) Connect the cable from PC to Quest 3
- 3) In headset, click the USB Detected notification. A file manager window should appear on the desktop.
- 4) Launch the WiVRn app in-headset; you should see your PC's name there
- 5)Back on desktop WiVRn, click "Connect (wired)" next to USB.
- 6) Launch **Satisfactory** from the WiVRn dashboard.
- 7) Using the mouse, open your save file or create a new one and load into the world.
- 8) Pause using the Escape key, alt-tab to the Terminal, and paste in this command:

```bash
SteamAppId=526870 \
SteamGameId=526870 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/526870" \
"$HOME/.steam/steam/compatibilitytools.d/GE-Proton10-17/proton" run \
"$HOME/VRonMint/SatisfactoryVR/uevrNightly01127/UEVRInjector.exe"
```

- 9) Review UEVR settings if needed.
- 10) Click **Inject**. Wait a few seconds, and Satisfactory will appear in 3D behind SteamVR’s interface. Use the SteamVR bottom panel to click the Satisfactory app icon.

Et voila, aussi aussi!

---
## *Navigation*

Next Page: [UEVR Game Tutorial 2 - GTA San Andreas Definitive Edition](UEVR-Game-Tutorial-2-GTA-San-Andreas-Definitive-Edition)

[← Back to Contents page](VR-on-Linux-Mint-v1.1)