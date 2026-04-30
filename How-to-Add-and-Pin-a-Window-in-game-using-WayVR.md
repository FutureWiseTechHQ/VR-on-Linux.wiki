## How to Add and Pin a Window in-game using WayVR

By default when using Windows SteamVR, there’s usually a `+` button on the bottom panel of the in-headset SteamVR interface, but it’s missing here on Linux.

The best way I've found to add and pin a window is to use **WayVR**. However, it has major limitations with ALVR , and even with wiVRn, it fails to open tall and narrow browser windows. This page of the Guide is for each runtime method...

### Install WayVR

Go to:

<https://github.com/wayvr-org/wayvr>

Click **Releases** and download the latest AppImage. For example:

`WayVR-v26.2.1-x86_64.AppImage`

Download it to:

`~/Applications/`

Give it execute permissions:

```bash
chmod +x ~/Applications/WayVR*.AppImage
```

You can check the permissions with:

```bash
ls -l ~/Applications/
```

You should see the AppImage marked executable, such as `-rwxr-xr-x`.

Double-click the file in the file manager to start it.

## ALVR instructions

### Test it with SteamVR

Get into SteamVR in the headset using [Reference 1.1 – Connect Quest 3 to SteamVR over cable using ALVR](Reference-1.1-Connect-Quest-3-to-SteamVR-over-Cable-Using-ALVR).

With SteamVR open in-headset:

1. On desktop, navigate to `~/Applications`.
2. Double-click the WayVR AppImage.
3. In SteamVR settings, go to **Startup / Shutdown**.
4. Under **Choose Startup Overlay Apps**, you should see WayVR.

If it doesn’t appear, exit SteamVR and relaunch it.

## WiVRn instructions

1. Launch the WiVRn desktop app, then click Settings
2. Click Autostart application and click Custom
3. Click Browse, and navigate to ~/Applications/ folder, and double-click the WayVR... AppImage file
4. Click OK to return to the main WiVRn dashboard view
5. Use the usual WiVRn steps to connect Quest 3 and PC and launch into the WiVRn dashboard in headset.
6. If the dashboard isn't open in headset, click in both thumbsticks at the same time
7. You'll only see WayVR as a running application. To access your VR games, click the START left-side tab button.
8. Launch a game.

### Use WayVR

To open the interface in-game, double tap the **Y** button on your left Quest 3 controller. 

### How to open a browser window

1. Open WayVR in-game by double-tapping **Y**.
2. The keyboard will appear and you can twist your left wrist to access the controls.
3. Add a new set using the keyboard hamburger menu.
4. Use your wrist to open the bottom-left icon’s link to Monado.
5. Navigate to apps and choose your browser or app of choice.

For ALVR, with its WayVR limitations, I tested with Ungoogled Chromium, but feel free to test with any browser.

Once selected, that browser will come up.

You can then log in to Twitch or YouTube, for example, to have some accompaniment while gaming in VR. You can float the window anywhere you like.

## Streamer use

If you are a streamer, log in to Twitch, go to your chat, click the cog, and pop out a chat window.

Then you have two options:

#### A. Float it above your normal field of view

Grab and move the window to above where you normally look.

#### B. Attach it near your left hand

1. Grab and move it with your right controller somewhere past your left controller’s wrist.
2. Click its edit button near the close button.
3. Select the balloon icon for positioning.
4. Choose **Follow the left hand**.
5. Twist your left wrist slightly to the right.
6. Use your right controller to position the window to the left of your left hand.
7. Untwist your wrist again so that the window stays fairly hidden during normal gameplay.

### Limitations with WayVR for both ALVR **and** WiVRn

WayVR using this setup is extremely limited.

For example, a thin and tall Twitch-style chat window is **not** possible when using ALVR for browser app and not even for dedicated Twitch chat apps.

## If using WiVRn

If you're coming from the new WiVRn part of this guide, you have much more functionality with WayVR than with ALVR.

If you're a streamer and want to pin a thin and tall window in the environment or your wrist:

- Select the app to use such as a browser or a chat application (Dipi recommends the java based Chatty app)
- Choose all the options on the right of the setup window (e.g. tall, etc) - except keep Native mode **on** as Compatibility mode doesn't let any app window launch correctly.
- Once the app is launched, pin it to somewhere in your view or connected to your twisted wrist so that when you twist your wrist back the app window appears.

## How to get a thin and narrow chat window using WiVRn + Chatty

You have to download and install an app called Chatty:

First, make sure you have the java runtime on your system:

```bash
sudo apt install default-jre
```
Make sure you have the unzip command-line program:

```bash
sudo apt install unzip
```

Second, visit https://github.com/chatty/chatty/releases and download the standard .zip file. At the time of writing it's "Chatty_0.28.zip".

Download it to your Downloads folder.

Run this command to extract it to your Applications folder:

```bash
unzip ~/Downloads/Chatty*.zip -d ~/Applications/Chatty
```

### Third, make Chatty a 'real' app:

Open Terminal and enter:

```bash
xed ~/.local/share/applications/Chatty.desktop
```

Paste in the following, replacing `(YourUsername)` with your actual home folder username:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Chatty
Comment=Twitch chat for WayVR
Exec=/usr/bin/java -jar /home/(YourUsername)/Applications/Chatty/Chatty.jar
Icon=/home/(YourUsername)/Applications/Chatty/img/chatty_new_4.png
Terminal=false
StartupNotify=false
Categories=Network;Chat;X-WiVRn-VR;
NoDisplay=false
```

Save and close the text editor.

> Note: `Exec` must be an absolute path. It cannot be relative.

Now update the app database, and restart Cinnamon:

```bash
update-desktop-database ~/.local/share/applications
cinnamon -r &
```

Now, launch Chatty from the Cinnamon desktop Menu and right-click the app in the panel or dock if you have one and select "pin to panel" (or "keep in dock").

Back to the app itself; click "Connect Twitch Account", then Open URL, followed by Open URL (lol).

Click Authorize from Twitch's integration website, and if successful, Chatty will show a popup with "Login verified and ready to connect".

Click Close.

In the top menu-bar, click Channels: Join Channel. Now paste in a twitch URL (i.e. a live channel, or your own if streaming).

Now fully **close** the Chatty app.

## Install the 'cage' compatibility layer

This was the missing piece to getting a tall and narrow window working for browsers and the Chatty app.

```bash
sudo apt update
sudo apt install cage -y
```

Check it's install path is /usr/bin/cage and what version number it is:


```bash
which cage
cage -v
```

### What is cage, exactly?

> Cage is a minimal Wayland kiosk compositor. Some WayVR/wiVRn overlay workflows require it, such as WayVR, to function properly, especially on Linux Mint Cinnamon with its X11 windowing system, because it provides a simple Wayland (a newer windowing system) environment for VR overlay windows/apps to launch into.

Now, finally, connect Quest to PC using the usual steps, and once in-game, or even from the wiVRn menu, use your wrist to open the Monado dashboard - open Apps and open Chatty or a web browser, using **compatibility mode**, 480p, and the right-most shape option, named **tall**. Then click launch. 

That will now open a tall and narrow window (or the Chatty app). Then, use the grab trigger on your Quest 3 motion controller to move it around and use the pin function to pin it in the environment, such as above normal view, below it, to the side, or attached to the wrist. You can twist your wrist and pin it so that it only appears clearly when you twist your wrist again.

### Troubleshooting

The first time I tried to launch Chatty or Degoogled Chromium browser in WayVR, nothing happened, and when back on desktop, they wouldn't launch at all. When I restarted and opened Degoogled Chromium, it started maximised and when I clicked the maximise button, it went into a tall and narrow shape! 

Here are some troubleshooting steps. First, kill any stuck browser/cage/wayVR remnants:

```bash
pkill -f cage
pkill -f wayvr
pkill -f chromium
pkill -f chrome
pkill -f brave
pkill -f chatty
```



---
## *Navigation*

Option 1: [Part 2: WiVRn Setup and Usage](Part-2-WiVRn-Setup-and-Usage)

Option 2: [Part 3: UEVR Guide for Linux VR](UEVR-Guide-for-Linux-VR)

[← Back to Contents page](VR-on-Linux-Mint-v1.2)