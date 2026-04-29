### UEVR Game Tutorial 2 - GTA San Andreas Definitive Edition

Represents a typical UEVR game that only needs UEVR injection and no additional mods.

## Step 0: Install the game

Launch and run the game one time in flatscreen. Make sure it’s working.

Now for the VR steps.

Right-click GTA San Andreas in your Steam Library on desktop and click **Properties → Updates**.

There, you’ll find the App ID, which I’ve included in the long command for `SteamAppId=`, `SteamGameId=`, and the line that starts with `STEAM_COMPAT_DATA_PATH=`.

Do this for each UEVR game you want to play. The rest of the command is mostly the same each time.

This assumes your default compatibility tool in `Steam → Settings → Compatibility` is set to **Proton Experimental**, and that you don’t add anything or change any settings in GTA’s properties.

## Install .NET 6.x into the GTA prefix using the current Proton version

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

If using ALVR, use [Reference 1.1 – Connect Quest 3 to SteamVR over cable using ALVR](Reference-1.1-Connect-Quest-3-to-SteamVR-over-Cable-Using-ALVR) to get into SteamVR on your Quest 3.

If using WiVRn, refer to one of the following to get started and WiVRn launched:

- [Reference 2.1: Wireless WiVRn Connection Steps, Every Time](Part-2-WiVRn-Setup-and-Usage#reference-21-wireless-wivrn-connection-steps-every-time)
- [Reference 2.3 - Cabled WiVRn Connection Steps Each Time](Part-2B-Cabled-WiVRn-Setup-and-Usage#reference-23---cabled-wivrn-connection-steps-each-time)

Next, launch **GTA San Andreas Definitive Edition**.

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

For ALVR (which uses SteamVR), I found that setting SteamVR’s resolution to **300%** worked well for GTA SA DE, and in-game graphics set to **High**.

For WiVRn, use the best graphical settings found here: [Reference 2.2: Best Graphics settings for WiVRn Gaming](VR-on-Linux-Mint/wiki/Part-2B-Cabled-WiVRn-Setup-and-Usage#reference-22-best-graphics-settings-for-wivrn-gaming)

With default graphics settings, everything looked a little shiny in a weird way. I turned a bunch of the lower graphics options **OFF**, and that made the strange reflectiveness go away. I also turned **Clouds** down to **Volumetric** instead of the highest setting.

Try it out and find what gives you the best visual experience.

# How To Try Different Proton / Proton-GE versions:

You could also try modifying which version of Proton is used in the command to launch UEVRInjector.exe 
One source to get an idea of which proton versions others have successfully used to get the game running, at least flatscreen on their (different distros of) Linux systems is:

<https://www.protondb.com/>

..where you can search for the game to get an idea of the consensus of the most commonly used proton/proton-GE version used.

### Important Note

> Changing compatibility options (such as Proton version) in Steam DOES apply to WiVRn as well. It's only SteamVR that doesn't. The rest of Steam proper, does.

The reliable way to ensure things work as expected when switch proton versions for a game is (for example with Proton 9.0):
- 1. In Steam, set GTA San Andreas Definitive Edition to Proton 9.0 in Properties > Compatibility.
- 2. Reinsatll the Microsoft .Net 6.x runtime using the proton version of your choice. 

In this case, the command would be:

```bash
SteamAppId=1547000 SteamGameId=1547000 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/1547000" \
"$HOME/.steam/debian-installation/steamapps/common/Proton 9.0 (Beta)/proton" run \
"$HOME/VRonMint/windowsdesktop-runtime-6.0.25-win-x64.exe"
```

*..Adapt the command to fit your chosen proton version.*

- 3. In your injector command, also change the Proton path to Proton 9.0.

To find the path to Proton 9.0’s installation folder, in Steam Library, ensure “Tools” is checkmarked, then right-click Proton 9.0: Manage: Browse Local Files.

In that folder will be the main executable for Proton 9.0 called simply “proton”.

For me, for some reason my Proton 9.0 (Beta) installation folder was installed on my second nvme drive, at:

'/mnt/1TBnvme/SteamLibrary/steamapps/common/Proton 9.0 (Beta)/'

Therefore, my new UEVRInjector.exe launch command that I Alt-tab and enter in the terminal when ready to inject a game into UEVR, for GTA SA DE, would be:

```bash
SteamAppId=1547000 SteamGameId=1547000 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/1547000" \
"/mnt/1TBnvme/SteamLibrary/steamapps/common/Proton 9.0 (Beta)/proton" run \
"$HOME/VRonMint/uevrNightly01127/UEVRInjector.exe"
```

If GTA were to be launched by Steam with Proton 9.0, but you inject with Experimental, you are mixing runtimes. Sometimes that still works, but it is not the clean setup and can absolutely be a source of weird detection/injection issues. 

**Matching the injector Proton to the game Proton is the safer approach.** 

A similar principle applies to the Microsoft .NET 6.x runtime - it might work just fine as-is, but it’s the path-of-least-error to do step 2 above, for each new version of proton you want to try, to avoid any potential issues.

## Proton GE Versions:

If you want to make use of a GE-Proton version, to try and see if one of those would be any better, you can download any version at: 
 
<https://github.com/GloriousEggroll/proton-ge-custom/releases>

Download the ‘GE-Proton(VersionNumber).tar.gz’ file to your ~/VRonMint/ folder, and extract it using the Terminal to the already-existent steam compatibility tools folder, using command:

```bash
tar -xf ~/VRonMint/GE-Proton(VersionNumber).tar.gz -C ~/.steam/steam/compatibilitytools.d/

```bash
SteamAppId=1547000 SteamGameId=1547000 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/1547000" \
"$HOME/steam/steam/compatbilitytools.d/GE_Proton10-34/proton" run \
"$HOME/VRonMint/SatisfactoryVR/uevrNightly01127/UEVRInjector.exe"
```

That should be more than sufficient to get the principle of using UEVR on Linux Mint with ALVR and a 5080 GPU or similar Nvidia card. But, as a bonus, here’s a step-by-step guide to getting Resident Evil 2 Remake working on Linux Mint 22.3 + ALVR + Nvidia 5080...


---
## *Navigation*

Next Page: [UEVR Game Tutorial 3 - Resident Evil 2 (Remake)](UEVR-Game-Tutorial-3-Resident-Evil-2-Remake)

[← Back to Contents page](VR-on-Linux-Mint-v1.1)