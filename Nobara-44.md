# Quest 3 PCVR Wear Detection Fix — Nobara 44

This guide disables the Meta Quest 3 proximity / wear-detection behaviour while the headset is connected to a Nobara 44 PC.

The purpose is to stop the Quest from sleeping, changing state, pausing VR, or otherwise reacting when the headset is temporarily removed from your face during PCVR.

The Linux PC automatically detects an authorised Quest 3 over USB and sends:

```bash
com.oculus.vrpowermanager.prox_close
```

every time the headset connects.

When the Quest disconnects or reboots, the watcher waits for it to appear again and automatically reapplies the override.

> [!IMPORTANT]
> WiVRn 26.9's native Meta USB connection does **not** require Quest Developer Mode.
>
> This wear-detection fix **does** require Developer Mode because it uses ADB to send the proximity command to the Quest.

> [!WARNING]
> With wear detection disabled, removing the headset from your face will no longer automatically put it to sleep.
>
> This can increase battery use and can leave the displays active when the headset is not being worn.
>
> Manually power the headset off when you have finished using it.

---

## Contents

1. Install Android Platform Tools
2. Enable Quest Developer Mode and USB debugging
3. Add the Quest USB permission rule
4. Connect and authorise the Quest 3
5. Test the wear-detection override
6. Restore normal wear detection
7. Create the automatic watcher
8. Test the watcher
9. Create the systemd user service
10. Verify automatic operation
11. Temporarily restore normal behaviour
12. Re-enable the automatic override
13. Permanently remove the automatic override
14. Troubleshooting

---

# 1. Install Android Platform Tools

Nobara 44 is Fedora-based and provides ADB through the `android-tools` package.

Nobara normally recommends installing RPM/system packages through its **DNF App Center**.

Search for:

```text
android-tools
```

and install it.

Alternatively, the command-line equivalent is:

```bash
sudo dnf install android-tools
```

Check that ADB is installed:

```bash
adb version
```

You can also check the installed RPM:

```bash
rpm -q android-tools
```

ADB should be located at:

```text
/usr/bin/adb
```

Check:

```bash
command -v adb
```

Expected output:

```text
/usr/bin/adb
```

---

# 2. Enable Quest Developer Mode and USB debugging

Although WiVRn's native USB mode does not require Developer Mode, this wear-detection automation uses ADB and therefore does.

Make sure:

- Quest Developer Mode is enabled.
- The Quest 3 is awake and unlocked.
- A USB data cable is connected directly to the PC.
- USB debugging is enabled/authorised.
- ADB over Wi-Fi is **not required**.

This guide uses wired USB only.

---

# 3. Add the Quest USB permission rule

Fedora 44's `android-tools` package provides ADB but does not install general Android udev rules.

Create a rule specifically for Meta/Oculus USB devices.

Meta/Oculus USB vendor ID:

```text
2833
```

Run:

```bash
sudo tee /etc/udev/rules.d/51-oculus-quest.rules >/dev/null <<'EOF'
SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="2833", MODE="0660", TAG+="uaccess"
EOF
```

Reload udev:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Now physically disconnect the Quest USB cable and reconnect it.

This rule uses the desktop user's active-session permissions and does not require creating a `plugdev` group.

---

# 4. Connect and authorise the Quest 3

Restart ADB:

```bash
adb kill-server
adb start-server
```

Check connected devices:

```bash
adb devices -l
```

The Quest should appear with:

```text
device
```

and normally:

```text
model:Quest_3
```

For example:

```text
XXXXXXXXXXXX    device product:eureka model:Quest_3
```

If you see:

```text
unauthorized
```

put the Quest on.

A USB debugging permission prompt should appear.

Choose:

```text
Always allow from this computer
```

and approve it.

Then run again:

```bash
adb devices -l
```

You want the headset status to be:

```text
device
```

---

# 5. Test the Quest wear-detection override

Run:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.prox_close
```

Expected output should be similar to:

```text
Broadcasting: Intent { act=com.oculus.vrpowermanager.prox_close }
Broadcast completed: result=0
```

Now remove the Quest from your face.

The headset should remain active rather than changing state because of the proximity sensor.

This command makes the Quest behave as though the proximity sensor is still detecting that the headset is being worn.

It does **not** prevent:

- manually pressing the power button;
- manually shutting down the Quest;
- the battery running flat.

---

# 6. Restore normal wear detection

To immediately hand control back to the physical proximity sensor:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

To disable wear detection again:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.prox_close
```

---

# 7. Create the automatic watcher

The watcher runs in your normal Nobara user session.

It checks every two seconds for an authorised Quest 3.

It sends `prox_close` only once when the Quest appears rather than repeatedly spamming the headset with the command.

Create the local script directory:

```bash
mkdir -p ~/.local/bin
```

Create the watcher:

```bash
cat > ~/.local/bin/quest3-proximity-fix.sh <<'EOF'
#!/usr/bin/env bash

ADB="/usr/bin/adb"
applied_to=""

while true; do
    quest_serial="$("$ADB" devices -l 2>/dev/null | awk '$2=="device" && /model:Quest_3/ {print $1; exit}')"

    if [ -n "$quest_serial" ]; then
        if [ "$applied_to" != "$quest_serial" ]; then
            echo "Quest 3 detected: $quest_serial"

            if "$ADB" -s "$quest_serial" shell am broadcast \
                -a com.oculus.vrpowermanager.prox_close; then
                echo "Quest 3 wear detection override applied."
                applied_to="$quest_serial"
            else
                echo "Failed to apply Quest 3 wear detection override."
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

# 8. Test the watcher

Run:

```bash
~/.local/bin/quest3-proximity-fix.sh
```

With an authorised Quest 3 connected, you should see something similar to:

```text
Quest 3 detected: XXXXXXXXXXXX
Broadcast completed: result=0
Quest 3 wear detection override applied.
```

The watcher will remain running.

That is normal.

Remove the Quest from your face and confirm that wear detection no longer changes its state.

Now physically disconnect the Quest USB cable.

You should see:

```text
Quest 3 disconnected.
```

Reconnect it.

The watcher should automatically detect it again and reapply the override.

Stop the manual test with:

```text
Ctrl+C
```

---

# 9. Create the systemd user service

Create the user-service directory:

```bash
mkdir -p ~/.config/systemd/user
```

Create the service:

```bash
cat > ~/.config/systemd/user/quest3-proximity-fix.service <<'EOF'
[Unit]
Description=Quest 3 automatic wear detection override

[Service]
Type=simple
ExecStart=%h/.local/bin/quest3-proximity-fix.sh
Restart=always
RestartSec=3

[Install]
WantedBy=default.target
EOF
```

Reload the user systemd configuration:

```bash
systemctl --user daemon-reload
```

Enable the service permanently and start it now:

```bash
systemctl --user enable --now quest3-proximity-fix.service
```

---

# 10. Verify automatic operation

Check the service:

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

to leave the status viewer.

View the recent service log:

```bash
journalctl --user -u quest3-proximity-fix.service -n 30 --no-pager
```

With an authorised Quest connected, you should see something similar to:

```text
Quest 3 detected: ...
Broadcast completed: result=0
Quest 3 wear detection override applied.
```

The setup is now automatic.

---

# How the automatic system works

When you log into Nobara:

1. The `quest3-proximity-fix.service` user service starts.
2. The watcher checks ADB every two seconds.
3. It looks specifically for an authorised Quest 3.
4. When the Quest appears, it sends:

```text
com.oculus.vrpowermanager.prox_close
```

5. The command is sent only once for that connection.
6. Removing the headset from your face no longer triggers the normal wear-detection behaviour.
7. If the USB connection disappears, the watcher clears its state.
8. When the Quest reconnects, the override is automatically sent again.
9. If the Quest reboots while connected, the watcher detects it again after ADB returns and reapplies the override.

Nothing needs to be manually launched before WiVRn.

---

# 11. Temporarily restore normal wear detection

Stop the automatic watcher:

```bash
systemctl --user stop quest3-proximity-fix.service
```

Then restore control to the physical proximity sensor:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

Normal Quest wear detection should immediately return.

---

# 12. Re-enable the automatic override

Start the watcher again:

```bash
systemctl --user start quest3-proximity-fix.service
```

If the Quest is already connected, the watcher should detect it within approximately two seconds and reapply the override.

Check:

```bash
journalctl --user -u quest3-proximity-fix.service -n 10 --no-pager
```

---

# 13. Permanently disable the automatic override

Disable and stop the service:

```bash
systemctl --user disable --now quest3-proximity-fix.service
```

Then restore normal Quest behaviour:

```bash
adb shell am broadcast -a com.oculus.vrpowermanager.automation_disable
```

If you also want to remove the files:

```bash
rm -f ~/.local/bin/quest3-proximity-fix.sh
rm -f ~/.config/systemd/user/quest3-proximity-fix.service
systemctl --user daemon-reload
```

To remove the Quest-specific udev permission rule:

```bash
sudo rm -f /etc/udev/rules.d/51-oculus-quest.rules
sudo udevadm control --reload-rules
```

Disconnect and reconnect the Quest afterward.

---

# 14. Troubleshooting

## Linux does not see the Quest at all

Check for Meta/Oculus USB hardware:

```bash
lsusb | grep -i 2833
```

Meta/Oculus uses vendor ID:

```text
2833
```

Check USB topology:

```bash
lsusb -t
```

If nothing with vendor ID `2833` appears, check:

- the USB cable supports data;
- the Quest is powered on;
- the USB port works;
- the cable is connected directly rather than through a problematic hub.

---

## Quest appears in lsusb but not ADB

Check the udev rule:

```bash
cat /etc/udev/rules.d/51-oculus-quest.rules
```

It should contain:

```text
SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="2833", MODE="0660", TAG+="uaccess"
```

Reload the rules:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Disconnect and reconnect the Quest.

Restart ADB:

```bash
adb kill-server
adb start-server
adb devices -l
```

---

## ADB says unauthorized

Run:

```bash
adb devices -l
```

If the Quest shows:

```text
unauthorized
```

put the headset on and approve the USB debugging request.

If the prompt does not appear:

1. Disconnect USB.
2. Restart the Quest.
3. Make sure Developer Mode is still enabled.
4. Reconnect USB.
5. Run:

```bash
adb kill-server
adb start-server
adb devices -l
```

---

## Check whether the automatic watcher sees the Quest

Run:

```bash
journalctl --user -u quest3-proximity-fix.service -f
```

Now connect the Quest.

You should see:

```text
Quest 3 detected: ...
Quest 3 wear detection override applied.
```

Press:

```text
Ctrl+C
```

to stop following the log.

---

## USB3 `Protocol error`, `error: closed`, or repeated ADB disconnects

Only use this section if USB3 ADB is actually unstable.

Possible symptoms:

```text
error: closed
Protocol error
errno = 71
```

or repeated ADB read/write failures.

First check the Quest USB ID:

```bash
lsusb | grep -i 2833
```

Quest 3 has been observed using IDs including:

```text
2833:5012
```

and:

```text
2833:5013
```

Check the negotiated USB speed:

```bash
lsusb -t
```

A USB3 connection should normally show a SuperSpeed value such as:

```text
5000M
```

### Optional: disable USB Link Power Management for the Quest IDs

Do this only if you are actually experiencing USB3 instability.

Back up the GRUB defaults:

```bash
sudo cp -a /etc/default/grub /etc/default/grub.before-quest-usb-fix
```

Edit:

```bash
sudoedit /etc/default/grub
```

Find the existing:

```text
GRUB_CMDLINE_LINUX=
```

and add:

```text
usbcore.quirks=2833:5012:k,2833:5013:k
```

inside the existing quoted kernel command line.

Do **not** delete the existing Nobara/NVIDIA kernel arguments.

Regenerate the Fedora/Nobara GRUB configuration:

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

Reboot:

```bash
systemctl reboot
```

After reboot, verify:

```bash
cat /proc/cmdline
```

You should see:

```text
usbcore.quirks=2833:5012:k,2833:5013:k
```

The Linux USB `k` quirk disables USB Link Power Management for those specific Quest USB IDs.

It does not intentionally force the Quest down to USB2.

---

# Security notes

This guide does **not** require:

- opening any firewall ports;
- Avahi;
- mDNS;
- ADB over Wi-Fi;
- wireless debugging.

ADB communication is performed over the USB cable.

For a wired-only setup, leave **ADB over Wi-Fi / Wireless Debugging disabled**.

Only authorise USB debugging on PCs you trust.

---

# Important behaviour note

The wear-detection override is intentionally temporary on the Quest itself.

A Quest reboot restores its normal device state.

The Nobara watcher handles this by automatically sending the override again when the authorised Quest becomes available through ADB.

This makes the PC-side behaviour effectively automatic without permanently modifying the Quest operating system.