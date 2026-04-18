### Reference 2.1 - Satisfactory startup steps, each time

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

---
## *Navigation*

Next Page: [UEVR Game Tutorial 2 - GTA San Andreas Definitive Edition](UEVR-Game-Tutorial-2-GTA-San-Andreas-Definitive-Edition)

[← Back to Contents page](VR-on-Linux-Mint-v1.1)