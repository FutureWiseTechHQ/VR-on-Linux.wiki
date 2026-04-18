# How to try different Proton versions with UEVR games

You can modify which version of Proton is used in the command that launches `UEVRInjector.exe`.

One source to get an idea of which Proton versions others have successfully used is:

<https://www.protondb.com/>

Search for the game there to get a rough idea of the most commonly used Proton or Proton-GE version.

## Clean method when switching Proton versions

For example, with **Proton 9.0**:

1. In Steam, set GTA San Andreas Definitive Edition to **Proton 9.0** in **Properties → Compatibility**.
2. Reinstall the Microsoft .NET 6.x runtime using the Proton version of your choice.
3. In your injector command, also change the Proton path to the same version.

### Example: install .NET 6.x with Proton 9.0

```bash
SteamAppId=1547000 \
SteamGameId=1547000 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/1547000" \
"$HOME/.steam/debian-installation/steamapps/common/Proton 9.0 (Beta)/proton" run \
"$HOME/VRonMint/windowsdesktop-runtime-6.0.25-win-x64.exe"
```

Adapt the command to fit your chosen Proton version.

### Find the Proton path

In Steam Library, ensure **Tools** is visible, then right-click the Proton version, choose:

`Manage → Browse Local Files`

Inside that folder will be the main executable called simply `proton`.

For me, Proton 9.0 (Beta) was installed on my second NVMe drive, so my injector command became:

```bash
SteamAppId=1547000 \
SteamGameId=1547000 \
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.steam/debian-installation" \
STEAM_COMPAT_DATA_PATH="$HOME/.steam/debian-installation/steamapps/compatdata/1547000" \
"/mnt/1TBnvme/SteamLibrary/steamapps/common/Proton 9.0 (Beta)/proton" run \
"$HOME/VRonMint/uevrNightly01127/UEVRInjector.exe"
```

If GTA is launched by Steam with Proton 9.0, but you inject with Experimental, you are mixing runtimes. Sometimes that still works, but it is not the clean setup and can absolutely be a source of weird detection or injection issues.

Matching the injector Proton to the game Proton is the safer approach.

A similar principle applies to the Microsoft .NET 6.x runtime. It might still work without reinstalling, but it is the path of least error to reinstall it for each new Proton version you want to test.

### GE-Proton example

A later example in the guide uses a GE-Proton path such as:

```bash
"$HOME/steam/steam/compatbilitytools.d/GE_Proton10-34/proton" run \
"$HOME/VRonMint/SatisfactoryVR/uevrNightly01127/UEVRInjector.exe"
```

Use your actual install path and version.

---
### *Navigation*
[← Back to Contents page](VR-on-Linux-Mint-v1.1)