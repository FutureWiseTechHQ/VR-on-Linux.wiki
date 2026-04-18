### UEVR Game Tutorial 2 – GTA San Andreas Definitive Edition

Represents a typical UEVR game that only needs UEVR injection and no additional mods.

## Step 0: Install the game

Launch and run the game one time in flatscreen. Make sure it’s working.

Now for the VR steps.

Right-click GTA San Andreas in your Steam Library on desktop and click **Properties → Updates**.

There, you’ll find the App ID, which I’ve included in the long command for `SteamAppId=`, `SteamGameId=`, and the line that starts with `STEAM_COMPAT_DATA_PATH=`.

Do this for each UEVR game you want to play. The rest of the command is mostly the same each time.

This assumes your default compatibility tool in `Steam → Settings → Compatibility` is set to **Proton Experimental**, and that you don’t add anything or change any settings in GTA’s properties.

## Install .NET 6.x into the GTA prefix using the Proton version you plan to try first

First, copy `windowsdesktop-runtime-6.0.25-win-x64.exe` into `~/VRonMint/` for use across UEVR games.

Second, do the same for `uevrNightly01127.zip`, then extract it:

```bash
unzip ~/VRonMint/uevrNightly01127.zip -d ~/VRonMint/uevrNightly01127/
```

Now install .NET 6.x into GTA SA’s compat folder:

```bash
SteamAppId=1547000 \
SteamGameId=1547000 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/1547000" \
"$HOME/.steam/debian-installation/steamapps/common/Proton - Experimental/proton" run \
"$HOME/VRonMint/windowsdesktop-runtime-6.0.25-win-x64.exe"
```

The Microsoft Windows Desktop Runtime installer will come up. Click **Install**. Once it’s done, click **Close**.

## Launch and inject

Use [Reference 1.1 – Connect Quest 3 to SteamVR over cable using ALVR](Reference-1.1-Connect-Quest-3-to-SteamVR-over-Cable-Using-ALVR) to get into SteamVR on your Quest 3.

Launch **GTA San Andreas Definitive Edition**.

On very first launch, you’ll have to look at the desktop to complete setup, such as language selection. It will probably crash. That’s fine — just launch it again.

Now alt-tab to the Terminal on Linux and run:

```bash
SteamAppId=1547000 \
SteamGameId=1547000 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/1547000" \
"$HOME/.steam/debian-installation/steamapps/common/Proton - Experimental/proton" run \
"$HOME/VRonMint/uevrNightly01127/UEVRInjector.exe"
```

In UEVR:

- select **OpenXR** as the runtime
- make sure **Nullify VR plugins** is **OFF**
- tick **VR_GhostingFix**
- click **Inject**

After a few seconds, GTA San Andreas Definitive Edition will open in the background. Use SteamVR’s bottom panel to switch to it.

I found that setting SteamVR’s resolution to **300%** worked well for GTA SA DE, and in-game graphics set to **High**.

With default graphics settings, everything looked a little shiny in a weird way. I turned a bunch of the lower graphics options **OFF**, and that made the strange reflectiveness go away. I also turned **Clouds** down to **Volumetric** instead of the highest setting.

Try it out and find what gives you the best visual experience.

---
### *Navigation*
[← Back to Contents page](VR-on-Linux-Mint-v1.1)