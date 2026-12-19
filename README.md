# DungeonGhosts

A Unity 3D game prototype created for a university Game Programming course (*Gameprogramming Beleg*).

## Overview

Built with Unity's Universal Render Pipeline (URP), Cinemachine, and the Unity Input System, featuring third-person character movement and camera controls.

> **Note:** VR support (via the XR Interaction Toolkit, OpenXR, and Oculus packages) was originally planned and is still part of the project setup, but was dropped on the professor's advice to avoid hardware compatibility issues during testing and grading (as development used a personal VR headset).

## Structure

- `Assets/Scenes/` - Unity scenes (`BasicScene`, `SampleScene`, `Test`, `TestNoneVR`)
- `Assets/Scipts/` - C# player movement, character controller, input actions, and third-person camera scripts
- `Assets/Settings/` - URP quality and project configuration assets
- `Assets/XR/` & `Assets/XRI/` - leftover OpenXR, Oculus, and XR Interaction Toolkit settings from the initial VR plan
- `Packages/` & `ProjectSettings/` - Unity package manifest and project settings

## Setup

Requires Unity `2022.3.5f1` (or a compatible `2022.3 LTS` editor).

```bash
git clone https://github.com/Asujiro/DungeonGhosts.git
```

1. Open Unity Hub and click **Add project from disk**.
2. Select the cloned `DungeonGhosts` directory.
3. Open the project and load a scene from `Assets/Scenes/`.
