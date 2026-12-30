# The Kestrel Suite

Free, open-source Windows apps for PC gaming and clips. No Python needed for the downloads.

![Python](https://img.shields.io/badge/Python-3776ab?logo=python&logoColor=white) ![PyQt6](https://img.shields.io/badge/PyQt6-41cd52?logo=qt&logoColor=white) ![OpenGL](https://img.shields.io/badge/OpenGL-5586a4?logo=opengl&logoColor=white) ![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?logo=ffmpeg&logoColor=white) ![faster-whisper](https://img.shields.io/badge/faster--whisper-22d3ee) ![Windows](https://img.shields.io/badge/Windows-64--bit-0078d4) ![License](https://img.shields.io/badge/License-GPL%20v3-blue)

| App | What it does | Direct download |
|---|---|---|
| [**Kestrel Launcher**](https://github.com/runhavocc/kestrel-launcher) | Game library that finds installed games and tracks playtime | [KestrelLauncher.zip](https://github.com/runhavocc/kestrel-launcher/releases/latest/download/KestrelLauncher-v1.0.0-win64.zip) |
| [**Kestrel Hub**](https://github.com/runhavocc/kestrel-hub) | One window to launch, stop and theme the suite | [KestrelHub.zip](https://github.com/runhavocc/kestrel-hub/releases/latest/download/KestrelHub-v1.0.0-win64.zip) |
| [**KestrelClip**](https://github.com/runhavocc/kestrel-clip) | Instant replay with FFmpeg and NVENC | [KestrelClip.zip](https://github.com/runhavocc/kestrel-clip/releases/latest/download/KestrelClip-v1.0.0-win64.zip) |
| [**KestrelBoost**](https://github.com/runhavocc/kestrel-boost) | Process priority, power plan and RAM tool for gaming | [KestrelBoost.zip](https://github.com/runhavocc/kestrel-boost/releases/latest/download/KestrelBoost-v1.0.0-win64.zip) |
| [**KestrelCut**](https://github.com/runhavocc/kestrel-cut) | Local AI prompt video editor | [KestrelCut.zip](https://github.com/runhavocc/kestrel-cut/releases/latest/download/KestrelCut-v1.0.0-win64.zip) |

Extract every zip into the same parent folder so the apps can find each other. The builds are unsigned, so Windows SmartScreen may warn on first run.

## Zero telemetry

No telemetry, no accounts and no ads in any Kestrel app. They go online only for features that need it:

- **Kestrel Launcher:** cover art and the ping tester.
- **KestrelClip:** downloads FFmpeg if you don't have it.
- **KestrelCut:** downloads the Whisper speech model the first time you make captions. The optional AI Director talks to Ollama on your own PC.
- **Kestrel Hub** and **KestrelBoost:** nothing.

The full source is public under the GPL v3, so you can check.
