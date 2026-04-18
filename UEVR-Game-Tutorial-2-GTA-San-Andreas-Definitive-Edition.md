### UEVR Game Tutorial 2 – GTA San Andreas Definitive Edition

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

## A note on trying different proton versions for best fit experimentation:

You could also try modifying which version of Proton is used in the command to launch UEVRInjector.exe 
One source to get an idea of which proton versions others have successfully used to get the game running, at least flatscreen on their (different distros of) Linux systems is <https://www.protondb.com/>
..where you can search for the game to get an idea of the consensus of the most commonly used proton/proton-GE version used.

The reliable way to ensure things work as expected when switch proton versions for a game is (for example with Proton 9.0):
1. In Steam, set GTA San Andreas Definitive Edition to Proton 9.0 in Properties > Compatibility.
2. Reinsatll the Microsoft .Net 6.x runtime using the proton version of your choice. 
In this case, the command would be:

```bash
SteamAppId=1547000 SteamGameId=1547000 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/1547000" \
"$HOME/.steam/debian-installation/steamapps/common/Proton 9.0 (Beta)/proton" run \
"$HOME/VRonMint/windowsdesktop-runtime-6.0.25-win-x64.exe"
```

---Adapt the command to fit your chosen proton version.
3. In your injector command, also change the Proton path to Proton 9.0.
--To find the path to Proton 9.0’s installation folder, in Steam Library, ensure “Tools” is checkmarked, then right-click Proton 9.0: Manage: Browse Local Files.
In that folder will be the main executable for Proton 9.0 called simply “proton”.
For me, for some reason my Proton 9.0 (Beta) installation folder was installed on my second nvme drive, at /mnt/1TBnvme/SteamLibrary/steamapps/common/Proton 9.0 (Beta)/
Therefore, my new UEVRInjector.exe launch command that I Alt-tab and enter in the terminal when ready to inject a game into UEVR, for GTA SA DE, would be:

```bash
SteamAppId=1547000 SteamGameId=1547000 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/1547000" \
"/mnt/1TBnvme/SteamLibrary/steamapps/common/Proton 9.0 (Beta)/proton" run \
"$HOME/VRonMint/uevrNightly01127/UEVRInjector.exe"
```

If GTA were to be launched by Steam with Proton 9.0, but you inject with Experimental, you are mixing runtimes. Sometimes that still works, but it is not the clean setup and can absolutely be a source of weird detection/injection issues. Matching the injector Proton to the game Proton is the safer approach. A similar principle applies to the Microsoft .NET 6.x runtime - it might work just fine as-is, but it’s the path-of-least-error to do step 2 above, for each new version of proton you want to try, to avoid any potential issues.
Proton GE Versions:
If you want to make use of a GE-Proton version, to try and see if one of those would be any better, you can download any version at: 
<https://github.com/GloriousEggroll/proton-ge-custom/releases>
Download the ‘GE-Proton(VersionNumber).tar.gz’ file to your ~/VRonMint/ folder, and extract it using the Terminal to the already-existent steam compatibility tools folder, using command:
    • tar -xf ~/VRonMint/GE-Proton(VersionNumber).tar.gz -C ~/.steam/steam/compatibilitytools.d/
(Remember the -C option between the two locations).
Exit Steam.
Launch steam again, after at least 30 seconds.
First, Navigate to the game you’d like to try this GE-Proton version on: Right-click: Properties: Compatibility: Click Force use of a specific Steam Play compatibility tool, click the drop-down list, and scroll all the way to the bottom and click GE-Proton(VersionNumber). You’ll see the game getting updated via steam download. Now close the properties box.
Second, if it’s a GE-Proton version you have not previously installed Microsoft .NET 6.x into for that particular game (as each game has its own compat folder), then do so now, using step “2.” above, below the title of “A note on trying different proton versions for best fit experimentation”.
Third, you would modify your UEVRInjector.exe launch command to include the new GE-Proton version, so for example, having used the extraction command above, GE-Proton10-34 (the latest at time of writing), would be installed at ~/.steam/steam/compatbilitytools.d/GE_Proton10-34/, so AFTER changing proton version in Steam Library for GTA SA DE Properties, and installing .NET 6.x runtime, you would launch the game, then alt-tab and issue the following command block, as one:

```bash
SteamAppId=1547000 SteamGameId=1547000 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/1547000" \
"$HOME/steam/steam/compatbilitytools.d/GE_Proton10-34/proton" run \
"$HOME/VRonMint/SatisfactoryVR/uevrNightly01127/UEVRInjector.exe"
```

That should be more than sufficient to get the principle of using UEVR on Linux Mint with ALVR and a 5080 GPU or similar Nvidia card. But, as a bonus, here’s a step-by-step guide to getting Resident Evil 2 Remake working on Linux Mint 22.3 + ALVR + Nvidia 5080...


---
### *Navigation*
[← Back to Contents page](VR-on-Linux-Mint-v1.1)