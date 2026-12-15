# Atharva Mohite

### Rendering Systems Engineering | Real-Time & Offline Rendering

I am an aspiring Rendering Systems Engineer focused on understanding and building high-performance rendering systems.

My interests lie at the intersection of graphics programming, GPU architecture, rendering algorithms, and performance engineering.

Currently, I am developing a **DirectX 12 / DirectX Raytracing (DXR) progressive path tracer**, exploring physically based rendering, GPU-accelerated light transport, and rendering-system architecture.

---

## Featured Project

# DXR Progressive Path Tracer

A physically based progressive path tracer developed using C++, DirectX 12, and DXR.

![DXR Hero Render](assets/dxr-hero-render.png)

### Renderer Architecture

The renderer is organised around distinct stages, from scene representation and ray-tracing execution to progressive accumulation and presentation.

![DXR Renderer Architecture](assets/dxr-renderer-architecture.png)

### Technical Highlights

* DirectX Raytracing (DXR) pipeline architecture
* Bottom-Level and Top-Level Acceleration Structures (BLAS / TLAS)
* GPU ray generation, miss, and hit shader stages
* Physically based material models
* Area-light sampling and Multiple Importance Sampling (MIS)
* Monte Carlo path tracing and progressive accumulation
* Anisotropic microfacet BRDFs
* GPU workload inspection using NVIDIA PIX

*The renderer's source code is private. This showcase focuses on technical architecture, engineering decisions, experiments, and visual results.*

---

## Rendering Experiments

### 1. Anisotropic Material Response

Exploring how anisotropy changes the directional distribution of specular reflections.

![Anisotropy Study](assets/Impact%20of%20Anisotropy.png)

### 2. Metallic Material Response

Comparing material appearance under different metallic configurations.

![Metallic Study](assets/Impact%20of%20Metallic.png)

### 3. Progressive Accumulation

Observing image convergence and noise reduction at different samples-per-pixel levels.

![Samples Per Pixel Study](assets/Impact%20of%20Samples%20Per%20Pixel.png)

---

## GPU Profiling & Performance Analysis

Using NVIDIA PIX to inspect the renderer's GPU workload, ray-tracing dispatches, resource bindings, and execution timeline.

![PIX GPU Capture](assets/dxr-pix-gpu-capture.png)

Profiling is an important part of understanding how rendering workloads behave on actual hardware.

---

## Technical Interests

* Rendering Systems & Engine Architecture
* Physically Based Rendering
* DirectX 12 & DirectX Raytracing
* GPU Programming & Shader Architecture
* Ray Tracing, Path Tracing & Global Illumination
* GPU Profiling & Performance Engineering
* Memory Systems & Data-Oriented Design

---

## Engineering Philosophy

I believe strong rendering systems are built through mathematical foundations, architectural discipline, physical correctness, and careful performance analysis.

My goal is to understand not only how rendering techniques work, but also how they behave on actual GPU hardware.

---

*Currently learning, building, profiling, and exploring the foundations of modern rendering systems.*
