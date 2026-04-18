# Linux Mint Installation, Setup, and Configuration

> **Important Note:** Wherever you see **multiple commands** in a code block in this Wiki version of the guide, remember to copy and paste them **one-by-one**, not all at once, which doesn't work!

## 1. Prepare the install USB

> Note: If you want to keep Windows, either move it to a slower drive, or have another NVMe drive available to install Linux to.

Download the Linux Mint Cinnamon Edition ISO from <https://www.linuxmint.com/download.php>

Verify its SHA-256 hash on Windows using the Windows Store app **Hash Checker by Matt Cooley** before installing.

Download Balena Etcher from <https://etcher.balena.io/>

Plug in your USB stick of at least 8 GB in capacity.

Run Balena Etcher, choose the Linux Mint ISO file and choose the USB stick. Flash it.

Once finished, restart your PC, repeatedly tap your motherboard’s BIOS activation key (for me it’s the Delete key) until you’re in BIOS settings. Set the PC to boot from the still-plugged-in USB stick before Windows. Press `F10` to save and exit.

Then boot to the USB and install Mint.

## 2. During Mint installation

For your Linux install drive, I’d use:

- `ext4`
- full-disk encryption enabled — does not slow down gaming
- do **not** also encrypt only the home folder — that would slow things down

Mint’s install guide includes the encryption options during installation.

If you have additional game SSDs:

- `btrfs` is fine, or stick to `ext4`
- it does not need to match the OS drive filesystem
- the important thing is that they are a normal Linux filesystem, **not NTFS**, for your active Linux Steam libraries

Your games do not need to be on the same drive as Mint.

What matters is the filesystem, not whether it’s the OS disk, and the speed. All games you’re going to play in VR must be on NVMe drives. Install flatscreen games to slower SSDs or HDDs.

## 3. First boot: fully update Mint

Open Terminal.

First, turn on the firewall and make sure it’s set to deny all incoming traffic and allow all outgoing traffic:

```bash
sudo ufw enable
```

Check that the deny-incoming and allow-outgoing rules are on by default with:

```bash
sudo ufw status verbose
```

There it will confirm if active, and the `Defaults` line will show the deny/allow rules.

Second, fully update Mint:

```bash
sudo apt update
sudo apt full-upgrade -y
sudo reboot
```

Do this before touching VR.

## 4. Install the NVIDIA proprietary driver

For your setup, this is necessary for serious VR use.

On Mint, the easiest route is:

### GUI route (recommended)

Open:

`Menu → Administration → Driver Manager`

Let it scan, then choose the recommended proprietary NVIDIA driver (usually the first entry, even though it may be mislabeled as open-source), apply it, and reboot.

### Terminal route

If needed:

```bash
ubuntu-drivers devices
sudo ubuntu-drivers install
sudo reboot
```

Either way, you can check that your Nvidia GPU is being used by Steam and SteamVR by opening a terminal, issuing this command, and leaving it running:

```bash
nvidia-smi dmon
```

When a SteamVR game is actually using the NVIDIA GPU, you should usually see:

- GPU-Util rise above idle
- power increase
- memory usage go up
- one or more processes appear using the GPU
- the Processes section show active usage while the game is running

Also, if you’re on a hybrid CPU-GPU setup plus a dedicated Nvidia GPU, you’ll see later where I have added launch parameters to ensure the 5080 is being used. Another option is to simply turn off the CPU’s GPU in BIOS entirely, which is the simplest way to ensure this. This is not required if your only GPU is the dedicated one.

## 5. Enable 32-bit support for Steam compatibility

Enable i386 support:

```bash
sudo dpkg --add-architecture i386
sudo apt update
```

Then install the matching 32-bit NVIDIA GL package for your installed driver branch.

First check your branch:

```bash
nvidia-smi
```

Then install the matching package. In my case it’s version 580, so:

```bash
sudo apt install libnvidia-gl-580:i386
```

Use your actual installed version number, not 580 blindly.

## 6. Install Steam and SteamVR

Use the official Steam package from Mint/Ubuntu repos or Steam’s official Linux installer. Then install SteamVR, launch it once, and close it.

## Optional: Harden Mint without wrecking usability

```bash
sudo apt install apparmor apparmor-utils unattended-upgrades
sudo systemctl enable --now apparmor
sudo dpkg-reconfigure unattended-upgrades
```

That gives you a meaningfully stronger baseline without turning the setup into a science project.

> Note: My guide was written without installing AppArmor.

## Optional 2: Set Terminal to paste with Ctrl+v instead of Shift+Ctrl+v

This will save you a lot of finger-gymnastics pasting in Terminal commands.

To set it to `Ctrl+v` permanently:

1. Open Terminal.
2. Click the menu button in the top-right of Terminal.
3. Open **Preferences**.
4. In the sidebar, click **Shortcuts**.
5. Make sure **Enable shortcuts** is on.
6. Click just to the right of **Paste**.
7. Press `Ctrl+v`.

This change is saved automatically and stays in place for all future Terminal windows and sessions.

While you’re at it, follow the same steps for **Copy** and press `Ctrl+c`.

Just note that the only times it would not persist across shutdown-startup cycles are if:

- you later reset Terminal preferences
- your home/profile settings get wiped or restored from backup
- Linux Mint swaps you to a different terminal app than the one you changed

A small gotcha: some inside-terminal-apps intercept `Ctrl+v` differently, and in terminal programs like `vim`, `nano`, `tmux`, or `screen`, pasting behavior can still depend on that app’s own key handling. But the Terminal shortcut itself should remain saved after reboot.

---
### *Navigation*
[← Back to Contents page](VR-on-Linux-Mint-v1.1)