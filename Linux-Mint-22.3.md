Go back home: [[How To Disable Quest 3 Wear Detection on Linux Mint 22.3 and Debian 13]]

## Contents

* [[Why this method?](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#why-this-method)](#why-this-method)
* [[1. Install the required Linux packages](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#1-install-the-required-linux-packages)](#1-install-the-required-linux-packages)
* [2. Check `plugdev` membership](#2-check-plugdev-membership)
* [[3. Download Google's current Platform Tools](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#3-download-googles-current-platform-tools)](#3-download-googles-current-platform-tools)
* [[4. Connect the Quest 3](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#4-connect-the-quest-3)](#4-connect-the-quest-3)
* [[5. Test the Quest wear-detection override](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#5-test-the-quest-wear-detection-override)](#5-test-the-quest-wear-detection-override)
* [[6. Restore normal proximity behaviour](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#6-restore-normal-proximity-behaviour)](#6-restore-normal-proximity-behaviour)
* [[7. Create the automatic watcher](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#7-create-the-automatic-watcher)](#7-create-the-automatic-watcher)
* [[8. Test the watcher](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#8-test-the-watcher)](#8-test-the-watcher)
* [[9. Create the systemd user service](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#9-create-the-systemd-user-service)](#9-create-the-systemd-user-service)
* [[10. Verify the automatic service](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#10-verify-the-automatic-service)](#10-verify-the-automatic-service)
* [[How the automatic system works](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#how-the-automatic-system-works)](#how-the-automatic-system-works)
* [[USB permission troubleshooting](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#usb-permission-troubleshooting)](#usb-permission-troubleshooting)
* [[USB3 troubleshooting](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#usb3-protocol-error--error-closed-fix)](#usb3-protocol-error--error-closed-fix)

  * [[Disable USB3 Link Power Management for both Quest IDs](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#disable-usb3-link-power-management-for-both-quest-ids)](#disable-usb3-link-power-management-for-both-quest-ids)
* [[Temporarily restore normal wear detection](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#temporarily-restore-normal-wear-detection)](#temporarily-restore-normal-wear-detection)
* [[Re-enable the automatic override](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#re-enable-the-automatic-override)](#re-enable-the-automatic-override)
* [[Permanently disable the automatic override](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#permanently-disable-the-automatic-override)](#permanently-disable-the-automatic-override)
* [[Important note](https://github.com/FutureWiseTechHQ/VR-on-Linux/wiki/Linux-Mint-22.3/_edit#important-note)](#important-note)

---

# Quest 3 PCVR Wear Detection Fix — Linux Mint

This guide disables the Quest 3 headset proximity / wear-detection behaviour while using PCVR.

The purpose is to stop the Quest from sleeping, changing state, or interfering with an active PCVR session when the headset is briefly removed from your face.

The working solution uses Google's current ADB Platform Tools and sends the Quest power manager this broadcast:

```bash
com.oculus.vrpowermanager.prox_close
```

The Linux PC then automatically reapplies the command whenever the Quest reconnects.

---

## Why this method?

An earlier attempt used MacroDroid directly on the Quest.

That turned out to be a bad solution.

MacroDroid is **not proven malware**, but on the tested Quest 3 it behaved in a malware-like and unacceptable way.

After MacroDroid was closed, Android logs showed its foreground process repeatedly starting:

```text
com.arlosoft.macrodroid/.DummyActivity
```

This happened every few tenths of a second and produced visible phantom windows popping in and out of the Quest interface.

The behaviour occurred with more than one MacroDroid version and happened even before any macro had been created.

Once MacroDroid was removed, the direct ADB `prox_close` command worked correctly with no phantom pop-ins.

For that reason this solution runs entirely from the Linux PC.

---

## 1. Install the required Linux packages

Open Terminal.

```bash
sudo apt update
```

Install the basic tools:

```bash
sudo apt install wget unzip android-sdk-platform-tools-common
```

`android-sdk-platform-tools-common` supplies Linux Android USB/udev support.

We will use **Google's own current ADB binary**, not the distro ADB executable.

---

## 2. Check `plugdev` membership

Run:

```bash
id
```

Look for:

```text
plugdev
```

If `plugdev` is missing:

```bash
sudo usermod -aG plugdev "$USER"
```

Log out of Linux Mint and log back in.

Then confirm:

```bash
id
```

---

## 3. Download Google's current Platform Tools

Create a temporary download location:

```bash
mkdir -p ~/Downloads/platform-tools-install
```

Enter it:

```bash
cd ~/Downloads/platform-tools-install
```

Download Google's current Linux Platform Tools:

```bash
wget https://dl.google.com/android/repository/platform-tools-latest-linux.zip
```

Extract them into `~/Downloads`:

```bash
unzip -o platform-tools-latest-linux.zip -d ~/Downloads
```

ADB should now be located at:

```text
~/Downloads/platform-tools/adb
```

Check it:

```bash
~/Downloads/platform-tools/adb version
```

---

## 4. Connect the Quest 3

Make sure:

* Quest Developer Mode is enabled.
* The Quest is awake.
* A USB data cable is connected.
* USB debugging is authorised.

Restart ADB:

```bash
~/Downloads/platform-tools/adb kill-server
```

```bash
~/Downloads/platform-tools/adb start-server
```

Check the Quest:

```bash
~/Downloads/platform-tools/adb devices -l
```

You want the Quest to appear with:

```text
device
```

and:

```text
model:Quest_3
```

For example:

```text
2G0YC5ZH5Q00GT    device product:eureka model:Quest_3
```

If it says:

```text
unauthorized
```

put the headset on and approve the USB debugging request.

If you previously selected **Always allow from this computer**, the prompt may not appear again. That is normal.

---

## 5. Test the Quest wear-detection override

Run:

```bash
~/Downloads/platform-tools/adb shell am broadcast -a com.oculus.vrpowermanager.prox_close
```

You should receive output similar to:

```text
Broadcasting: Intent { act=com.oculus.vrpowermanager.prox_close }
Broadcast completed: result=0
```

Now briefly remove the headset.

The Quest should remain in its current PCVR state rather than reacting normally to the proximity sensor.

---

## 6. Restore normal proximity behaviour

To reverse the override:

```bash
~/Downloads/platform-tools/adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

To turn the override back on:

```bash
~/Downloads/platform-tools/adb shell am broadcast -a com.oculus.vrpowermanager.prox_close
```

---

## 7. Create the automatic watcher

Create the script directory:

```bash
mkdir -p ~/.local/bin
```

Create the watcher:

```bash
cat > ~/.local/bin/quest3-proximity-fix.sh <<'EOF'
#!/usr/bin/env bash

ADB="$HOME/Downloads/platform-tools/adb"
applied_to=""

while true; do
    quest_serial="$("$ADB" devices -l 2>/dev/null | awk '$2=="device" && /model:Quest_3/ {print $1; exit}')"

    if [ -n "$quest_serial" ]; then
        if [ "$applied_to" != "$quest_serial" ]; then
            echo "Quest 3 detected: $quest_serial"

            if "$ADB" -s "$quest_serial" shell am broadcast -a com.oculus.vrpowermanager.prox_close; then
                echo "Quest 3 wear detection override applied."
                applied_to="$quest_serial"
            fi
        fi
    else
        if [ -n "$applied_to" ]; then
            echo "Quest 3 disconnected."
        fi

        applied_to=""
    fi

    sleep 2
done
EOF
```

Make it executable:

```bash
chmod +x ~/.local/bin/quest3-proximity-fix.sh
```

---

## 8. Test the watcher

Run:

```bash
~/.local/bin/quest3-proximity-fix.sh
```

With an authorised Quest connected you should see something similar to:

```text
Quest 3 detected: 2G0YC5ZH5Q00GT
Broadcast completed: result=0
Quest 3 wear detection override applied.
```

The program will then remain running.

That is normal.

It checks for the Quest every two seconds but does **not** repeatedly send `prox_close`.

Stop the test with:

```text
Ctrl+C
```

---

## 9. Create the systemd user service

Create the directory:

```bash
mkdir -p ~/.config/systemd/user
```

Create the service:

```bash
cat > ~/.config/systemd/user/quest3-proximity-fix.service <<'EOF'
[Unit]
Description=Quest 3 wear detection override

[Service]
Type=simple
ExecStart=%h/.local/bin/quest3-proximity-fix.sh
Restart=on-failure
RestartSec=3

[Install]
WantedBy=default.target
EOF
```

Reload systemd:

```bash
systemctl --user daemon-reload
```

Enable the service permanently and start it immediately:

```bash
systemctl --user enable --now quest3-proximity-fix.service
```

---

## 10. Verify the automatic service

Check its status:

```bash
systemctl --user status quest3-proximity-fix.service
```

You want:

```text
Active: active (running)
```

Press:

```text
q
```

to leave the status screen.

View its log:

```bash
journalctl --user -u quest3-proximity-fix.service -n 20 --no-pager
```

You should see something similar to:

```text
Quest 3 detected: ...
Broadcast completed: result=0
Quest 3 wear detection override applied.
```

The setup is now automatic.

---

## How the automatic system works

When you log into Linux Mint:

1. The systemd user service starts.
2. The watcher checks ADB every two seconds.
3. It specifically looks for:

```text
model:Quest_3
```

4. When Quest 3 appears, it sends:

```text
com.oculus.vrpowermanager.prox_close
```

5. It sends the command only once for that connection.
6. If the Quest disconnects or reboots, the watcher clears its state.
7. When the Quest reconnects, the override is automatically applied again.

Nothing needs to be launched manually before SteamVR or ALVR.

---

## USB permission troubleshooting

Check whether Linux sees the Quest:

```bash
lsusb | grep 2833
```

Meta/Oculus uses USB vendor ID:

```text
2833
```

Check the USB topology:

```bash
lsusb -t
```

Restart ADB:

```bash
~/Downloads/platform-tools/adb kill-server
```

```bash
~/Downloads/platform-tools/adb start-server
```

```bash
~/Downloads/platform-tools/adb devices -l
```

If Linux detects the Quest but ADB still cannot access it properly, add this udev rule:

```bash
sudo tee /etc/udev/rules.d/51-oculus-quest.rules >/dev/null <<'EOF'
SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="2833", MODE="0660", GROUP="plugdev", TAG+="uaccess"
EOF
```

Reload the rules:

```bash
sudo udevadm control --reload-rules
```

Physically disconnect and reconnect the Quest.

Then restart ADB:

```bash
~/Downloads/platform-tools/adb kill-server
```

```bash
~/Downloads/platform-tools/adb start-server
```

```bash
~/Downloads/platform-tools/adb devices -l
```

---

## USB3 `Protocol error` / `error: closed` fix

> **Only use this section if USB3 ADB is actually unstable.**

Possible symptoms include:

```text
error: closed
```

```text
Protocol error
```

```text
errno = 71
```

or repeated ADB read/write timeouts.

Check the Quest USB ID:

```bash
lsusb | grep 2833
```

Quest 3 has been observed using both:

```text
2833:5012
```

and:

```text
2833:5013
```

`5013` does **not** mean USB2.

A Quest showing `2833:5013` can still negotiate:

```text
5000M
```

which is USB3.

Check:

```bash
lsusb -t
```

### Disable USB3 Link Power Management for both Quest IDs

Back up GRUB:

```bash
sudo cp -a /etc/default/grub /etc/default/grub.before-quest-fix
```

Edit:

```bash
sudoedit /etc/default/grub
```

Find:

```text
GRUB_CMDLINE_LINUX_DEFAULT=
```

Add:

```text
usbcore.quirks=2833:5012:k,2833:5013:k
```

For example:

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash usbcore.quirks=2833:5012:k,2833:5013:k"
```

Save the file.

Update GRUB:

```bash
sudo update-grub
```

Reboot:

```bash
systemctl reboot
```

After logging back into Mint:

```bash
cat /proc/cmdline
```

You should see:

```text
usbcore.quirks=2833:5012:k,2833:5013:k
```

The Linux USB `k` quirk means **NO_LPM**.

It disables USB3 Link Power Management for those Quest USB IDs without intentionally forcing the Quest down to USB2 speeds.

---

## Temporarily restore normal wear detection

Stop the automatic watcher:

```bash
systemctl --user stop quest3-proximity-fix.service
```

Then restore normal Quest behaviour:

```bash
~/Downloads/platform-tools/adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

---

## Re-enable the automatic override

```bash
systemctl --user start quest3-proximity-fix.service
```

---

## Permanently disable the automatic override

```bash
systemctl --user disable --now quest3-proximity-fix.service
```

Then restore normal Quest behaviour:

```bash
~/Downloads/platform-tools/adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

---

## Important note

The `prox_close` and `automation_disable` broadcasts are community-discovered Quest power-management commands rather than a documented end-user Meta API.

A future Horizon OS update could therefore change their behaviour.

The configuration described above was tested successfully with Quest 3 PCVR and avoided the phantom-window behaviour produced by MacroDroid.


Go back home: [[How To Disable Quest 3 Wear Detection on Linux Mint 22.3 and Debian 13]]