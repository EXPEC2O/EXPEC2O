
  <div align="center">

# Kondwani Muwowo
### Building AI-native systems for the world's most constrained environments.

`Kitwe, Zambia` · `Computer Engineering @ CBU` · `Embedded AI Systems`

</div>

---

## What I'm working on

**⚡ FusionOS + FusionChip A1**
An AI-native OS demo ru| HDL simulation | VHDL · GHDL · GTKWave |running on a simulated heterogeneous System-in-Package — 6 compute domains (CPU, GPU, TPU, NPU, LPU, DPU) where AI inference is a first-class kernel primitive, not an application layer. Prototyped on real hardware: Dell Latitude 7490 running Ollama, Arduino Uno handling domain control via serial, with a live LCD domain display.

> Think Apple Silicon's hardware-OS co-design, rebuilt ground-up for offline AI on constrained hardware.

**🤖 LACE — Lightweight Agent for Constrained Environments**
A coding agent framework designed around weak local LLMs. Includes a custom tool registry, SQLite-backed state tracker, loop detection, and a ModelRouter that separates reasoning from execution. Research angle: benchmarking structured agentic behavior on models that most agent frameworks assume you won't use.


**Crop Disease Detection**
identifying crop diseases from leaf photos for Zambian farmers. Baseline classifier trained in C++, plus an experimental potato LoRA. [View project](https://github.com/EXPEC2O/crop-disease-detection)


---
<div align="center">

# FusionOS + FusionChip A1

**An AI-native operating system prototype with a simulated heterogeneous System-in-Package architecture.**

*What does an OS look like when AI inference is a first-class kernel primitive — not an afterthought?*

`Python` `Arduino` `VHDL` `Ollama` `Fedora Linux`

</div>

---

## The Problem

Every modern OS was designed around CPUs. AI inference was bolted on later — as an app, a library, a cloud call. The OS has no idea what the silicon is doing.

FusionOS is built differently. The kernel knows the chip topology. It routes tasks to compute domains based on workload type, not just CPU availability. And it does this **offline** — no cloud, no connectivity required. Because in Zambia, and most of the world, that's the only option that actually works.

---

## Architecture: FusionChip A1

A simulated heterogeneous System-in-Package with 6 compute domains, managed by the FusionFabric scheduler.
