<div align="center">

# Spatial Consistency in Generative World Models

[![GitHub Stars](https://img.shields.io/badge/GitHub-Star_this_repo-181717?logo=github)](https://github.com/TianYinchen56/Spatial-Consistency-in-World-Models/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](https://github.com/TianYinchen56/Spatial-Consistency-in-World-Models/pulls)

A curated collection of works on **Spatial Consistency in Generative World Models**, focusing on how video/image generation models maintain 3D-consistent worlds across camera movements, long-range exploration, and revisitation.

</div>

---

## Core Question

> When a generative world model produces video, does the underlying "world" remain spatially coherent?

- Can you turn the camera around and come back to the same scene?
- Do multi-view observations of the same object agree geometrically?
- Does the world persist over long trajectories without drifting?

---

## News & Updates
- [2026.05] Repo Launch - Spatial Consistency in World Models is now live!
- [Ongoing] Community Contributions Welcome - Submit papers via PR or open an issue.

---

## Categories

- [Camera Control (Stage 0)](#camera-control)
- [Explicit Geometric Cache (Stage 1)](#explicit-geometric-cache)
- [Implicit Geometry Internalization (Stage 2)](#implicit-geometry-internalization)
- [Long-term Memory (Stage 3-A)](#long-term-memory)
- [Post-training 3D Alignment (Stage 3-B)](#post-training-3d-alignment)
- [Evaluation & Benchmarks](#evaluation--benchmarks)
- [Geometry Foundation Models (Upstream)](#geometry-foundation-models)

> **Last Updated:** 2026-06-09

---

## Camera Control
> Stage 0: The camera can move, but the world doesn't necessarily exist as a persistent 3D entity.

- **MotionCtrl**, "MotionCtrl: A Unified and Flexible Motion Controller for Video Generation". [![arXiv](https://img.shields.io/badge/arXiv-2312.03641-b31b1b.svg)](https://arxiv.org/abs/2312.03641) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/TencentARC/MotionCtrl)
- **CameraCtrl**, "CameraCtrl: Enabling Camera Control for Video Diffusion Models". [![arXiv](https://img.shields.io/badge/arXiv-2404.02101-b31b1b.svg)](https://arxiv.org/abs/2404.02101) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/hehao13/CameraCtrl)

---

## Explicit Geometric Cache
> Stage 1: Generate a frame, estimate depth/point cloud, store in 3D cache, reproject to new viewpoints.

- **GEN3C**, "GEN3C: 3D-Informed World-Consistent Video Generation with Precise Camera Control". [![arXiv](https://img.shields.io/badge/arXiv-2503.03751-b31b1b.svg)](https://arxiv.org/abs/2503.03751) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/nv-tlabs/GEN3C)
- **TrajectoryCrafter**, "TrajectoryCrafter: Redirecting Camera Trajectory for Monocular Videos via Diffusion Models". [![arXiv](https://img.shields.io/badge/arXiv-2503.05638-b31b1b.svg)](https://arxiv.org/abs/2503.05638) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/TrajectoryCrafter/TrajectoryCrafter)
- **Voyager**, "Long-Range and World-Consistent Video Diffusion for Explorable 3D Scene Generation". [![arXiv](https://img.shields.io/badge/arXiv-2506.04225-b31b1b.svg)](https://arxiv.org/abs/2506.04225) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/Tencent-Hunyuan/HunyuanWorld-Voyager)
- **DeepVerse**, "DeepVerse: 4D Autoregressive Video Generation as a World Model". [![arXiv](https://img.shields.io/badge/arXiv-2506.01103-b31b1b.svg)](https://arxiv.org/abs/2506.01103) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/SOTAMak1r/DeepVerse)
- **InSpatio-World**, "InSpatio-World: Real-Time 4D World Simulator with Spatial Prior". [![arXiv](https://img.shields.io/badge/arXiv-2604.07209-b31b1b.svg)](https://arxiv.org/abs/2604.07209) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/inspatio/inspatio-world)

---

## Implicit Geometry Internalization
> Stage 2: Force the video model's internal representations to become geometry-aware.

- **JOG3R**, "JOG3R: Towards 3D-Consistent Video Generators". [![arXiv](https://img.shields.io/badge/arXiv-2501.01409-b31b1b.svg)](https://arxiv.org/abs/2501.01409)
- **Geometry Forcing**, "Geometry Forcing for Video World Models". [![arXiv](https://img.shields.io/badge/arXiv-2507.07982-b31b1b.svg)](https://arxiv.org/abs/2507.07982) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/CIntellifusion/GeometryForcing)
- **FantasyWorld**, "Geometry-Consistent World Modeling via Unified Video and 3D Prediction". [![arXiv](https://img.shields.io/badge/arXiv-2509.21657-b31b1b.svg)](https://arxiv.org/abs/2509.21657) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/Fantasy-AMAP/fantasy-world)
- **VGGT-World**, "Transforming VGGT into an Autoregressive Geometry World Model". [![arXiv](https://img.shields.io/badge/arXiv-2603.12655-b31b1b.svg)](https://arxiv.org/abs/2603.12655) [![GitHub](https://img.shields.io/badge/GitHub-Project-blue)](https://github.com/SimonSun0810/VGGT-World)
- **LFG**, "Geometry-Motion-Aware Video-Centric Foundation World Model". [![arXiv](https://img.shields.io/badge/arXiv-2602.22091-b31b1b.svg)](https://arxiv.org/abs/2602.22091)

---

## Long-term Memory
> Stage 3-A: The world must be revisitable — walk far away and come back to the same layout.

- **WorldMem**, "Long-term Consistent World Simulation with Memory". [![arXiv](https://img.shields.io/badge/arXiv-2504.12369-b31b1b.svg)](https://arxiv.org/abs/2504.12369) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/xizaoqu/WorldMem)
- **WorldPack**, "Compressed Memory Improves Spatial Consistency in Video World Modeling". [![arXiv](https://img.shields.io/badge/arXiv-2512.02473-b31b1b.svg)](https://arxiv.org/abs/2512.02473)
- **WorldCam**, "Interactive Autoregressive 3D Gaming Worlds with Camera Pose". [![arXiv](https://img.shields.io/badge/arXiv-2603.16871-b31b1b.svg)](https://arxiv.org/abs/2603.16871) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/cvlab-kaist/WorldCam)

---

## Post-training 3D Alignment
> Stage 3-B: Use 3D consistency metrics as explicit optimization objectives (RL/RFT reward).

- **World-R1**, "Reinforcing 3D Constraints for Text-to-Video Generation". [![arXiv](https://img.shields.io/badge/arXiv-2604.24764-b31b1b.svg)](https://arxiv.org/abs/2604.24764) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/microsoft/World-R1)

---

## Evaluation & Benchmarks

- **WorldScore**, "A Unified Evaluation Benchmark for World Generation". [![arXiv](https://img.shields.io/badge/arXiv-2504.00983-b31b1b.svg)](https://arxiv.org/abs/2504.00983) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/haoyi-duan/WorldScore)

---

## Geometry Foundation Models
> Upstream tools that enable spatial consistency — not world models themselves, but critical infrastructure.

- **VGGT**, "Visual Geometry Grounded Transformer". [![arXiv](https://img.shields.io/badge/arXiv-2503.11651-b31b1b.svg)](https://arxiv.org/abs/2503.11651) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/facebookresearch/vggt)
- **DUSt3R**, "Geometric 3D Vision Made Easy". [![arXiv](https://img.shields.io/badge/arXiv-2312.14132-b31b1b.svg)](https://arxiv.org/abs/2312.14132) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/naver/dust3r)
- **MASt3R**, "Grounding Image Matching in 3D". [![arXiv](https://img.shields.io/badge/arXiv-2406.09756-b31b1b.svg)](https://arxiv.org/abs/2406.09756) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/naver/mast3r)
- **Depth Anything V2**. [![arXiv](https://img.shields.io/badge/arXiv-2406.09414-b31b1b.svg)](https://arxiv.org/abs/2406.09414) [![GitHub](https://img.shields.io/badge/GitHub-Code-blue)](https://github.com/DepthAnything/Depth-Anything-V2)

---

## Citation
If you find this repository useful, please consider citing it:

```bibtex
@misc{spatialconsistencywm,
  title        = {Spatial Consistency in Generative World Models: A curated paper list},
  author       = {TianYinchen and Contributors},
  howpublished = {\url{https://github.com/TianYinchen56/Spatial-Consistency-in-World-Models}},
  year         = {2026}
}
```
