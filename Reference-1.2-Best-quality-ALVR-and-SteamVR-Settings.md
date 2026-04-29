## Reference 1.2 - Best-quality ALVR and SteamVR settings

### 1. On the Presets page

- Resolution preset: **Medium**
- Refresh rate: **72 Hz**
- Encoder preset: **Quality**
- Foveation preset: **Light**
- Codec: **H.264**

### 2. On the Video page

- Passthrough: **Off**
- Bitrate mode: **Constant**
- Bitrate (cabled): **1000 Mbps** but if any issues with connection, start with **800 Mbps**
- Bitrate for Wireless ALVR: **start with 200Mbps** and increase if stable

- Adapt to framerate: **Off**
- History size: **256**
- Image corruption fix: **Off**
- Foveated encoding: **Leave on**
- Color correction: **Off**
- Maximum buffering: start with **3**, try **4** or **5** if you still get microstutters
- Force software decoder: **Off**
- Transcoding view resolution scale: **1.000**
- Emulated headset view resolution scale: **1.000**
- Preferred FPS: **72 Hz**
- Clientside foveation: **Off**
- Client-side post-processing: **Off**
- Upscaling: **Off**

#### Encoder config

- Leave Quality preset on **Quality**
- Enable VBAQ/CAQ: **Off**
- H.264 profile: **High**
- Entropy coding: **CAVLC**
- Filler data: **Off**
- 10-bit encoding: **Off**
- Full range color: **On**
- Encoding gamma: leave at default of **1**
- Leave the rest as-is

#### Resolution scale notes

- Want a sharper image: try **1.1 to 1.2**
- Getting stutter: drop to **0.9**

### 3. On the Connection page

- Client discovery: **ON**
- Wired client autolaunch: **ON**

### 4. On the Extra page

- Open and close SteamVR with dashboard: **ON**

> Do this for the wireless method as well.

## 5. In SteamVR settings, when in-headset

- General: boost resolution to **250%** as a good default for all games

Why? Because it makes a night-and-day difference to how crisp the visuals look in most games, such as Bootstrap Island.

> Note: If the SteamVR resolution is too high, it could cause issues, so play with it to see what's best for graphics AND stability.

Adjust as necessary for different games. You can do this on a per-game basis for SteamVR native games, but must adjust the global value for flatscreen-modded-to-VR games.

---
## *Navigation*

Next Page: [Clean up Unwanted Desktop Files from Cinnamon Menu](Clean-up-Unwanted-Desktop-Files-from-Cinnamon-Menu)

[← Back to Contents page](VR-on-Linux-Mint-v1.2)