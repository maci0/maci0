<div align="center">

<img src="banner.svg" width="860" alt="Marcel Wysocki, Senior Principal Architect @ Red Hat, Singapore" />

I build container runtimes and LLM inference infrastructure, from WGSL kernels to multi-node GPU clusters.
For fun, I reverse engineer old games until the rebuilt binaries match byte for byte.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-marcel--w--wysocki-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/marcel-w-wysocki)
![Zig](https://img.shields.io/badge/Zig-F7A41D?style=flat-square&logo=zig&logoColor=black)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![CUDA](https://img.shields.io/badge/GPU-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

</div>

## <img src="prompt.svg" width="28" alt="" /> AI inference, down to the metal

> **🥈** [**agave**](https://github.com/maci0/agave) · An LLM inference engine written from scratch in Zig, with no Python runtime

> **🏅 4th** [**beam**](https://github.com/maci0/beam) · Enough of Ray's API in about 1,400 lines of Python to run vLLM across nodes. Tested on NVIDIA and AMD GPUs

- [**modelfs**](https://github.com/maci0/modelfs) · A shared `/models` filesystem with local NVMe caching and peer-to-peer transfers
- [**cwen**](https://github.com/maci0/cwen) · Qwen inference in pure C with memory-mapped Q4 GGUF weights, AVX-512 kernels and speculative decoding
- [**vllm-spark-0731**](https://github.com/maci0/vllm-spark-0731) · DeepSeek-V4-Flash on two DGX Sparks with FP8 and NVFP4 MLA kernels
- [**vllm-webgpu**](https://github.com/maci0/vllm-webgpu) · A WebGPU backend for vLLM with compute kernels in WGSL
- [**muninn-sidecar**](https://github.com/maci0/muninn-sidecar) · Persistent memory for agents in a Go sidecar
- [**gpustack-modelsync**](https://github.com/maci0/gpustack-modelsync) · Declarative model placement across GPU nodes
- [**toktop**](https://github.com/maci0/toktop) · Like htop for inference engines and the coding agents hammering them
- [**gb10-thermal-toolkit**](https://github.com/maci0/gb10-thermal-toolkit) · A temperature-driven GPU clock governor to keep DGX Spark from shutting down under load
- [**gauntlet**](https://github.com/maci0/gauntlet) · A code review loop that asks coding agents to find and fix issues
- [**clanker**](https://github.com/maci0/clanker) · A Zig agent harness with sandboxed WebAssembly tools

## <img src="prompt.svg" width="28" alt="" /> Reverse engineering

> **🥇** [**guild-rebrew**](https://github.com/maci0/guild-rebrew) · I rebuilt the server DLL for *Europa 1400: The Guild* in C89. MSVC 6 produces a byte-for-byte match

> **🏅 5th** [**rebrew**](https://github.com/maci0/rebrew) · A decompilation workbench that recompiles C and compares the machine code with the original binary

- [**avr2mos**](https://github.com/maci0/avr2mos) · A static translator that turns AVR8 machine code into 6502, 65C02 or 65816 code
- [**recompile-toolchains**](https://github.com/maci0/recompile-toolchains) · Docker build recipes for legacy Windows and DOS compilers
- [**europa1400-networkfix**](https://github.com/maci0/europa1400-networkfix) · A multiplayer fix for The Guild
- [**openmiles**](https://github.com/maci0/openmiles) · An open implementation of the Miles Sound System
- **ct-recomp** · Byte-for-byte reconstruction of Chrono Trigger for the SNES, including the game assets
- [**resembl**](https://github.com/maci0/resembl) · Search for similar assembly code
- [**recoverage**](https://github.com/maci0/recoverage) · A dashboard that tracks how much of a rebuilt binary matches the original
- [**europa1400-lua**](https://github.com/maci0/europa1400-lua) · A Lua console for inspecting and modifying the running game

## <img src="prompt.svg" width="28" alt="" /> 3D Printing

> **🥉** [**ad5m-decomp**](https://github.com/maci0/ad5m-decomp) · Rebuilding FlashForge Adventurer 5M firmware. The DSP executable matches all 261,240 bytes of the original.

- [**phobos**](https://github.com/maci0/phobos) · A lightweight Zig implementation of Moonraker, the API server for Klipper
- [**ReForge**](https://github.com/maci0/reforge) · Experimental firmware for the FlashForge Adventurer 5M Pro that pairs upstream Klipper with the stock touchscreen interface
- [**ff5adm-fw-archive**](https://github.com/maci0/ff5adm-fw-archive) · Stock Adventurer 5M and 5M Pro firmware, checksums and reverse engineering notes

## <img src="prompt.svg" width="28" alt="" /> Runtimes and clusters

> **🏅 6th** [**katamaran**](https://github.com/maci0/katamaran) · Live migration for Kata Containers

- [**hangar**](https://github.com/maci0/hangar) · A Zig daemon that manages QEMU VMs and serves their consoles in a browser
- [**vmetal-openshift**](https://github.com/maci0/vmetal-openshift) · An OpenShift lab with virtual bare metal, emulated Redfish controllers and bonded NICs

## <img src="prompt.svg" width="28" alt="" /> Because I could

- [**wasmux-demo**](https://github.com/maci0/wasmux-demo) · Boot Linux 6.19 in a browser and get a shell, all in WebAssembly
- [**ticker-commentator**](https://github.com/maci0/ticker-commentator) · Live stock charts with play-by-play commentary from local language models
- [**mario-metrics**](https://github.com/maci0/mario-metrics) · A conference demo that sends Super Mario telemetry to New Relic
- [**uhc**](https://github.com/maci0/uhc) · An 8-bit computer with a Python assembler and a C emulator

## <img src="prompt.svg" width="28" alt="" /> Desktop tools

- [**AppAttic**](https://github.com/maci0/appattic) · A disk usage analyzer that finds files left behind by macOS and Linux apps

<div align="center">

*Zig for things that must be fast, Python for things that must exist by Friday.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/maci0/maci0/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/maci0/maci0/output/github-snake.svg" alt="contribution snake" />
</picture>

</div>
