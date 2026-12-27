**C/C++ · Audio/Video pipeline · Embedded · Local LLM inference**
Shenzhen, China · 23 years in A/V since 2003

---

#### What I do

- **Audio/Video** — codec, streaming, player, RTC. From feature-phone TV in 2005 to 4K live streaming today.
- **Embedded / Automotive** — CarPlay, Android Auto, HiCar screen projection; Bluetooth audio; military-grade video conferencing terminals.
- **Local LLM inference** — running large models on an AMD Ryzen AI Max+ 395 (128 GB unified memory): 7 mutually-exclusive systemd targets sharing one memory pool, switched by full reboot.

#### Currently working on

- Regulatory video compliance integration: on-prem camera → government platform handshake → dashboard / app / backend.
- [AI-MAX-395](https://github.com/zhuxiangwei/AI-MAX-395) — current deployment notes, benchmarks and thermal data.
  - Per-model deployments: [Qwen4-35B-A3B](https://github.com/zhuxiangwei/AI-MAX-395-Qwen4-35B-A3B) · [Mistral 5 Nano](https://github.com/zhuxiangwei/AI-MAX-395-Mistral-5-Nano) · [Inkling 2 Mini](https://github.com/zhuxiangwei/AI-MAX-395-Inkling2mini) · [Muse-Glimmer 1.5 30B](https://github.com/zhuxiangwei/AI-MAX-395-Muse-Glimmer-1.5-30B) · [Hy4.1-Flash](https://github.com/zhuxiangwei/AI-MAX-395-Hy4.1-flash) · [Qwen3.8-27B](https://github.com/zhuxiangwei/AI-MAX-395-Qwen3.8) · [MiniMax H3 video](https://github.com/zhuxiangwei/AI-MAX-395-MiniMax-H3)

#### Some concrete things

- **Seven targets, one memory pool**: Strata (Qwen4 Q8 @1M, Mistral 5 Nano Ultra @1M, Inkling 2 Mini @512K, Muse-Glimmer 1.5 30B @512K, Hy4.1-Flash @512K), llama.cpp (Qwen4 BF16 @320K, Qwen3.8-27B @256K) and ComfyUI video. One runs at a time; switching costs a full reboot because on unified memory this is a bandwidth problem, not a scheduling problem.
- **Same Qwen4 Q8 weights, two engines**: moving from llama.cpp to Strata gave prefill 987→274 t/s (llama.cpp) vs 1403→1128 t/s (Strata) from 4K to 448K context; decode with MTP 40.6→14.2 vs 59.1→49.3 t/s.
- **Benchmarks lied**: a draft-decoding scheme gave **+47 % on a single-point bench** and reversed in production A/B. Only one option stayed non-negative across every context band.
- **Video VRAM is flat**: 52.2–53.3 GiB peak across a 2.25× pixel-area range for MiniMax H3 — the constraint is wall time, not memory.
- **Thermals**: 25 days continuous, 14,104 full-load samples, **zero hard-throttle events**. Edge peak 94 °C at the 160 W tier, 88 °C at 120 W; capping power only shortens the tail, sealing the exhaust plenum fixes the real problem.
