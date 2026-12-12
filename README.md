![Marcel Wysocki, Senior Principal Architect at Red Hat in Singapore](banner.svg)

I build container runtimes and work on Kubernetes internals. I wrote [beam](https://github.com/maci0/beam) to find out how much of Ray vLLM actually needs to run across two machines.

I also reverse engineer old games. For *Europa 1400: The Guild*, I rebuilt the server DLL in C89 and got MSVC 6 to produce the original binary, byte for byte.

[LinkedIn](https://www.linkedin.com/in/marcel-w-wysocki) · [All repositories](https://github.com/maci0?tab=repositories)

## A few projects to start with

| Project | What I built |
| --- | --- |
| [beam](https://github.com/maci0/beam) | About 1,400 lines of Python that implement enough of Ray's API to run vLLM across multiple nodes. I tested it on NVIDIA and AMD GPUs. |
| [agave](https://github.com/maci0/agave) | An LLM inference engine written from scratch in Zig. |
| [guild-rebrew](https://github.com/maci0/guild-rebrew) | The C89 source for that server DLL. The [rebrew](https://github.com/maci0/rebrew) workbench compares each compiled function with the original. |
| [wasmux-demo](https://github.com/maci0/wasmux-demo) | Linux 6.19 compiled to WebAssembly. You can boot it in a browser and get a shell. |

## More projects

<details>
<summary>Inference and GPU clusters</summary>

- [cwen](https://github.com/maci0/cwen) · Qwen on CPUs in pure C, with AVX-512 kernels and speculative decoding
- [vllm-webgpu](https://github.com/maci0/vllm-webgpu) · A WebGPU backend for vLLM with compute kernels in WGSL
- [vllm-spark-0731](https://github.com/maci0/vllm-spark-0731) · Serving DeepSeek-V4-Flash across two DGX Sparks
- [modelfs](https://github.com/maci0/modelfs) · A shared `/models` filesystem with local NVMe caching and peer-to-peer transfers
- [gpustack-modelsync](https://github.com/maci0/gpustack-modelsync) · Declarative model placement across GPU nodes
- [toktop](https://github.com/maci0/toktop) · A terminal monitor for inference engines and the agents using them
- [gb10-thermal-toolkit](https://github.com/maci0/gb10-thermal-toolkit) · A GPU clock governor that responds to DGX Spark temperatures

</details>

<details>
<summary>Containers, virtual machines and OpenShift</summary>

- [katamaran](https://github.com/maci0/katamaran) · Live migration for Kata Containers
- [hangar](https://github.com/maci0/hangar) · A Zig daemon that manages QEMU VMs and serves their consoles in a browser
- [vmetal-openshift](https://github.com/maci0/vmetal-openshift) · An OpenShift lab with virtual bare metal, emulated Redfish controllers and bonded NICs

</details>

<details>
<summary>Game reconstruction and binary tools</summary>

- [europa1400-networkfix](https://github.com/maci0/europa1400-networkfix) · A multiplayer fix for The Guild
- [europa1400-lua](https://github.com/maci0/europa1400-lua) · A Lua console for inspecting and modifying the running game
- [openmiles](https://github.com/maci0/openmiles) · An open implementation of the Miles Sound System
- [recompile-toolchains](https://github.com/maci0/recompile-toolchains) · Docker build recipes for legacy Windows and DOS compilers
- [avr2mos](https://github.com/maci0/avr2mos) · A static translator that turns AVR8 machine code into 6502, 65C02 or 65816 code
- [resembl](https://github.com/maci0/resembl) · Search for similar assembly code
- [recoverage](https://github.com/maci0/recoverage) · A dashboard that tracks how much of a rebuilt binary matches the original

</details>

<details>
<summary>3D printing</summary>

- [phobos](https://github.com/maci0/phobos) · A lightweight Zig implementation of Moonraker, the API server for Klipper
- [reforge](https://github.com/maci0/reforge) · Experimental firmware for the FlashForge Adventurer 5M Pro that pairs upstream Klipper with the stock touchscreen interface
- [ff5adm-fw-archive](https://github.com/maci0/ff5adm-fw-archive) · Stock Adventurer 5M and 5M Pro firmware, checksums and reverse engineering notes

</details>

<details>
<summary>Coding agents and desktop tools</summary>

- [muninn-sidecar](https://github.com/maci0/muninn-sidecar) · Persistent memory for agents in a Go sidecar
- [gauntlet](https://github.com/maci0/gauntlet) · A code review loop that asks coding agents to find and fix issues
- [clanker](https://github.com/maci0/clanker) · A Zig agent harness with sandboxed WebAssembly tools
- [appattic](https://github.com/maci0/appattic) · A disk usage analyzer that finds files left behind by macOS and Linux apps

</details>

<details>
<summary>Because I could</summary>

- [uhc](https://github.com/maci0/uhc) · An 8-bit computer with a Python assembler and a C emulator
- [mario-metrics](https://github.com/maci0/mario-metrics) · A conference demo that sends Super Mario telemetry to New Relic
- [ticker-commentator](https://github.com/maci0/ticker-commentator) · Live stock charts with play-by-play commentary from local language models

</details>

<div align="center">

*Zig for things that must be fast, Python for things that must exist by Friday.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/maci0/maci0/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/maci0/maci0/output/github-snake.svg" alt="A snake winds through my GitHub contributions" />
</picture>

</div>
