# RigCam — Pro Webcam for Windows 11 & Android

**RigCam** turns your Android smartphone into a native **Windows 11 Virtual Camera** (up to **8K & 240 fps**) with full manual lens, framing, and exposure controls. Everything runs **100% locally** over USB (ADB) or local Wi-Fi — with zero cloud servers, no user accounts, and no ads.

- **Official Website:** https://rigcam.bttf.workers.dev
- **Download Latest Release:** https://github.com/CharlieMT/RigCam/releases/latest
- **Privacy Policy:** https://rigcam.bttf.workers.dev/privacy.html

---

## How to Use

1. **Install on Windows 11 & Android**
   - Download and run `RigCam-Setup-*.exe` (or extract the portable `RigCam-win-x64.zip`) from [GitHub Releases](https://github.com/CharlieMT/RigCam/releases/latest). The installer automatically registers the native Windows 11 Virtual Camera and configures the Windows Firewall rule for ADB.
   - Install the **RigCam** companion app on your Android 8.0+ smartphone.
2. **Connect via USB or Local Wi-Fi**
   - **USB Mode (Recommended for lowest latency):** Enable *USB Debugging* in Android Developer Options, connect your phone via USB cable, select **USB** in **RigCam Control** on Windows 11, and click **Connect**.
   - **Wi-Fi Mode:** Connect both your PC and phone to the same local Wi-Fi network, enable *Wi-Fi Access* in the Android app, enter the displayed local IP address into **RigCam Control**, and click **Connect**.
3. **Select "RigCam" in Your Video App**
   - Open **OBS Studio**, **Zoom**, **Microsoft Teams**, **Discord**, or any browser-based video tool and choose **RigCam** as your camera input. Any resolution, lens, or exposure adjustments made in **RigCam Control** apply live.

---

## Features (Free & PRO)

| Feature | RigCam Free | RigCam PRO |
| :--- | :--- | :--- |
| **Connection** | USB (ADB) & Local Wi-Fi | USB (ADB) & Local Wi-Fi |
| **Resolution** | `720p` / `1080p FHD` | Up to `4K` & `8K` |
| **Framerate** | `30 fps` | `60` / `120` / `240 fps` |
| **Video Codec** | `H.264` | `H.264` & `HEVC (H.265)` |
| **Cameras** | All Back & Front lenses | All Back & Front lenses |
| **Framing & Stream** | Orientation, Rotation, Bitrate | Orientation, Rotation, Bitrate |
| **Watermark** | Subtle corner watermark | Watermark-free |
| **Pro Camera Controls** | — | Torch (LED), Mirror, Zoom, Exposure, White Balance, **5 User Presets** |

> **Automatic PRO Unlock:** Purchasing a **RigCam PRO** Pass or Lifetime license on Android via Google Play automatically unlocks all PRO features on the Windows 11 desktop app upon connection — no account or license key required.

---

## System Requirements & Security

- **Desktop:** Windows 11 64-bit (build 22000 or newer)
- **Mobile:** Android 8.0 or newer
- **SHA-256 Verification:** Checksums for every release binary are published in the corresponding [GitHub Release notes](https://github.com/CharlieMT/RigCam/releases).
- **Windows SmartScreen:** On first launch of a new independent release, Windows may display a SmartScreen prompt. Click **More info → Run anyway** after verifying the file's SHA-256 hash.

---

## Support & Feedback

Found a bug or have a feature request? Open an issue in the [Issues](https://github.com/CharlieMT/RigCam/issues) tab.
