# System Architecture and Design

CamNinja is designed around a decoupled, modular architecture ensuring strict separation of concerns across Vision, Physics, Audio, and Rendering pipelines.

```mermaid
flowchart TD
    subgraph Input Layer
        Cam[Webcam / Selfie Camera] --> Vision[MediaPipe HandLandmarker]
        Touch[Touchscreen / Mouse] --> DirectInput[Direct Coordinate Injection]
    end

    subgraph Core Engine
        Vision --> Kinematics[One-Euro Filter & Kinematics]
        DirectInput --> Kinematics
        Kinematics --> Blade[Blade Trail Generator]
        Blade --> CCD[Continuous Collision Detection]
        Spawner[Dynamic Wave Spawner] --> Entities[Parabolic Physics Simulation]
        CCD --> Score[Score & Combo Multiplier Engine]
    end

    subgraph Presentation & Audio
        Entities --> Renderer[Locked 60 FPS Render Canvas]
        Score --> HUD[Mobile / Desktop HUD & PIP Overlay]
        CCD --> Audio[Procedural Sound Synthesizer + BGM]
    end
```

## Core Modules

* **GameStateManager:** Finite State Machine managing MENU, PLAYING, GAME_OVER, SLOW-MO FREEZE, and FRENZY states.
* **ScoreManager:** Manages real-time score accumulation, combo chaining windows (350ms), life deductions, and persistent storage.
* **AssetLoader:** Memory pre-caching with 6-degree quantized sprite rotations for $O(1)$ lookups.