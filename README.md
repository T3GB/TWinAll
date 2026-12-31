<div align="center">
  <img src="assets/logo.webp" width="136" alt="TWinAll">
  <h1>TWinAll · TRemote · TMedia</h1>
  <p>Windows tools for managing your PC, connecting from your phone and working with media.</p>
  <p><a href="#downloads"><strong>Downloads</strong></a> · <a href="#in-app-updates">Updates</a> · <a href="#features">Features</a> · <a href="https://github.com/T3GB/TWinAll/releases">Release history</a> · <a href="https://github.com/T3GB/TWinAll/issues">Support</a></p>
</div>

## Downloads

Choose the app you need for **Windows 11 x64**. Each installer works independently.

| App | What you can do | Windows installer |
| --- | --- | --- |
| **TWinAll 5.1.25** | Monitor performance, troubleshoot Windows, organize files and use the built-in media tools. | [Download TWinAll · 140.57 MiB](https://github.com/T3GB/TWinAll/releases/download/v5.1.25/TWinAll-Setup.exe) |
| **TRemote 1.2.7** | View your PC screen, control it from a phone browser and transfer files between devices. | [Download TRemote · 140.57 MiB](https://github.com/T3GB/TWinAll/releases/download/v5.1.25/TRemote-Setup.exe) |
| **TMedia 1.1.8** | Compress video, make GIFs, edit images and download supported media without installing the full suite. | [Download TMedia · 140.57 MiB](https://github.com/T3GB/TWinAll/releases/download/v5.1.25/TMedia-Setup.exe) |

## In-app updates

Open **Settings** in the app you want to update. If you have an older version without these controls, save your work, close the app and run its installer above once.

Each app checks for new versions independently. When a signed update is available, you can review the release notes and choose whether to download it. Background downloads are optional. The app checks the installer against the signed release information and asks before opening setup.

## Features

### TRemote

Pair your browser using the QR code or invitation from the desktop app. Keep the invitation private. Review remembered devices and remove any device you no longer use.

### TMedia

Use the standalone app for media tasks or open TMedia inside TWinAll. The standalone installer includes FFmpeg, ffprobe, yt-dlp and Deno.

### TWinAll

| TWinAll tool | What you can do |
| --- | --- |
| **Overview** | Open frequently used tools and check system activity. |
| **TMonitor** | Track CPU, GPU and memory use, inspect processes and check drive health. The live view refreshes every two seconds. |
| **TNetwork** | Test connection speed, check latency and see which apps are connected. |
| **TFile Manager** | Find large files, explore folders and review cleanup options. |
| **TRepair** | Run Windows repair tools and check installed apps for updates. |
| **TClipboard** | Search clipboard history, pin important items and paste from a shortcut. |
| **TMedia** | Compress videos, edit images, create GIFs and download supported media. |
| **TGearTest** | Test peripherals and check input responses. |
| **TAdvanced** | Set application limits, manage startup items and review Windows settings in TOptimizer. |

### Quick tools

Pick a screen color with **TPixel**, copy text from a screenshot with **TOCR**, or keep a floating **TTimer** on screen. **TTimestamp** formats Discord timestamps and **TPrivacy** shows recent camera and microphone access.

Open **Settings** to customize shortcuts, change the accent color or launch TWinAll with Windows.

### System requirements

- Windows 11 x64 and Microsoft Edge WebView2.
- Some system changes and drive diagnostics require administrator access.
- TMonitor detects temperature sources automatically. CPU and memory temperatures, fan speeds and drive statistics depend on available sensors, drivers and permissions.
- TMedia downloads depend on site support and network access.

### Before you report a problem

Include the app name, version, Windows build and steps to reproduce the issue in your [GitHub report](https://github.com/T3GB/TWinAll/issues). For missing sensor readings, include the hardware model.

## Updates and verification

Open **Settings** and select **Check for updates**. You can also browse the [release history](https://github.com/T3GB/TWinAll/releases).

<details>
<summary>Verify TWinAll 5.1.25 with SHA-256</summary>

Run this command in PowerShell from your download folder and compare the result with the hash below.

```powershell
(Get-FileHash .\TWinAll-Setup.exe -Algorithm SHA256).Hash
```

`4ad6f26477275254fbb00a137f45e210ef71537888b36ee5b4e79f466597a676`

</details>
