# M5 — Interactive Camera and Progressive Rendering

**Project:** DXRRenderer  
**Milestone:** M5  
**Status:** Implementation complete; final documentation and demonstration packaging in progress  
**Graphics API:** Direct3D 12 / DirectX Raytracing (DXR)

## Overview

M5 introduces interactive camera control to the progressive DXR path tracer. The renderer is no longer limited to a fixed viewpoint: the user can navigate the scene, change the viewing direction, and continue accumulating samples from the new view.

The central requirement is that camera input, camera state, GPU constant updates, and progressive accumulation remain separate responsibilities. A meaningful camera change invalidates the previous image history because those samples were generated for a different view.

## Milestone goals

- Add frame-time-independent camera translation.
- Add mouse-driven yaw and pitch.
- Keep Win32 input handling outside the camera model.
- Centralize input-to-camera behavior in a camera controller.
- Detect camera changes and invalidate stale accumulation.
- Bound progressive accumulation to a configurable maximum of 256 samples per pixel (SPP).
- Keep the application presenting the most recently accumulated image after the sampling limit is reached.

## Controls

| Input | Action |
|---|---|
| `W` / `S` | Move forward / backward |
| `A` / `D` | Move left / right |
| `Shift` | Apply the movement-speed multiplier |
| Hold right mouse button and move mouse | Change view direction |
| Release right mouse button | Stop mouse-look input |

Movement is scaled by frame delta time, so translation is based on elapsed time rather than the number of rendered frames.

## Camera and input architecture

The implementation separates platform input, camera control, camera state, and renderer responsibilities.

```mermaid
flowchart TD
    A[Win32Window<br/>Collects keyboard and mouse input]
    B[CameraController<br/>Translates input and delta time]
    C[Camera<br/>Owns position, orientation and basis]
    D[CameraBuffer<br/>Uploads camera constants]
    E[DXR Renderer<br/>Dispatches rays and manages accumulation]

    A --> B
    B --> C
    C --> D
    D --> E
    C -->|Camera state change| E
    E -->|Reset accumulation history| E
```

### Win32Window

`Win32Window` is responsible for collecting platform input. It tracks key states, right-mouse-button state, and accumulated mouse movement. It also handles capture changes and focus loss so stale input does not remain active after the window loses focus.

The window layer does not calculate camera movement or modify camera orientation.

### CameraController

`CameraController` translates input into camera operations.

Its responsibilities include:

- Reading the current keyboard state.
- Applying frame-time-independent movement.
- Applying the sprint multiplier while Shift is held.
- Consuming mouse deltas while the right mouse button is held.
- Updating yaw and pitch from mouse movement.
- Clamping pitch to avoid the vertical singularity and unwanted camera flips.

### Camera

`Camera` owns the camera's spatial state and derived basis vectors. It exposes operations for changing its view and translating its position while preserving its current viewing direction.

The camera does not depend on Win32 messages or virtual-key codes.

### Renderer and camera constants

The renderer uploads the current camera state through the camera constant buffer before tracing. Camera changes also invalidate progressive accumulation so that samples from an old view are not mixed with samples from the new view.

## Mouse-look model

Mouse look is represented by two angles:

- **Yaw** rotates the view direction around the world-up axis.
- **Pitch** tilts the view direction upward or downward.

Mouse deltas are scaled by mouse sensitivity. Horizontal mouse movement updates yaw; vertical mouse movement updates pitch. Pitch is clamped to the configured maximum magnitude, which is kept below 90 degrees.

The forward direction is reconstructed from the two angles:

\[
\mathbf{forward} =
\begin{bmatrix}
\sin(\text{yaw})\cos(\text{pitch}) \\
\sin(\text{pitch}) \\
\cos(\text{yaw})\cos(\text{pitch})
\end{bmatrix}
\]

The camera's target is then placed one unit along the new forward direction from its current position, and the camera view is rebuilt from that position and target.

See [`assets/camera-mouse-look.svg`](../assets/camera-mouse-look.svg) for the yaw/pitch relationship and forward-vector construction.

## Progressive accumulation and invalidation

Progressive path tracing combines samples over time. That history is only valid while the camera and scene configuration remain unchanged.

When the camera view changes, the renderer:

1. Detects that the camera state has changed.
2. Synchronizes with previously submitted GPU work before modifying the accumulation history.
3. Clears both accumulation textures.
4. Resets the accumulation sample count.
5. Uploads the updated camera constants.
6. Resumes ray dispatching from the new view.

This prevents samples generated from different camera viewpoints from being blended into the same accumulated image.

## Maximum sample count

The current interactive configuration uses a maximum of **256 SPP**.

- Ray dispatch and accumulation-buffer advancement continue while the sample count is below the limit.
- Once 256 SPP is reached, additional path-tracing dispatches stop.
- The application continues its normal frame submission and presentation work so the last accumulated image remains visible.
- A subsequent camera change clears the accumulation history and allows sampling to begin again from the new view.

The cap limits accumulation work; it does not terminate the application or stop swap-chain presentation.

## Validation record

The recorded validation run demonstrated the following sequence:

| Check | Observed result |
|---|---|
| Progressive sampling reaches the configured limit | Diagnostic reports 256 SPP |
| Rendering continues after the limit | Frame command submission and swap-chain presentation continue |
| Camera movement is detected | Camera-change diagnostic is emitted |
| Accumulation history is invalidated | Both accumulation textures are reported cleared |
| Sampling resumes for the new view | Diagnostic returns to 1 SPP and later advances to 16 SPP |
| Application shutdown | Final GPU synchronization and application shutdown report success |

The validation log also shows repeated resets while the camera is still changing. This is expected: each detected view change invalidates the previous history. Once camera movement stops, accumulation can progress for the settled view.

## Demonstration material

The camera-look diagram is included in `docs/assets/`.

A separate renderer capture was supplied during documentation preparation. It shows the rendered scene and its three material examples:

- Red diffuse sphere.
- Blue metallic sphere.
- Copper-toned anisotropic sphere.

The supplied 30-second capture is best treated as a **scene/render preview**. It does not, by itself, establish that camera movement is demonstrated throughout the clip. A dedicated interactive walkthrough should show keyboard movement, right-mouse look, accumulation reset, and resumed sampling.

## Scope and implementation boundaries

M5 focuses on interactive camera control and progressive-rendering behavior. It does not change the renderer's light-transport model or claim a new performance result.

The renderer implementation remains private. This documentation is intended to communicate architecture, behavior, design decisions, and validation evidence without publishing implementation source code.

## Completion summary

M5 establishes an interactive camera workflow around the progressive DXR renderer:

- Platform input is isolated in the window layer.
- Camera-control policy is isolated in `CameraController`.
- Camera state and basis construction remain owned by `Camera`.
- The renderer updates camera constants and invalidates stale accumulation.
- Progressive sampling is bounded at 256 SPP while presentation remains active.

The next documentation task is to produce a concise interactive demonstration that visibly connects camera input, accumulation invalidation, and resumed progressive rendering.
