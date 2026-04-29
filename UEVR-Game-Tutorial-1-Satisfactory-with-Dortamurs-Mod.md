# UEVR Game Tutorial 1 - Satisfactory with Dortamur’s mod

## Step 0: Install Satisfactory on Steam

Launch the game once in flatscreen to ensure all necessary Steam game/config files/folders are present.

> Note: Save all these files to `~/VRonMint/SatisfactoryVR/` and create this subfolder if needed.

## First, download and configure the Satisfactory Mod Manager Linux app

Go to:

<https://ficsit.app/>

Make it executable:

```bash
chmod +x ~/VRonMint/SatisfactoryVR/SatisfactoryModManager_linux_amd64.AppImage
```

Now launch it:

```bash
~/VRonMint/SatisfactoryVR/SatisfactoryModManager_linux_amd64.AppImage
```

Make sure it works, then close the app without changing anything.

## Second, make this AppImage into a real app

### 1. Make an Applications folder in your home directory

```bash
mkdir -p ~/Applications
```

### 2. Move the AppImage file there

```bash
mv ~/VRonMint/Satisfactory/VR/SatisfactoryModManager_linux_amd64.AppImage ~/Applications
```

### 3. Create a `.desktop` file

```bash
xed ~/.local/share/applications/SatisfactoryModManager.desktop
```

Paste in:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Satisfactory Mod Manager
Comment=Created from official ficsit AppImage
Exec=/home/(YourUsername)/Applications/SatisfactoryModManager_linux_amd64.AppImage
Terminal=false
Categories=Game;
StartupNotify=true
```

Save and close the text editor.

### 4. Make the `.desktop` file executable

```bash
chmod +x ~/.local/share/applications/SatisfactoryModManager.desktop
```

### 5. Extract the icon from the AppImage

If you don’t care about the app having an icon, skip ahead.

1. Copy the AppImage file to a new folder on the Desktop called `SatisfactoryModManagerIconExtraction`.
2. Run:

```bash
cd ~/Desktop/SatisfactoryModManagerIconExtraction/
./Satisfactory*.AppImage --appimage-extract
```

This creates a folder called `squashfs-root`.

Copy the icon image to the default icons storage folder:

```bash
cp squashfs-root/SatisfactoryModManager.png ~/.local/share/icons/SatisfactoryModManager.png
```

### 6. Link to the icon in the `.desktop` file

```bash
xed ~/.local/share/applications/SatisfactoryModManager.desktop
```

Add this line below the `Exec=` line:

```ini
Icon=/home/(YourUsername)/.local/share/icons/SatisfactoryModManager.png
```

### 7. Update the apps database

```bash
update-desktop-database ~/.local/share/applications
```

### 8. Restart Cinnamon

```bash
cinnamon --replace &
```

Now it will appear in the Games category of the Cinnamon Menu and in search with an icon.

Click it to test that it opens.

While open, you can right-click it in the panel/dock and pin it.

Choose **Wait for me to press Apply** for better control. Then click **Get Started**.

## Third, get and install Dortamur’s UEVR Enhancements mod

Either go to:

<https://ficsit.app/mod/UEVREnhancements>

and click **Install** under **Latest Versions**,

**or**

within the Satisfactory Mod Manager, install **UEVR Enhancements by Dortamur** from the list.

Then click **Apply one change** until downloaded and a green **Play Satisfactory** button appears.

## Fourth, get UEVR nightly

Go to:

<https://github.com/praydog/UEVR-nightly/releases>

I’m using **UEVR Nightly 01127**.

Download `uevr.zip`, rename it to `uevrNightly01127.zip`, and extract it:

```bash
unzip ~/VRonMint/uevrNightly01127.zip -d ~/VRonMint/uevrNightly01127/
```

## Fifth, download the Satisfactory profile for UEVR for Steam

Download this ZIP file to the `SatisfactoryVR` folder:

<https://github.com/dortamur/satisfactory-uevr-enhancements/raw/master/UEVR/FactoryGameSteam-Win64-Shipping.zip>

You can also find it from Dortamur’s Getting Started page:

<https://github.com/dortamur/satisfactory-uevr-enhancements/wiki/Getting-Started>

## Sixth, download the Microsoft .NET runtime

Download this file to the same `SatisfactoryVR` folder:

<https://builds.dotnet.microsoft.com/dotnet/WindowsDesktop/6.0.25/windowsdesktop-runtime-6.0.25-win-x64.exe>

## Seventh, get the known-compatible Proton GE 10-17 release

Download from:

<https://github.com/GloriousEggroll/proton-ge-custom/releases/tag/GE-Proton10-17>

Extract the `GE-Proton10-17.tar.gz` file to the Steam compatibility tools folder:

```bash
tar -xf ~/VRonMint/SatisfactoryVR/GE-Proton*.tar.gz -C ~/.steam/steam/compatibilitytools.d/
```

Exit Steam.

Launch Steam again after at least 30 seconds.

Navigate to `Satisfactory → Right-click → Properties → Compatibility`, force the use of a specific Steam Play compatibility tool, and choose **GE-Proton10-17**.

## Eighth, install the Microsoft .NET runtime into the game prefix

Run:

```bash
SteamAppId=526870 \
SteamGameId=526870 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/526870" \
"$HOME/.steam/steam/compatibilitytools.d/GE-Proton10-17/proton" run \
"$HOME/VRonMint/SatisfactoryVR/windowsdesktop-runtime-6.0.25-win-x64.exe"
```

It may throw some warnings, but it’s been successful if the Microsoft installer window comes up. Click **Install**, let it install, then click **Close**.

## Ninth, test the game, launch UEVR, configure and inject it

If using ALVR, see [Reference 1.1 – Connect Quest 3 to SteamVR over cable using ALVR]([Reference 1.1 - Cabled ALVR Startup Steps Each Time](Reference-1.1-Cabled-ALVR-Startup-Steps-Each-Time)) to get connected to in-headset SteamVR. Then launch Satisfactory from Quest 3’s SteamVR.

If using WiVRn, refer to one of the following to get started and WiVRn launched:

- [Reference 2.1 - Wireless WiVRn Connection Steps, Every Time](Part-2-WiVRn-Setup-and-Usage#reference-21-wireless-wivrn-connection-steps-every-time)
[Cabled WiVRn Setup and Usage](https://github.com/FutureOnVR/VR-on-Linux-Mint/wiki/Cabled-WiVRn-Setup-and-Usage)
- [Reference 2.3 - Cabled WiVRn Connection Steps Each Time](Cabled-WiVRn-Setup-and-Usage#reference-23---cabled-wivrn-connection-steps-each-time)

Let it compile shaders, or skip for now.

In game:

- go to **Options → Video**
- set it to **DirectX 11**
- set the graphics preset to **High** to begin with

Fully exit the game.

Launch the game again.

Load a save game or start a new game and wait until you are in the world.

It will say **Ready for UEVR injection** in the top right.

Now alt-tab to the Terminal on Linux and run:

```bash
SteamAppId=526870 \
SteamGameId=526870 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/526870" \
"$HOME/.steam/steam/compatibilitytools.d/GE-Proton10-17/proton" run \
"$HOME/VRonMint/SatisfactoryVR/uevrNightly01127/UEVRInjector.exe"
```

This opens the UEVR injector app.

In UEVR:

1. Click **Import config**.
2. Browse to `home → your username → VRonMint → Satisfactory`.
3. Select `FactoryGameSteam-Win64-Shipping.zip`.
4. Select **OpenXR** as the runtime.
5. Make sure **Nullify VR plugins** is **OFF**.
6. Scroll down and tick **VR_GhostingFix**.
7. Click **Inject**.

After a few seconds, Satisfactory will open in the background. Use SteamVR’s bottom panel to switch to it.

Also, if using ALVR, ensure SteamVR resolution is set to roughly **150–250%**, and Satisfactory in-game graphics are set to **High** or **Ultra** if your performance allows.

If using WiVRn, see [Reference 2.2: Best Graphics settings for WiVRn Gaming](Part-2B-Cabled-WiVRn-Setup-and-Usage#reference-22-best-graphics-settings-for-wivrn-gaming) for the best graphical settings.


Enjoy.

## Tenth

Once stable, **experiment with switching in-game graphics settings back to DirectX 12**. DipiVR says he got a lot **better performance** using DX12 in Satisfactory.

---
## *Navigation*

Next Page: [Reference 2.1 - Satisfactory Startup Steps Each Time](Reference-2.1-Satisfactory-Startup-Steps-Each-Time)

[← Back to Contents page](VR-on-Linux-Mint-v1.1)