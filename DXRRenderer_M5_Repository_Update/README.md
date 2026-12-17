# Atharva Mohite
### Rendering Systems Engineering | Real-Time & Offline Rendering


### M5 — Interactive Camera & Progressive Rendering

M5 introduces interactive camera navigation to the progressive DXR path tracer, connecting platform input, camera control, camera-state updates, and accumulation invalidation.

**Implemented capabilities**
- Frame-time-independent WASD camera movement
- Shift movement-speed boost
- Right-mouse-button mouse look with yaw and pitch
- Pitch clamping to keep camera orientation stable
- Separation between Win32 input handling, camera control, and camera state
- Camera-change detection and progressive accumulation reset
- A configurable 256 samples-per-pixel (SPP) accumulation limit
- Continued frame presentation after the sampling limit is reached

**Architecture and implementation notes**

The platform window layer collects input. `CameraController` translates input and frame delta time into camera operations. `Camera` owns position, orientation, and its basis vectors. The renderer updates camera constants and invalidates accumulated history when the view changes.

[Read the M5 technical documentation](docs/milestones/M5-interactive-camera.md).

![Camera mouse-look yaw and pitch diagram](docs/assets/camera-mouse-look.svg)

---


Currently learning, building, profiling, and exploring the foundations of modern rendering systems.
