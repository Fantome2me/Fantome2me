<p align="center">
  <img src="assets/banner-full.jpg" width="100%" alt="Desktop wallpaper — full frame" />
</p>

# 🎮 Fan2me

**Technical Artist · Real-time Rendering · UE5 Tooling**

A (self-described) N00b TA and CG Artist — building effects, shaders, and the tools that make them.

[![UE](https://img.shields.io/badge/Unreal%20Engine-5.8-0E1128?logo=unrealengine)](https://www.unrealengine.com)
[![C++](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus)](https://isocpp.org)
[![HLSL](https://img.shields.io/badge/HLSL-Shaders-5C2D91)]()
[![Python](https://img.shields.io/badge/Python-Tooling-3776AB?logo=python&logoColor=white)](https://www.python.org)

---

## Interests

`C++` · `HLSL` · `Unreal Engine` · `Nanite` · `Substrate` · `Ray Marching` · `Tone Mapping`
`Niagara` · `Houdini` · `Python Tooling` · `Unity URP` · `Neural Rendering`

---

## Projects

### 🧠 [NeuralToneMapper](https://github.com/Fantome2me/UE_Plugin_NeuralToneMapper)
An Unreal Engine 5.8 plugin that replaces UE's hard-coded ACES curve with a tone curve **computed
every frame by a 327K-parameter network** — driven by image edges, the luminance histogram, and the
display's real EDID brightness capability. The curve is baked into a 33³ LUT, so the per-pixel cost
is ~0 ms, and the same weights give different results on a 100-nit SDR panel and a 1000-nit HDR one.
`UE 5.8` · `C++` · `ONNX` · `D3D12` · `MIT`

### 🌌 [StarSky](https://github.com/Fantome2me/UE_ArtEffect_StarSky)
A dynamic **starfield / nebula / aurora** sky for UE 5.8: a global compute shader renders the whole
cube in one dispatch (~700 iterations per texel) into a 512×512×6 float cube target, throttled to
12 Hz and sampled by an unlit sky material on a 1 km dome with SkyLight real-time capture —
StarNest fractal nebula, point stars and layered aurora curtains, all tuned by compile-time constants.
`UE 5.8` · `C++` · `HLSL` · `Compute Shader`

### 🌊 [HissConveyanceSpline](https://github.com/Fantome2me/UE_ArtEffect_HissConveyanceSpline)
A Hiss-style guidance line built as a chain instead of a trail: Niagara particles follow the spline →
their motion is projected into a screen-space velocity field → a Niagara **Grid2D Navier–Stokes**
solve turns it into curl and swirl → composited with scene depth for a translucent fluid look.
`UE 5.8` · `C++` · `Niagara` · `RenderTarget`

### 🧩 [AgentSkill_UEBluePrint](https://github.com/Fantome2me/AgentSkill_UEBluePrint)
An **agent skill**, not a plugin: it teaches an AI agent to classify which UE graph it is touching
(Material / Niagara / UMG / Blueprint), use the right API for that subsystem, then **audit the graph
and lay it out like it was hand-wired** — instead of dumping every node at the origin.
`Python` · `UE 5.8` · `AI Agent` · `Editor Tooling`

### 🛠 [Nanite Modification](https://github.com/Fantome2me/UE_Modification_Nanite)
Self-modification experiments on Unreal's Nanite pipeline — cluster data, culling and raster paths
poked at from the engine side.
`UE` · `C++` · `Nanite`

### 🎨 [Unity URP Shader Kit](https://github.com/Fantome2me/Unity-URP-Standard-Base-Unlit-Shader)
A minimal Unity URP shader framework (Standard / Base / Unlit) plus a side-by-side reference of how
URP's functions and built-in variables differ from the Built-in pipeline — the cheat sheet I kept
reaching for while porting.
`Unity` · `URP` · `HLSL` · `ShaderLab`

---

## Notes to self

- Substrate: closure tree, coverage algebra, the two-penetration weighting — with diagrams
- Screen-space effects: SSAO / SSR / SSGI internals, and where the CPU/GPU boundary really sits
- OpenPBR vs UE PBR — material and lighting model comparison

---

> Study Light. Build Tools. Build Yourself.
