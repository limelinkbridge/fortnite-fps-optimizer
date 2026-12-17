<div align="center">

# Fortnite FPS Optimizer

**Squeeze every frame out of Unreal Engine without touching your GPU drivers.**

[![Windows](https://img.shields.io/badge/OS-Windows-blue)](https://github.com) [![Category](https://img.shields.io/badge/Type-Optimizer-green)](https://github.com) [![License](https://img.shields.io/badge/License-MIT-yellow)](https://github.com)

</div>

<img src="FPSFortnite.png" alt="Fortnite FPS Optimizer Interface" width="100%">

You drop into Tilted Towers and the frame time spikes just as you peek a corner. The stutter costs you the duel. This tool locks your config to competitive standards, kills background noise, and forces the engine to prioritize input over pretty shadows. You get stable frames when it matters.

## 🚀 Quick start

1. Download the archive from the section below.
2. Extract the folder to your desktop or a dedicated tools directory.
3. Close Fortnite completely. Right-click `Install.exe` and select **Run as administrator**.
4. Press the hotkey (default: `F1`) to apply the "Competitive Low-Latency" profile.

No compiler. No driver installation. Just a single executable that edits local config files and adjusts Windows power settings.

## 🛡️ Before the first launch

*   **SmartScreen/Defender:** Windows flags unsigned executables. Click "More info" -> "Run anyway" or add the tool's folder to your antivirus exclusions. It edits text files, not memory.
*   **VC++ Redistributable:** If the app refuses to start, install the latest Microsoft Visual C++ Redistributable (x64). Most gaming PCs have this, but clean installs do not.
*   **Close Overlays:** Discord, MSI Afterburner, and RivaTuner Statistics Server inject hooks that conflict with config editors. Close them before applying profiles.
*   **Display Mode:** For the best results, switch Fortnite to **Fullscreen Exclusive** or **Borderless Windowed** after running the tool. Some Windows optimizations only stick in these modes.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| ⚡ **Config Hardening** | Forces `PerformanceMode`, disables V-Sync, and locks frame generation to off. |
| 🗑️ **Background Cleanup** | Stops 15+ non-essential Windows services (SysMain, SearchIndexer) while the game runs. |
| 🖱️ **Input Lag Reduction** | Sets mouse polling rate priority and disables pointer acceleration in Windows registry. |
| 🎨 **Graphics Presets** | Applies Epic-approved competitive settings: low shadows, no post-processing, high view distance. |
| 💾 **Auto-Backup** | Creates a timestamped backup of `GameUserSettings.ini` before any change. One-click revert. |
| 🔋 **Power Plan Switch** | Forces Windows to "High Performance" mode and prevents CPU core parking during gameplay. |
| 📊 **Session Stats** | Displays current FPS cap, resolution scale, and active service count in the tool overlay. |

## ⚙️ Settings that matter

*   **View Distance:** Set to **Far** or **Epic**. Seeing enemies early is worth the 2-3 FPS cost. Do not set this to Near.
*   **Rendering Mode:** The tool defaults to **Performance Mode (Alpha)**. If you have a high-end GPU (RTX 3070+), switch the profile to "DX12 Competitive" for better texture clarity.
*   **NVIDIA Reflex:** The tool enables this automatically. Ensure your monitor supports G-Sync/FreeSync if you use it, or turn it off to avoid input delay conflicts.
*   **Background Apps:** The "Aggressive Cleanup" toggle stops browser hardware acceleration. If you stream with Chrome open, disable this toggle.

## 🙋 Who it's for

*   **The Low-Spec Grinder:** You play on a laptop or integrated graphics. You need every available cycle for rendering, not Windows search indexing.
*   **The Competitive Pusher:** You have a 240Hz monitor but feel micro-stutters. You want consistent frame times, not just high averages.
*   **The Config Resetter:** You accidentally changed a setting and can't find it. You want a one-button restore to known-good competitive values.

## 📋 Requirements

| Component | Specification |
| :--- | :--- |
| **OS** | Windows 10 (20H2+) or Windows 11 |
| **Runtime** | Microsoft Visual C++ Redistributable (x64) |
| **Rights** | Administrator privileges required for service management |
| **Anti-Cheat** | User-space only. Edits `.ini` files and Windows Registry. No memory injection. |
| **Disk** | < 10 MB for the tool itself |

> ⚠️ **Note:** Anti-cheat systems like Easy Anti-Cheat monitor file integrity. This tool modifies config files *while the game is closed*. It does not touch game memory while running. However, always test on an account you can afford to lose. Settings may reset after major game patches.

## 💡 Tips

*   **Reapply After Updates:** Fortnite updates often overwrite `GameUserSettings.ini`. Run the tool and press `F1` again after every patch.
*   **Monitor Temperatures:** The "High Performance" power plan removes CPU throttling. Watch your temps. If you thermal throttle, your FPS will drop harder than if you had stayed balanced.
*   **Mouse Polling:** If your mouse feels jittery after applying the input lag fix, check your mouse software. Some drivers conflict with the raw input flag this tool sets.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
This tool operates entirely in user-space. It edits standard configuration files and Windows settings that you can change manually. It does not inject code into the game process. While no third-party tool is 100% risk-free, this method is widely considered safe compared to memory-based cheats.
</details>

<details>
<summary>Why does Windows Defender flag this?</summary>
Because it modifies system services and registry keys. It is an unsigned executable. Add the folder to your exclusions to prevent false positives.
</details>

<details>
<summary>Does it need admin rights?</summary>
Yes. Stopping Windows services and changing power plans requires elevated privileges. Without admin rights, the tool can only edit game config files.
</details>

<details>
<summary>Does it survive a game update?</summary>
The tool survives, but your settings might not. Fortnite often resets configs to default after a patch. Keep the tool handy to re-apply your profile in seconds.
</details>

<details>
<summary>Can I make my own profiles?</summary>
The current build includes three preset profiles: "Low Spec," "Competitive," and "Stream Friendly." Custom profile editing is not yet supported in the UI.
</details>

<details>
<summary>Where are configs stored?</summary>
Backups are stored in the `backups` folder inside the tool's directory. Your live config is in `%LOCALAPPDATA%\FortniteGame\Saved\Config\WindowsClient`.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Nothing happens on hotkey** | Ensure the game is closed. Run the tool as Admin. Check if your antivirus blocked the exe. |
| **Game crashes on launch** | Restore the backup from the `backups` folder. Your config may have a corrupt value. |
| **Settings ignored** | Launch Fortnite, go to Video Settings, and click "Apply" once. This forces the engine to read the new `.ini` values. |

## 📥 Download

1. Get the archive from the link below.
2. Extract it to a folder.
3. Run the executable.

👉 **[Get the latest build](https://fortnite-fps.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial project, not affiliated with or endorsed by Epic Games.
