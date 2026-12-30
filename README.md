<div align="center">

<img src="https://raw.githubusercontent.com/runhavocc/kestrel-hub/main/logo.png" width="120" alt="Kestrel Hub logo">

# Kestrel Suite

**Free, open-source Windows 11 utilities for PC gaming and clips.**

![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776ab?logo=python&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-GUI-41cd52?logo=qt&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-backgrounds-5586a4?logo=opengl&logoColor=white)
![NVIDIA NVENC](https://img.shields.io/badge/NVIDIA-NVENC-76b900?logo=nvidia&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-video-007808?logo=ffmpeg&logoColor=white)
![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue)

[**Website**](https://runhavocc.github.io/) · [**Download Kestrel Hub**](https://github.com/runhavocc/kestrel-hub/releases/latest)

<img src="https://raw.githubusercontent.com/runhavocc/kestrel-hub/main/demo.gif" width="960" alt="Kestrel Hub demo">

</div>

## Suite comparison

| Tool | What it does | Tech stack | Source | Download |
|---|---|---|---|---|
| **Kestrel Hub** | Launch, stop and theme the suite from one window | Python, PyQt6, OpenGL, psutil | [Source](https://github.com/runhavocc/kestrel-hub) | [`.zip`](https://github.com/runhavocc/kestrel-hub/releases/latest/download/KestrelHub-v1.0.0-win64.zip) |
| **Kestrel Launcher** | Finds installed games and tracks playtime | Python, PyQt6, OpenGL, pywin32 | [Source](https://github.com/runhavocc/kestrel-launcher) | [`.zip`](https://github.com/runhavocc/kestrel-launcher/releases/latest/download/KestrelLauncher-v1.0.0-win64.zip) |
| **KestrelClip** | Instant replay recording | Python, PyQt6, OpenGL, FFmpeg, NVENC | [Source](https://github.com/runhavocc/kestrel-clip) | [`.zip`](https://github.com/runhavocc/kestrel-clip/releases/latest/download/KestrelClip-v1.0.0-win64.zip) |
| **KestrelBoost** | Process priority, power plan and RAM tool | Python, PyQt6, OpenGL, psutil | [Source](https://github.com/runhavocc/kestrel-boost) | [`.zip`](https://github.com/runhavocc/kestrel-boost/releases/latest/download/KestrelBoost-v1.0.0-win64.zip) |
| **KestrelCut** | Local AI prompt video editor | Python, PyQt6, OpenGL, FFmpeg, NVENC, faster-whisper | [Source](https://github.com/runhavocc/kestrel-cut) | [`.zip`](https://github.com/runhavocc/kestrel-cut/releases/latest/download/KestrelCut-v1.0.0-win64.zip) |

No Python needed for the downloads. Extract every zip into the same parent folder so the apps can find each other. KestrelClip needs an NVIDIA GPU, and KestrelCut needs FFmpeg on PATH. The builds are unsigned, so Windows SmartScreen may warn on first run.

## Zero telemetry

No telemetry, no accounts and no ads in any Kestrel app. They go online only for features that need it:

- **Kestrel Launcher:** cover art and the ping tester.
- **KestrelClip:** downloads FFmpeg if you don't have it.
- **KestrelCut:** downloads the Whisper speech model the first time you make captions. The optional AI Director talks to Ollama on your own PC.
- **Kestrel Hub** and **KestrelBoost:** nothing.

The full source is public under the GPL v3, so you can check.
