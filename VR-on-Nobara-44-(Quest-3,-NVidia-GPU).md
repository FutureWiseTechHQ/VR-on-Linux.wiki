# Quest 3 PCVR on Nobara 44 with WiVRn — Wired USB Guide

## Table of Contents

1. [Fully update Nobara first](#1-fully-update-nobara-first)
2. [Confirm Wayland](#2-confirm-wayland)
3. [Confirm the NVIDIA driver is working](#3-confirm-the-nvidia-driver-is-working)
4. [Use native Steam](#4-use-native-steam)
5. [Install WiVRn on the Quest 3](#5-install-wivrn-on-the-quest-3)
6. [Use native WiVRn on Nobara — not the Flatpak](#6-use-native-wivrn-on-nobara--not-the-flatpak)
7. [Optional: configure the firewall for WiVRn wireless discovery too](#7-optional-configure-the-firewall-for-wivrn-wireless-discovery-too)
8. [Enable Quest Developer Mode](#8-enable-quest-developer-mode)
9. [Install ADB on Nobara](#9-install-adb-on-nobara)
10. [Identify the Quest USB ID](#10-identify-the-quest-usb-id)
11. [Add the Quest 3 ADB udev rule](#11-add-the-quest-3-adb-udev-rule)
12. [Fix Quest 3 USB protocol errors on Nobara](#12-fix-quest-3-usb-protocol-errors-on-nobara)
13. [Confirm the kernel option loaded](#13-confirm-the-kernel-option-loaded)
14. [Connect the Quest again](#14-connect-the-quest-again)
15. [Start ADB](#15-start-adb)
16. [Authorize the PC inside the Quest](#16-authorize-the-pc-inside-the-quest)
17. [If ADB says port 5037 is already in use](#17-if-adb-says-port-5037-is-already-in-use)
18. [Open WiVRn Dashboard](#18-open-wivrn-dashboard)
19. [Force the Quest to use USB](#19-force-the-quest-to-use-usb)
20. [Click Connect Wired](#20-click-connect-wired)
21. [Manual wired WiVRn fallback](#21-manual-wired-wivrn-fallback)
22. [Test a VR game](#22-test-a-vr-game)
23. [OpenVR games](#23-openvr-games)
24. [Secondary Steam libraries — use a stable mount path](#24-secondary-steam-libraries--use-a-stable-mount-path)
25. [Update Steam's secondary library path](#25-update-steams-secondary-library-path)
26. [Disable Quest 3 wear detection temporarily](#26-disable-quest-3-wear-detection-temporarily)
27. [Disable Quest 3 Wear Detection Permanently](#27-disable-quest-3-wear-detection-permanently)
28. [Useful diagnostics](#28-useful-diagnostics)
29. [Troubleshooting](#29-troubleshooting)
30. [Known results from this setup](#30-known-results-from-this-setup)

[Final working ADB check](#final-working-adb-check)

---

This guide explains how to get a **Meta Quest 3 working with PCVR over USB on Nobara 44**, using:

- Nobara 44 KDE / Wayland
- NVIDIA GPU
- Native Steam
- Native WiVRn
- Meta Quest 3
- WiVRn 26.9
- USB-C data cable
- OpenXR
- OpenComposite / other OpenVR compatibility layer where required

This setup does **not require SteamVR for WiVRn itself**.

It was tested successfully with:

- Nobara 44
- KDE Plasma / Wayland
- NVIDIA RTX 5080
- NVIDIA driver 595.99.02
- Quest 3
- WiVRn 26.9 on the Quest
- WiVRn 26.9-2 native Fedora RPM on the PC
- Native Steam
- Beat Saber successfully rendering through WiVRn over USB

---

# 1. Fully update Nobara first

Run:

```bash
sudo dnf upgrade --refresh
```

Reboot if a kernel, NVIDIA driver or other major system component was updated:

```bash
systemctl reboot
```

---

# 2. Confirm Wayland

Run:

```bash
echo $XDG_SESSION_TYPE
```

Expected:

```text
wayland
```

---

# 3. Confirm the NVIDIA driver is working

Run:

```bash
nvidia-smi
```

Your NVIDIA GPU should appear normally.

Do not continue troubleshooting VR until normal GPU acceleration is working.

---

# 4. Use native Steam

Use the normal **Nobara/system Steam package**, not Flatpak Steam.

Steam should be able to run ordinary Windows games through Proton before attempting VR.

Installing ProtonPlus and a recent GE-Proton build is optional but useful.

---

# 5. Install WiVRn on the Quest 3

Install **WiVRn from the Meta Store** on the Quest 3.

The PC WiVRn server and Quest WiVRn client should be compatible versions.

This setup was tested with:

```text
Quest:
WiVRn 26.9

PC:
WiVRn 26.9-2
```

---

# 6. Use native WiVRn on Nobara — not the Flatpak

For this setup I strongly recommend the native RPM version.

If you previously installed the Flatpak version, remove it first:

```bash
flatpak uninstall --user io.github.wivrn.wivrn
```

If it says it is not installed, that is fine.

Check what Nobara currently offers:

```bash
dnf info --refresh wivrn
```

At the time this setup was tested, Nobara 44 still offered:

```text
26.6.2
```

while the Quest client was already:

```text
26.9
```

Fedora 44 had the newer native:

```text
26.9-2
```

## If Nobara now offers the same/current version

Simply install it normally:

```bash
sudo dnf install wivrn wivrn-dashboard
```

## If Nobara is still behind

Download the matching **Fedora 44** RPMs for:

```text
wivrn
wivrn-dashboard
```

For this tested setup they were:

```text
wivrn-26.9-2.fc44.x86_64.rpm
wivrn-dashboard-26.9-2.fc44.x86_64.rpm
```

Install them with:

```bash
sudo dnf install ./wivrn-26.9-2.fc44.x86_64.rpm ./wivrn-dashboard-26.9-2.fc44.x86_64.rpm
```

Do not enable an entire Fedora repository over the top of Nobara just to obtain WiVRn.

Verify:

```bash
rpm -q wivrn wivrn-dashboard
```

For the tested setup:

```text
wivrn-26.9-2.fc44.x86_64
wivrn-dashboard-26.9-2.fc44.x86_64
```

---

# 7. Optional: configure the firewall for WiVRn wireless discovery too

This is useful even if USB will be your normal connection.

Make sure firewalld is using the normal public zone:

```bash
sudo firewall-cmd --set-default-zone=public
```

Allow mDNS:

```bash
sudo firewall-cmd --permanent --zone=public --add-service=mdns
```

Allow WiVRn:

```bash
sudo firewall-cmd --permanent --zone=public --add-port=9757/tcp
sudo firewall-cmd --permanent --zone=public --add-port=9757/udp
```

Apply:

```bash
sudo firewall-cmd --reload
```

Enable Avahi for discovery:

```bash
sudo systemctl enable --now avahi-daemon
```

Check:

```bash
sudo firewall-cmd --list-all
```

A reasonable result includes:

```text
services: dhcpv6-client mdns
ports: 9757/tcp 9757/udp
```

There is no reason to disable the firewall.

---

# 8. Enable Quest Developer Mode

Developer Mode is needed for the ADB USB connection used by this setup.

Enable Developer Mode for the Quest through the Meta Horizon app.

On the Quest itself also enable:

```text
Settings
→ Developer
→ MTP Notification
```

Use a proper USB-C **data cable**, not a charge-only cable.

---

# 9. Install ADB on Nobara

Install Android platform tools:

```bash
sudo dnf install android-tools
```

Check:

```bash
adb version
```

---

# 10. Identify the Quest USB ID

Plug the Quest 3 into the PC and run:

```bash
lsusb | grep -i -E '2833|oculus|meta'
```

On the Quest 3 used for this guide the result was:

```text
ID 2833:5018 Oculus VR, Inc. Quest 3
```

Therefore:

```text
Vendor ID:  2833
Product ID: 5018
```

## Important

Do not blindly assume every future Quest firmware will necessarily expose exactly the same product ID.

Use the values reported by your own:

```bash
lsusb
```

The remaining commands in this guide use:

```text
2833:5018
```

because that is what the tested Quest 3 reported.

---

# 11. Add the Quest 3 ADB udev rule

On this Nobara/Fedora 44 setup, having the `adb` executable installed was not enough for reliable Quest USB access.

Create a Quest-specific rule:

```bash
sudo tee /etc/udev/rules.d/51-quest3-adb.rules >/dev/null <<'EOF'
SUBSYSTEM=="usb", ATTR{idVendor}=="2833", ATTR{idProduct}=="5018", MODE="0660", TAG+="uaccess"
EOF
```

Reload udev:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Unplug and reconnect the Quest.

---

# 12. Fix Quest 3 USB protocol errors on Nobara

This was the important fix on the tested system.

Before applying it, ADB briefly detected the Quest but then failed with errors similar to:

```text
remote usb: 1 - write terminated: Protocol error
connection terminated: write failed
```

Add a Linux USB quirk for the Quest:

```bash
sudo grubby --update-kernel=ALL --args="usbcore.quirks=2833:5018:k"
```

Verify:

```bash
sudo grubby --info=DEFAULT | grep args
```

You should see:

```text
usbcore.quirks=2833:5018:k
```

The `k` USB quirk disables USB Link Power Management for this particular USB device.

It does **not** disable USB power management globally.

Reboot:

```bash
systemctl reboot
```

---

# 13. Confirm the kernel option loaded

After reboot:

```bash
cat /proc/cmdline
```

Confirm this is present:

```text
usbcore.quirks=2833:5018:k
```

---

# 14. Connect the Quest again

Plug the Quest 3 in.

Nobara/KDE may show:

```text
USB detected
```

and the Quest may also appear in Dolphin/File Manager.

That is fine.

Put the Quest on and make sure it is awake.

---

# 15. Start ADB

Run:

```bash
adb kill-server
adb start-server
adb devices -l
```

The first successful detection may look like:

```text
2G0YC5ZH5Q00GT    unauthorized
```

This is good.

It means Linux and ADB can finally see the Quest.

---

# 16. Authorize the PC inside the Quest

Put the headset on.

You should see:

```text
Allow USB debugging?
```

Enable:

```text
Always allow from this computer
```

Then choose:

```text
Allow
```

Run again:

```bash
adb devices -l
```

The result should now end in:

```text
device
```

For example:

```text
2G0YC5ZH5Q00GT    device usb:11-5.1 product:eureka model:Quest_3 device:eureka
```

At this point ADB over USB is working.

---

# 17. If ADB says port 5037 is already in use

If you see:

```text
could not install *smartsocket* listener: Address already in use
```

clear any competing ADB server:

```bash
sudo pkill -9 -x adb 2>/dev/null || true
```

Check:

```bash
sudo ss -ltnp | grep ':5037' || echo "ADB port is clear"
```

Expected:

```text
ADB port is clear
```

Then start ADB again **as your normal user**:

```bash
adb start-server
adb devices -l
```

Do not normally run the ADB server with `sudo`.

---

# 18. Open WiVRn Dashboard

Launch:

```text
WiVRn Dashboard
```

from the KDE application menu.

Do not use:

```text
flatpak run ...
```

because this guide uses the native RPM version.

With ADB working, WiVRn Dashboard should now expose something similar to:

```text
USB
Connect Wired
```

This was the point where wired support finally became available on the tested setup.

---

# 19. Force the Quest to use USB

For the cleanest test, turn **Wi-Fi OFF on the Quest**.

This prevents WiVRn from silently connecting wirelessly instead.

Keep the USB cable connected.

---

# 20. Click Connect Wired

In WiVRn Dashboard on the PC click:

```text
USB
→ Connect Wired
```

WiVRn should launch/connect on the Quest.

The dashboard should indicate that the headset is connected over the wired connection.

At this point:

```text
Quest 3
↓
USB
↓
ADB / WiVRn wired transport
↓
WiVRn server
↓
OpenXR
↓
Game
```

is working.

---

# 21. Manual wired WiVRn fallback

You normally do **not** need this if the Dashboard's **Connect Wired** button works.

WiVRn also supports the manual ADB method.

For the Meta Store WiVRn client:

```bash
adb reverse tcp:9757 tcp:9757
```

Then:

```bash
adb shell am start -a android.intent.action.VIEW -d "wivrn+tcp://localhost" org.meumeu.wivrn
```

The package name above:

```text
org.meumeu.wivrn
```

is for the Meta Store WiVRn build.

Use the Dashboard button instead when available.

---

# 22. Test a VR game

Keep:

```text
Quest Wi-Fi: OFF
USB: connected
WiVRn: Connected Wired
Steam: running
```

Launch a known VR title.

Beat Saber was successfully rendered on the Quest through this configuration.

If the game appears correctly while Quest Wi-Fi is disabled, you have verified that the VR stream is really travelling over USB.

---

# 23. OpenVR games

WiVRn is an OpenXR runtime.

Some older Steam VR games use OpenVR rather than native OpenXR.

Those games therefore need an OpenVR → OpenXR compatibility layer.

Depending on the WiVRn/system configuration, the dashboard may show something such as:

```text
OpenComposite
```

while the game is running.

Do not assume every OpenVR game is using xrizer simply because xrizer is installed.

Check what WiVRn actually reports for the running game.

Different games can also have different compatibility problems even when the basic WiVRn USB connection itself is working.

---

# 24. Secondary Steam libraries — use a stable mount path

If VR games are stored on another drive, avoid relying on a temporary path such as:

```text
/run/media/username/UUID/
```

The tested secondary NVMe was:

```text
LABEL=1TBnVMe
```

Check yours:

```bash
lsblk -o NAME,FSTYPE,LABEL,UUID,MOUNTPOINTS
```

For this setup the drive was:

```text
nvme1n1p1
ext4
LABEL=1TBnVMe
```

Create a permanent mount point:

```bash
sudo mkdir -p /mnt/1TBnVMe
```

Back up `/etc/fstab`:

```bash
sudo cp /etc/fstab /etc/fstab.backup-before-1TBnVMe
```

Add:

```fstab
LABEL=1TBnVMe /mnt/1TBnVMe ext4 defaults,nofail,x-gvfs-show 0 0
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Mount it:

```bash
sudo mount /mnt/1TBnVMe
```

Verify:

```bash
findmnt /mnt/1TBnVMe
```

Example:

```text
TARGET        SOURCE          FSTYPE OPTIONS
/mnt/1TBnVMe /dev/nvme1n1p1 ext4   rw,relatime
```

---

# 25. Update Steam's secondary library path

The Steam library on the tested drive was:

```text
/mnt/1TBnVMe/SteamLibrary
```

First completely exit Steam.

Back up Steam's library configuration:

```bash
cp ~/.steam/steam/steamapps/libraryfolders.vdf \
~/.steam/steam/steamapps/libraryfolders.vdf.backup-before-1TBnVMe
```

Replace the old temporary mount path with the new stable one.

For example:

```bash
sed -i \
's|/run/media/free/c8a30313-304f-4824-af93-70add385078d/SteamLibrary|/mnt/1TBnVMe/SteamLibrary|g' \
~/.steam/steam/steamapps/libraryfolders.vdf
```

Check:

```bash
grep -n '"path"' ~/.steam/steam/steamapps/libraryfolders.vdf
```

Expected example:

```text
"/home/free/.local/share/Steam"
"/mnt/1TBnVMe/SteamLibrary"
```

Start Steam again.

The games on the secondary NVMe should appear as installed without downloading them again.

Then restart WiVRn Dashboard and reconnect the Quest.

---

# 26. Disable Quest 3 wear detection temporarily

This is useful if you want the Quest to remain awake while:

- taking it off temporarily
- testing VR
- developing
- streaming
- troubleshooting
- positioning the headset without wearing it

ADB must already be working.

Check:

```bash
adb devices
```

The Quest must show:

```text
device
```

## Tell the Quest that it is being worn

Run:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.prox_close
```

This simulates the proximity sensor detecting that the headset is being worn.

The headset should therefore remain active when removed from your face.

## Restore normal proximity-sensor behaviour

Run:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

This returns control to the physical proximity/wear sensor.

## Important warning

Leaving an OLED/LCD headset display active unnecessarily can increase:

- battery drain
- heat
- screen-on time
- potential display wear

Restore normal behaviour when you no longer need the override.

The override may also need to be reapplied after a headset reboot.

---

# 27. Disable Quest 3 Wear Detection Permanently

This one-time setup makes Nobara 44 automatically force the Quest 3 into the **worn** state whenever the headset becomes available over USB/ADB.

After completing this section, you should **not need to run `quest-worn`, click anything, or manually reapply the setting** during normal use.

It is designed to reapply automatically:

- after rebooting the PC and logging back into Nobara;
- after rebooting the Quest 3;
- after unplugging and reconnecting the Quest 3 USB cable;
- whenever the Quest 3 USB device appears again and ADB becomes available.

This is useful because taking the Quest off your head can otherwise cause state changes that may interfere with game state, headset position, or VR streaming — for example while streaming on Twitch.

> **Important:** Android's ADB authorization itself is a security feature and cannot be bypassed. The PC must already have been authorised once inside the Quest with **Always allow from this computer** enabled. If Meta clears that authorization, you will have to approve the PC again once.

## Create the automatic wear-detection script

Create the local commands directory:

```bash
mkdir -p ~/.local/bin
```

Open the script in Kate:

```bash
kate ~/.local/bin/quest-wear-disable-auto
```

Paste the following:

```bash
#!/usr/bin/bash

ADB=/usr/bin/adb

# If this Quest 3 is not currently connected by USB, there is nothing to do.
if ! /usr/bin/lsusb -d 2833:5018 >/dev/null 2>&1; then
    exit 0
fi

# USB may appear slightly before ADB is ready.
# Wait for the authorised Quest 3, then force it into the "worn" state.
for _ in $(seq 1 60); do
    SERIAL="$("$ADB" devices -l 2>/dev/null | awk '$2=="device" && /model:Quest_3/ {print $1; exit}')"

    if [ -n "$SERIAL" ]; then
        "$ADB" -s "$SERIAL" shell am broadcast \
            -a com.oculus.vrpowermanager.prox_close >/dev/null 2>&1
        exit 0
    fi

    sleep 1
done

exit 0
```

Save the file and close Kate.

Make it executable:

```bash
chmod +x ~/.local/bin/quest-wear-disable-auto
```

## Create the systemd user service

Create the systemd user directory:

```bash
mkdir -p ~/.config/systemd/user
```

Open the service file in Kate:

```bash
kate ~/.config/systemd/user/quest-wear-disable.service
```

Paste:

```ini
[Unit]
Description=Automatically disable Quest 3 wear detection

[Service]
Type=oneshot
ExecStart=%h/.local/bin/quest-wear-disable-auto

[Install]
WantedBy=default.target
```

Save the file and close Kate.

Reload the user systemd configuration:

```bash
systemctl --user daemon-reload
```

Enable the service so it runs automatically each time your Nobara user session starts:

```bash
systemctl --user enable --now quest-wear-disable.service
```

## Make it automatically run again whenever the Quest reconnects or reboots

The Quest-specific udev rule created earlier can also tell the systemd user manager to start the wear-detection service every time the Quest 3 USB device appears.

Open the existing Quest rule:

```bash
sudo kate /etc/udev/rules.d/51-quest3-adb.rules
```

Replace its contents with:

```udev
ACTION=="add", SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="2833", ATTR{idProduct}=="5018", MODE="0660", TAG+="uaccess", TAG+="systemd", ENV{SYSTEMD_USER_WANTS}+="quest-wear-disable.service"
```

Save the file and close Kate.

Reload the udev rules:

```bash
sudo udevadm control --reload-rules
```

You do not need to manually trigger the rule now because the systemd service was already started with `--now`. The new udev rule will be used automatically the next time the Quest USB device reconnects.

## Verify the automatic service

Check that the service is enabled:

```bash
systemctl --user is-enabled quest-wear-disable.service
```

Expected:

```text
enabled
```

Check its most recent run:

```bash
systemctl --user status quest-wear-disable.service
```

Because this is a `Type=oneshot` service, it is normal for it to show as **inactive (dead)** after successfully running. It starts, sends the wear-detection command, and exits.

## Test the fully automatic behaviour

With the Quest already authorised through ADB:

1. Reboot the Quest 3 while leaving the USB cable connected.
2. Wait for the Quest to finish booting.
3. Do **not** run any ADB or wear-detection commands manually.
4. The USB reconnect event should automatically start `quest-wear-disable.service`.
5. Wear detection should be forced back into the **worn** state automatically.

You can inspect the service log with:

```bash
journalctl --user -u quest-wear-disable.service --since today
```

## Restore normal wear detection manually if ever required

The automatic setup deliberately reapplies the forced-worn state whenever the Quest reconnects.

If you temporarily want normal Quest proximity-sensor behaviour, run:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

Be aware that the automatic service will force the Quest back into the **worn** state after the next PC login, Quest reboot, or USB reconnect.

## Disable the automatic behaviour completely

If you later decide you no longer want this automation, disable the user service:

```bash
systemctl --user disable --now quest-wear-disable.service
```

Then remove the automatic systemd trigger from the Quest udev rule by changing:

```udev
ACTION=="add", SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="2833", ATTR{idProduct}=="5018", MODE="0660", TAG+="uaccess", TAG+="systemd", ENV{SYSTEMD_USER_WANTS}+="quest-wear-disable.service"
```

back to the basic ADB-access rule:

```udev
SUBSYSTEM=="usb", ATTR{idVendor}=="2833", ATTR{idProduct}=="5018", MODE="0660", TAG+="uaccess"
```

Then reload udev:

```bash
sudo udevadm control --reload-rules
```

The automatic wear-detection override is then removed.

# 28. Useful diagnostics

## Confirm Quest USB detection

```bash
lsusb | grep -i -E '2833|oculus|meta'
```

## Confirm ADB

```bash
adb devices -l
```

Healthy result:

```text
device
```

not:

```text
unauthorized
```

and not an empty list.

## Check the Quest USB interface

```bash
lsusb -t
```

## Check kernel command line

```bash
cat /proc/cmdline
```

Look for:

```text
usbcore.quirks=2833:5018:k
```

## Check WiVRn packages

```bash
rpm -q wivrn wivrn-dashboard
```

## Check OpenVR configuration

```bash
cat ~/.config/openvr/openvrpaths.vrpath
```

## Check OpenXR runtime

```bash
cat ~/.config/openxr/1/active_runtime.json
```

## Check WiVRn server logs

The WiVRn Dashboard has a troubleshooting option for opening server logs.

---

# 29. Troubleshooting

## WiVRn only offers Wi-Fi and no Connect Wired button

First check:

```bash
adb devices -l
```

If the Quest does not say:

```text
device
```

fix ADB first.

The wired button appeared on the tested system once ADB was properly authorised.

---

## ADB shows `unauthorized`

Put the Quest on and accept:

```text
Allow USB debugging?
```

Select:

```text
Always allow from this computer
```

Then rerun:

```bash
adb devices -l
```

---

## ADB shows nothing

Check:

```bash
lsusb | grep -i -E '2833|oculus|meta'
```

If Linux sees the Quest but ADB does not:

1. confirm Developer Mode
2. confirm MTP Notification
3. confirm the custom udev rule
4. confirm the USB LPM quirk
5. reconnect the headset
6. restart ADB

```bash
adb kill-server
adb start-server
adb devices -l
```

---

## ADB produces `Protocol error`

The tested Quest 3 needed:

```text
usbcore.quirks=2833:5018:k
```

Add it with:

```bash
sudo grubby --update-kernel=ALL --args="usbcore.quirks=2833:5018:k"
```

and reboot.

---

## Remove the USB quirk

If you ever need to undo it:

```bash
sudo grubby --update-kernel=ALL --remove-args="usbcore.quirks=2833:5018:k"
```

Then reboot.

---

## Wired VR looks bad or acts like Wi-Fi

Turn Quest Wi-Fi completely OFF before connecting.

That makes it obvious whether WiVRn is really using the USB path.

---

## Games on another Steam drive disappear from WiVRn

Make sure the drive:

- mounts before Steam starts
- uses a stable path
- is still registered in Steam
- contains readable `appmanifest_*.acf` files

Check Steam library paths:

```bash
grep -n '"path"' ~/.steam/steam/steamapps/libraryfolders.vdf
```

Avoid changing the Steam library between changing `/run/media/...` paths.

A fixed mount such as:

```text
/mnt/1TBnVMe
```

is much better.

---

## A game starts but has game-specific problems

If the Quest is connected wired and another VR title works, do not immediately blame:

- the USB cable
- ADB
- WiVRn transport
- the NVIDIA driver
- the Steam library mount

OpenVR games may be going through an additional compatibility layer such as OpenComposite.

A menu rendering successfully but a level later producing a black screen can therefore be a game/compatibility-layer problem rather than a broken WiVRn USB connection.

Check what WiVRn reports while that game is running.

---

# 30. Known results from this setup

The final working stack was:

```text
Nobara 44 KDE
    ↓
Wayland
    ↓
NVIDIA proprietary driver
    ↓
Native Steam / Proton
    ↓
Native WiVRn 26.9
    ↓
OpenXR
    ↓
USB
    ↓
Meta Quest 3
```

The crucial fixes were:

1. **Use native WiVRn rather than the Flatpak build.**
2. **Match the PC and Quest WiVRn versions.**
3. **Install/enable ADB access to the Quest.**
4. **Create the correct udev rule for the Quest's actual USB ID.**
5. **Apply `usbcore.quirks=2833:5018:k` to fix the USB transport failure.**
6. **Authorize USB debugging in the Quest.**
7. **Use WiVRn Dashboard → USB → Connect Wired.**
8. **Turn Quest Wi-Fi off when verifying wired operation.**
9. **Use stable LABEL-based mounts for secondary Steam libraries.**

Once those were done, the Quest 3 successfully connected to WiVRn over USB on Nobara 44.

---

# Final working ADB check

```bash
adb devices -l
```

Should look similar to:

```text
2G0YC5ZH5Q00GT    device usb:11-5.1 product:eureka model:Quest_3 device:eureka
```

Then:

```text
WiVRn Dashboard
→ USB
→ Connect Wired
```

And PCVR over USB is ready.