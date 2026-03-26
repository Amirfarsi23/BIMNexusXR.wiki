# Setup & Installation

## Prerequisites

- Unity Hub installed
- Unity 2022.3.11f1 with Android Build Support module
- Meta Quest 2 or Quest 3 headset
- Meta developer account — developer.oculus.com (free)
- BIM Nexus Flask backend running — github.com/Amirfarsi23/bim-nexus

## Unity version

Use **Unity 2022.3.11f1 LTS** — most stable version for Meta XR SDK.
Unity 6 has compatibility issues with Meta XR SDK 72.x.

## Cloning the project

```bash
git clone https://github.com/Amirfarsi23/BIMNexusXR.git
cd BIMNexusXR
```

Open Unity Hub → Add → select the cloned folder → open with Unity 2022.3.11f1.

## Required packages

| Package | Version | Source |
|---|---|---|
| Meta XR All-in-One SDK | 72.0.0 | Unity Asset Store (free) |
| XR Plugin Management | latest | Unity Package Manager |
| GLTFUtility | latest | GitHub — Siccity/GLTFUtility |

## Build settings

- Platform: **Android**
- Minimum API Level: **Android 10 (API 29)**
- Target API Level: **Automatic (highest installed)**
- Scripting Backend: **IL2CPP**
- Target Architecture: **ARM64**

## Connecting Quest 2 for testing

1. Enable Developer Mode on Quest:
   - Open Meta mobile app → headset settings → Developer Mode → On
2. Connect Quest to PC via USB-C cable
3. Put on headset → accept "Allow USB debugging" prompt
4. In Unity → File → Build Settings → click **Refresh** next to Run Device
5. Your Quest should appear in the device list
