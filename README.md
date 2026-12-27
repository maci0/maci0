# I build AI infrastructure, from the cluster to the last&nbsp;byte

I'm a Senior Principal Architect at Red Hat in Singapore, where I design vLLM clusters for banks. I hired teams at IBM and New Relic, led Kubernetes specialists at Google Cloud, and I still build things myself.

**[See it all at maci0.github.io](https://maci0.github.io/)**, or [message me on LinkedIn](https://www.linkedin.com/in/marcel-w-wysocki).

<table>
<tr>
<td width="50%" valign="top">
<a href="https://maci0.github.io/#cluster"><img src="art/cluster.png" width="560" alt="Blue server racks on a steel shelf"></a>
<h3>Cluster</h3>
A 200-gigabit link sat idle because of one outdated library. Replacing it made two DGX Sparks <a href="https://github.com/maci0/vllm-spark-0731/blob/main/docs/knowledge/05-performance.md#2b-nccl-was-running-on-tcp-not-roce--the-200g-fabric-was-idle-fixed-2026-08-28">1.7 times faster</a>. <a href="https://github.com/maci0/beam">beam</a> starts vLLM on several machines without Ray.
</td>
<td width="50%" valign="top">
<a href="https://maci0.github.io/#vm"><img src="art/vm.png" width="560" alt="Orange shipping containers, one of them between two servers"></a>
<h3>Containers and VMs</h3>
<a href="https://github.com/maci0/katamaran">katamaran</a> moves running Kata containers to another server. In a test between two nodes on one computer, the <a href="https://github.com/maci0/katamaran/blob/main/docs/screenshots/06-dashboard-progress-done.png">pause was 24 ms</a>.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://maci0.github.io/#os"><img src="art/os.png" width="560" alt="Two old beige computers, one with a Linux console and one with Minesweeper"></a>
<h3>Operating system</h3>
Two web pages you can open: <a href="https://maci0.github.io/wasmux-demo/">Linux 7.2.1</a> and <a href="https://maci0.github.io/zine/">some Windows 98 programs</a> without Windows.
</td>
<td width="50%" valign="top">
<a href="https://maci0.github.io/#engine"><img src="art/engine.png" width="560" alt="A red six-cylinder engine"></a>
<h3>Inference engine</h3>
vLLM on one DGX Spark, <a href="https://maci0.github.io/memory-bandwidth-wall-slides/">11 times faster</a> with 4-bit weights and draft tokens, for one user. <a href="https://github.com/maci0/agave">agave</a> is my own engine, in Zig.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://maci0.github.io/#gpu"><img src="art/gpu.png" width="560" alt="A green graphics card"></a>
<h3>GPU</h3>
I check my GPU programs against the same program on the processor. <a href="https://github.com/maci0/agave/blob/main/docs/BENCHMARKS.md#gpu-kernel-validation-rx-7900-xtx">88 of 88 agree within 2%</a>, after the first runs found bugs in my own code.
</td>
<td width="50%" valign="top">
<a href="https://maci0.github.io/#byte"><img src="art/byte.png" width="560" alt="A field of yellow blocks with one black block lifted out"></a>
<h3>The last byte</h3>
<a href="https://github.com/maci0/guild-rebrew">guild-rebrew</a> is new source code for an old game server. It compiles to the original file, all 286,720 bytes of it.
</td>
</tr>
</table>

## Career

For 20 years I've put new systems to work at banks, phone companies and airports. Before Red Hat I led the Kubernetes specialists for Asia-Pacific at Google Cloud. At New Relic and IBM I hired the teams, and at IBM I also sold the projects and was responsible for delivering them. [The longer version](https://maci0.github.io/#career)

## Talks and articles

- [The Memory-Bandwidth Wall](https://maci0.github.io/memory-bandwidth-wall-slides/), AI Context, held together with ContainerDays, Singapore, October 2026. There is also a [field guide](https://maci0.github.io/memory-bandwidth-wall-slides/field-guide.pdf) and [an article](https://maci0.wordpress.com/2026/10/29/memory-bandwidth-wall-vllm/).
- [Deploying GenAI models on GKE](https://www.youtube.com/watch?v=XV2sMauQQXA), Google Cloud Technical Series, 2025, video
- [Building an LLM platform on GKE from scratch](https://maci0.wordpress.com/2025/10/27/building-a-production-ready-llm-inferencing-platform-on-gke-from-scratch-part-1-the-foundation/), 2025, article
- [Advanced cost optimisation strategies for containers](https://www.youtube.com/watch?v=lyug-PDlM-A), Google Cloud Technical Series, 2024, video
- [Kubernetes next generation autoscaling](https://www.youtube.com/watch?v=6Auj0PcHcJU), New Relic TechTalk, 2022, video
- [Developer experience = customer experience?](https://www.youtube.com/watch?v=iMTu5qxs4dY), keynote at the Digital Transformation Summit, 2022, video

## Projects

Zig for things that must be fast, Python for things that must exist by Friday.

### Start with these six

- <img src="art/1.svg" width="20" height="20" align="top" alt="Number 1:"> [guild-rebrew](https://github.com/maci0/guild-rebrew): C source for the server of *Europa 1400: The Guild* that compiles to the original file.
- <img src="art/2.svg" width="20" height="20" align="top" alt="Number 2:"> [agave](https://github.com/maci0/agave): A language model engine in Zig without an outside AI library. Still 0.x, and some models give wrong output on some GPUs.
- <img src="art/3.svg" width="20" height="20" align="top" alt="Number 3:"> [ad5m-decomp](https://github.com/maci0/ad5m-decomp): FlashForge Adventurer 5M firmware rebuilt from new source. Five parts match in full and the touchscreen program is at 81%.
- <img src="art/4.svg" width="20" height="20" align="top" alt="Number 4:"> [beam](https://github.com/maci0/beam): Replaces Ray for starting vLLM on several machines, in about 4,400 lines of Python.
- <img src="art/5.svg" width="20" height="20" align="top" alt="Number 5:"> [rebrew](https://github.com/maci0/rebrew): The workbench behind the rebuilds. It compiles your C and shows which bytes still differ.
- <img src="art/6.svg" width="20" height="20" align="top" alt="Number 6:"> [katamaran](https://github.com/maci0/katamaran): Moves running Kata containers to another server.

### AI inference

- [modelfs](https://github.com/maci0/modelfs): One shared /models folder for all GPU machines. Files come from the nearest copy.
- [cwen](https://github.com/maci0/cwen): A 27-billion-parameter model on a desktop processor, about 3 tokens a second, from a single C file.
- [vllm-spark-0731](https://github.com/maci0/vllm-spark-0731): Patches and notes for running DeepSeek-V4-Flash on two DGX Sparks.
- [vllm-webgpu](https://github.com/maci0/vllm-webgpu): A WebGPU backend for vLLM.
- [qwen4-lb2-demo](https://maci0.github.io/qwen4-lb2-demo/): A 35-billion-parameter model with most layers at 1 bit per weight. The page tests the engine on your GPU with a tiny random model.
- [toktop](https://github.com/maci0/toktop): Like htop, for model servers and the coding agents that use them.
- [gpustack-modelsync](https://github.com/maci0/gpustack-modelsync): Tick which model goes on which GPU machine and it copies the files.
- [gb10-thermal-toolkit](https://github.com/maci0/gb10-thermal-toolkit): Keeps a DGX Spark cool under load, starting with which way the fan blows.
- [muninn-sidecar](https://github.com/maci0/muninn-sidecar): Long-term memory for coding agents, in Go.
- [gauntlet](https://github.com/maci0/gauntlet): Runs 74 review prompts in a loop and gives each to a coding agent.
- [clanker](https://github.com/maci0/clanker): An AI agent in Zig that runs its tools as sandboxed WebAssembly.
- [The Memory-Bandwidth Wall](https://github.com/maci0/memory-bandwidth-wall-slides): Slides and field guide for my talk on serving models with vLLM.

### Runtimes and clusters

- [gvisor](https://github.com/maci0/gvisor/tree/macos-integration): An experimental port of Google's container sandbox to Apple silicon.
- [hangar](https://github.com/maci0/hangar): Runs QEMU virtual machines and shows their screens in the browser.
- [vmetal-openshift](https://github.com/maci0/vmetal-openshift): An OpenShift lab on virtual bare metal, on one Linux machine.

### Reverse engineering

- [State machine atlas](https://maci0.github.io/guild-rebrew/): The game logic of *The Guild* as diagrams you can run.
- [holidaydecomp](https://github.com/maci0/holidaydecomp): Pascal source for *Holiday Island* that builds the German and English versions byte for byte.
- [zine](https://github.com/maci0/zine): Runs 32-bit Windows 98 and 2000 programs on Linux, macOS and in the browser. [Try it](https://maci0.github.io/zine/)
- [avr2mos](https://github.com/maci0/avr2mos): Translates programs for the Arduino's chip into programs for the 6502.
- [recompile-toolchains](https://github.com/maci0/recompile-toolchains): Docker recipes for old C compilers and game console toolchains.
- [europa1400-networkfix](https://github.com/maci0/europa1400-networkfix): Fixes multiplayer desyncs in *The Guild* over the internet.
- [openmiles](https://github.com/maci0/openmiles): A replacement mss32.dll for games that use the Miles Sound System. Some functions are still stubs.
- ct-recomp: A byte-for-byte rebuild of *Chrono Trigger* for the SNES. Private.
- [msvc600-lsp](https://github.com/maci0/msvc600-lsp): Checks C and C++ in your editor with Visual C++ 6.0.
- [winedbg-mcp](https://github.com/maci0/winedbg-mcp): Lets a language model drive the Wine debugger.
- [resembl](https://github.com/maci0/resembl): Finds assembly code similar to a snippet you give it.
- [recoverage](https://github.com/maci0/recoverage): Tracks how much of a rebuilt program matches the original.
- [europa1400-lua](https://github.com/maci0/europa1400-lua): A Lua console for *The Guild* while it runs.

### 3D printing

- [ad5m-emulator](https://github.com/maci0/ad5m-emulator): An emulated Adventurer 5M Pro that boots the official firmware and prints. [Try it](https://maci0.github.io/ad5m-emulator/)
- [phobos](https://github.com/maci0/phobos): A small replacement for Moonraker, in Zig.
- [ReForge](https://github.com/maci0/reforge): Experimental firmware that pairs current Klipper with the stock touchscreen.
- [ugit](https://github.com/maci0/ugit): A small Git client in Zig for printers.
- [ff5adm-fw-archive](https://github.com/maci0/ff5adm-fw-archive): Stock Adventurer 5M firmware, checksums and notes.

### Because I could

- [wasmux-demo](https://github.com/maci0/wasmux-demo): Linux 7.2.1 in a browser tab. [Try it](https://maci0.github.io/wasmux-demo/)
- [openlm-twin](https://github.com/maci0/openlm-twin): A simulated linear motor and the machine that winds its coils. [Try it](https://maci0.github.io/openlm-twin/)
- [openopenprinter-twin](https://github.com/maci0/openopenprinter-twin): A simulated inkjet printer that prints your pictures. [Try it](https://maci0.github.io/openopenprinter-twin/)
- [ticker-commentator](https://github.com/maci0/ticker-commentator): Stock charts with live sports commentary from local models.
- [mario-metrics](https://github.com/maci0/mario-metrics): Sends Super Mario telemetry to New Relic. A conference demo.
- [uhc](https://github.com/maci0/uhc): An 8-bit computer with its own assembler and emulator.

### Desktop tools

- [AppAttic](https://github.com/maci0/appattic): Finds what uninstalled apps leave behind on macOS and Linux.

## Merged into other projects

- Linux: Two build fixes for User-Mode Linux with musl: [sigcontext](https://git.kernel.org/torvalds/c/d46dfb369a46) and [CMSG_DATA](https://git.kernel.org/torvalds/c/4076f7329832)
- llm-d: [Support for Google Kubernetes Engine gateways](https://github.com/llm-d/llm-d-deployer/pull/359) in its installer
- vllm-vulkan: Five changes. One [fixed wrong output](https://github.com/ericcurtin/vllm-vulkan/pull/19) when a model is split across GPUs, and a small one [lets it use Ray](https://github.com/ericcurtin/vllm-vulkan/pull/21)
- semcode: [Zig support](https://github.com/facebookexperimental/semcode/pull/76) in Meta's code search
- ast-grep: [Zig support](https://github.com/ast-grep/ast-grep/pull/2942)
- Paseo: [Speed and bug fixes](https://github.com/getpaseo/paseo/pulls?q=is%3Apr+is%3Amerged+author%3Amaci0) for an app that runs several coding agents
- Forge-X: Seven fixes for the printer firmware, among them [a deadlock during calibration](https://github.com/DrA1ex/ff5m/pull/70)
- binsync: [Comment sync and automatic push](https://github.com/binsync/binsync/pull/533) for Ghidra
- wibo: [SetHandleCount](https://github.com/decompals/wibo/pull/172) and [SOURCE_DATE_EPOCH](https://github.com/decompals/wibo/pull/171)
- ws: [Missing parameter names](https://github.com/websockets/ws/pull/2356) in the docs
- VMware vhpc-toolkit: [Distributed switches](https://github.com/vmware-archive/vhpc-toolkit/pull/5) for shared network cards, 2021
- OpenShift: Two installer fixes, [#1888](https://github.com/openshift/openshift-ansible/pull/1888) and [#1913](https://github.com/openshift/openshift-ansible/pull/1913), 2016

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/maci0/maci0/output/github-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/maci0/maci0/output/github-snake.svg" alt="A snake that eats the squares of my GitHub contribution calendar">
</picture>
</p>
