<div align="center">

<img src="./assets/hero.svg" width="100%" alt="Abhigyan Kumar Singh — AI / ML Systems, Cloud TPU Kernels, Rust & Security Engineer"/>

<br/>

<p>
  <a href="https://mrabhigyan.github.io"><img src="https://img.shields.io/badge/Portfolio-mrabhigyan.github.io-0284c7?style=flat-square&logo=safari&logoColor=white" height="26" alt="Interactive Portfolio"/></a>&nbsp;
  <a href="https://indratos.com"><img src="https://img.shields.io/badge/Company-indratos.com-6366f1?style=flat-square&logo=cloudflare&logoColor=white" height="26" alt="Indratos"/></a>&nbsp;
  <a href="https://velmask.com/tools/"><img src="https://img.shields.io/badge/Privacy_Suite-velmask.com%2Ftools-0d9488?style=flat-square&logo=googlechrome&logoColor=white" height="26" alt="Velmask Privacy Tools"/></a>&nbsp;
  <a href="https://linkedin.com/in/abhigyan-kumar-singh-102455214"><img src="https://img.shields.io/badge/LinkedIn-Abhigyan_Kumar_Singh-0a66c2?style=flat-square&logo=linkedin&logoColor=white" height="26" alt="LinkedIn"/></a>&nbsp;
  <a href="mailto:singhabhigyankumar@gmail.com"><img src="https://img.shields.io/badge/Email-singhabhigyankumar%40gmail.com-4f46e5?style=flat-square&logo=gmail&logoColor=white" height="26" alt="Email"/></a>
</p>

<sub><b>Founder @ <a href="https://indratos.com">Indratos</a></b> · <b>ISI Kolkata TIH Research (Performance Grade: Excellent)</b> · <b>IIT Indore CSE Security Research</b> · <b>BIT Mesra (B.Tech IT, 7.98 CGPA)</b></sub>

</div>

---

### ⚡ Flagship Systems, Kernels & Research

#### 🔥 Latest Production ML, GPU, Statistical & GitHub Marketplace Releases

| System & Live Repo | Architecture & Domain | Verified Benchmarks & Production Proof |
| :--- | :--- | :--- |
| **[`TorchDoctor-AIConnect`](https://github.com/mrabhigyan/torchdoctor-aiconnect)** · **[Live Studio](https://mrabhigyan.github.io/torchdoctor-aiconnect/)**<br/><sub>Zero-Key BYOK AI Studio on TensorPass</sub> | **`@tensorpass/aiconnect` · `Streamable HTTP MCP` · `SEP-2127` · `Next.js 16`** | **Zero-key PyTorch, FP16/BF16, leakage, Pickle-RCE & MLA VRAM workbench**: `<AiSearch>` + `<AiChatPanel>` (ask-mode approval, `IDEMPOTENCY_KEY_META`, `checkToolResult()`, 5-locale RTL), in-browser `new OpenAI(client.sdkOptions)` auto-patcher, **`7/7` `mcp-check` (`0` findings)**, **`104/104` unit & `76/76` live HTTP pen-tests**. |
| **[`TorchDoctor`](https://github.com/mrabhigyan/torchdoctor)** · **[Marketplace](https://github.com/marketplace/actions/torchdoctor-pytorch-llm-bug-pickle-rce-scanner)**<br/><sub>Published on GitHub Marketplace (`v0.3.0`)</sub> | **`Python AST` · `Pickle VM` · `GitHub Marketplace` · `SARIF 2.1.0` · `MCP`** | **Official GitHub Marketplace Action (`v0.3.0`)**: **26/26 silent ML, data-leakage, FP16-overflow & autograd VRAM-leak detectors** across `.py` & `.ipynb` + **zero-execution `.pt`/`.pkl` Pickle VM RCE disassembler**, `--fix-diff` surgical auto-patcher & HMAC compliance attestations. |
| **[`AegisML-Ops`](https://github.com/mrabhigyan/aegisml-serving-mlops)**<br/><sub>Feature Store, GBDT & LLM Serving</sub> | **`Feature Store` · `Newton GBDT` · `PagedAttention` · `K8s` · `SOC 2`** | **`100.0%` AS-OF online/offline feature parity** (`300` future-leakage rows blocked), **2-stage GBDT reranker (`ROC-AUC 0.9573`, `NDCG@10 0.9553`)**, **CoW Paged KV-Cache (`5.73×` batch capacity)**, **lossless speculative decode (`3.76×` speedup)**, **`AWQ-INT4` (`3.56×`)** & Zero-Trust K8s OIDC Gateway. |
| **[`FlashGPU-CUDA-WebGPU`](https://github.com/mrabhigyan/flashgpu-cuda-webgpu)**<br/><sub>CUDA Tensor Cores, C++17 & WebGPU</sub> | **`CUDA (WMMA)` · `C++17` · `WebGPU (WGSL)` · `WebGL2 (GLSL 300 es)`** | **`32 → 1` wavefront tx (`32.0×` XOR shared-memory bank speedup)**, **`33.0×` FlashAttention-2 HBM byte cut**, **`84.6%` NVIDIA A100 Tensor-Core roofline throughput (`11.59×` speedup)**, live WebGPU/WebGL2 shader studio & `6/6` barrier-deadlock/cheat verifier. |
| **[`CausalPulse (+ ClinCode)`](https://github.com/mrabhigyan/causalpulse-analytics)**<br/><sub>CUPED A/B, Conformal & EMR Audit</sub> | **`CUPED / mSPRT` · `Conformal Forecast` · `ICD-10-CM / DRG` · `OpenXML`** | **`55.8%` CUPED variance cut (`2.26×` sample speedup)**, **`-40.9%` RMSE / `-45.1%` MAPE** split-conformal forecasting (`81.4%` coverage), **16-case EMR `ICD-10-CM`/`MS-DRG` auditor (`κ = 0.64`)**, and **18-formula `.xlsx` + 4-slide Action-Title `.pptx`** engine. |
| **[`ArchSpec-AI`](https://github.com/mrabhigyan/archspec-ai-evaluator)**<br/><sub>Zero-Downtime Migration & OpenXML</sub> | **`Strangler-Fig` · `SQLite WAL` · `ECMA-376 (.docx/.xlsx/.pptx)` · `MCP`** | **5-phase dual-write migration simulator (`100.0%` SHA-256 parity across `2,449` events, `0 ms` downtime, `12.11 ms` cutover `p99`)** + automated Word/Excel/PowerPoint executive deliverable auditor & reconstructor (`22.1 → 100.0/100`). |

<table>
<tr>
<td width="50%" valign="top">

#### 🚀 [XLA-Pallas-Perf-Bench — Cloud TPU Kernels & StableHLO Roofline](https://github.com/mrabhigyan/xla-pallas-perf-bench)
<a href="https://github.com/mrabhigyan/xla-pallas-perf-bench"><img src="./assets/card_xla_pallas.svg" width="100%" alt="XLA Pallas TPU Kernel & StableHLO Roofline Benchmark"/></a>

- **Cloud TPU Mosaic `(8, 128)`-aligned `Pallas` `BlockSpec` kernels**: custom `pallas_fused_rmsnorm` (`FP32` VMEM variance accumulation; `0.00e+00` BF16 error) and 2D VREG-accumulated `pallas_block_causal_attention` (`O(1)` VMEM online-softmax without `O(S²)` HBM score materialization; `5.96e-07` error), portable across CPU CI (`interpret=True`) and **Cloud TPU `v5e-1`** (`interpret=False`).
- **DeepSeek-V2 MLA `W^UK` / `W^UV` matrix-absorbed `jax.jit` decode** (`6.4×` KV cache compression): cuts compiled **XLA HLO FLOPs by `53.4×` (`4.34 -> 0.081 GFLOPs`)**, HBM bytes by **`7.8×`**, and synchronized latency by **`10.8×–29.2×`** ([Live Colab TPU Notebook](https://colab.research.google.com/github/mrabhigyan/xla-pallas-perf-bench/blob/main/notebooks/Colab_TPU_v5e_Benchmark.ipynb)).
- **6 Adversarial JAX/XLA/Pallas Kernel Verifiers (18 runs)** catching missing `block_until_ready()`, dynamic KV-slice re-JIT thrashing, causal `NaN`s, and redundant SPMD `all_gather` (`2.49×` FLOP blowup) while blocking **`6/6` AST cheats**.

<sub><code>JAX / XLA</code> · <code>Pallas (BlockSpec / VMEM)</code> · <code>StableHLO Roofline</code> · <code>Cloud TPU v5e / v6e</code> · <code>MLA Absorption</code></sub>

</td>
<td width="50%" valign="top">

#### ⚡ [TorchDoctor AI Studio — Zero-Key BYOK AI & Stateless MCP Workbench](https://github.com/mrabhigyan/torchdoctor-aiconnect)
<a href="https://mrabhigyan.github.io/torchdoctor-aiconnect/"><img src="./assets/card_torchdoctor_aiconnect.svg" width="100%" alt="TorchDoctor AI Studio TensorPass AI Connect & Hardening Audit"/></a>

- **Full-Stack `@tensorpass/aiconnect` (`v0.1.30`) Workbench** ([Live Browser Studio](https://mrabhigyan.github.io/torchdoctor-aiconnect/) + [Live Portfolio `<aiconnect-chat>`](https://mrabhigyan.github.io)): runs 12 PyTorch/FP16/leakage/Pickle-RCE detectors & DeepSeek-MLA VRAM roofline tools on each visitor's own AI Wallet, TensorPass, or OpenRouter account with zero server API keys.
- **Stateless Streamable HTTP MCP (`/api/mcp`) + SEP-2127 Discovery**: `/mcp/server-card` (`application/mcp-server-card+json`) & `/.well-known/ai-catalog.json`, ask-mode tool approval + `IDEMPOTENCY_KEY_META` deduplication, `checkToolResult()` guard enforcement, IPv6 `/64` rate limiting, and `new OpenAI(client.sdkOptions)` over `aiconnect.fetch`.
- **Verified Clean Under TensorPass Hardening**: **`7/7` live tool calls (`0` findings)** in `mcp-check.mjs`, **`104/104`** in `pentest.mjs --unit`, and **`76/76`** in live HTTP `pentest.mjs --mcp`.

<sub><code>@tensorpass/aiconnect</code> · <code>Streamable HTTP MCP</code> · <code>SEP-2127</code> · <code>Next.js 16 / React 19</code> · <code>aiconnect.fetch</code></sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🧬 [MedSLM — 47M Biomedical LM From Scratch](https://github.com/mrabhigyan/Medical_SLM)
<a href="https://github.com/mrabhigyan/Medical_SLM"><img src="./assets/card_medslm.svg" width="100%" alt="MedSLM Architecture Ablation"/></a>

- Pre-trained from random initialization across **`903.7M` cleaned PubMed & PMC tokens** (`1.04M` abstracts + `89.6K` papers) on an 8 GB GPU with a custom `16,384`-vocab biomedical BPE tokenizer (`4.69` chars/tok vs. GPT-2 `4.58`).
- Controlled `250M`-token ablation comparing **GPT-2**, **LLaMA** (RMSNorm/RoPE/SwiGLU — wins **`96.1%`** of `29,976` unseen test windows, PPL **`16.17`** at `903.7M`), and **DeepSeek-V2 MLA** (**`6.4×` smaller real KV cache**).
- Fine-tuned on **PubMedQA (`66.8%` vs. `55.2%` baseline)** backed by a 13-gram pre-training decontamination audit (`66.9%` clean holdout).

<sub><code>PyTorch</code> · <code>CUDA / BF16</code> · <code>Custom 16k BPE</code> · <code>RoPE / SwiGLU</code> · <code>DeepSeek MLA</code> · <code>KV Cache</code></sub>

</td>
<td width="50%" valign="top">

#### 🦀 [QuasarVault — Post-Quantum Rust/WASM Smart Treasury](https://github.com/mrabhigyan/quasar-vault)
<a href="https://github.com/mrabhigyan/quasar-vault"><img src="./assets/card_quasar.svg" width="100%" alt="QuasarVault Post-Quantum Rust Soroban Treasury"/></a>

- Built and deployed **`no_std` Rust Soroban WebAssembly** smart contracts (`40.7 KB` optimized WASM; **9 verified Stellar Protocol 30 Testnet TXs**) with a TypeScript SDK & [Live Interactive Dashboard](https://mrabhigyan.github.io/quasar-vault/).
- **CAP-0087 Post-Quantum Auth (`NIST FIPS 204 ML-DSA-65`)**: enforces hybrid `Ed25519` / WebAuthn Passkey (`secp256r1`) + **3,309-byte `ML-DSA-65`** lattice dual signatures in `__check_auth` with quantum-only emergency key recovery.
- **CAP-0084 `2^64` Muxed Sub-Accounts & AI-Agent Guard**: routes `W...` virtual sub-accounts in a single contract and caps autonomous AI-agent session keys via a **2-of-3 Multi-Oracle Median & 300 bps Spread Circuit Breaker**.

<sub><code>Rust (no_std / WASM)</code> · <code>TypeScript</code> · <code>FIPS 204 ML-DSA-65</code> · <code>WebAuthn secp256r1</code> · <code>Stellar Protocol 30</code></sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🛡️ [EvalForge-MCP — Sandboxed Agent Benchmark & Verifier](https://github.com/mrabhigyan/evalforge-mcp)
<a href="https://github.com/mrabhigyan/evalforge-mcp"><img src="./assets/card_evalforge.svg" width="100%" alt="EvalForge-MCP Anti-Reward-Hacking Benchmark"/></a>

- **Model Context Protocol (`MCP` JSON-RPC 2.0 / `FastMCP`)** server exposing **6 typed coding-agent tools** with holdout-isolated source reads, AST symbol indexing, and atomic unified-diff rollback.
- Executes untrusted patches inside hardened **Docker** containers (`--network=none`, `--read-only` rootfs, `256MB` RAM / `64-PID` cgroup caps; `~28ms` latency) with multi-turn **Gemini / Claude / OpenAI** SFT & GRPO **JSONL RL rollout logging**.
- **3-stage anti-reward-hacking gate** (SHA-256 test locks, **17 Python `ast` rules** catching `__eq__ -> True` & `sys._getframe` stack snooping, hidden holdouts) blocking **`100% (20/20)`** of cheating patches across **60 runs**.

<sub><code>MCP (JSON-RPC 2.0)</code> · <code>Docker Sandbox</code> · <code>Python AST</code> · <code>Asyncio</code> · <code>RL Rollouts</code></sub>

</td>
<td width="50%" valign="top">

#### 🔷 [ClawLattice-VL — Multimodal Lattice Policy Compiler](https://github.com/mrabhigyan/clawlattice-vl)
<a href="https://github.com/mrabhigyan/clawlattice-vl"><img src="./assets/card_clawlattice.svg" width="100%" alt="ClawLattice-VL Knaster-Tarski Capability Lattice Verifier"/></a>

- Zero-dependency multimodal zero-trust policy compiler pairing **`NVIDIA Nemotron-3.5-Super-VL` (`120B` MoE)** on Nebius Token Factory with a formal **4D Bounded Product Capability Lattice** ([Live Control Plane](https://mrabhigyan.github.io/clawlattice-vl/)).
- Projects multi-agent hierarchies to their **Knaster–Tarski Greatest Fixed Point (`gfp`)**, proving **6 security invariants (`INV-01..06`)** and solving absorbing Markov chains (`P_absorb = 0.0000` multi-hop secret exfiltration).
- Emits production **NVIDIA OpenShell** (Landlock/`seccomp`/OCSF) & **NemoClaw** configs, **SARIF 2.1.0**, and WebCrypto-verifiable **6-leaf SHA-256 Merkle proofs**.

<sub><code>Python (Zero-Dep)</code> · <code>Nemotron-3.5-Super-VL</code> · <code>Formal Lattice Math</code> · <code>NVIDIA OpenShell</code> · <code>Merkle Proofs</code></sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🩺 [Prescription OCR & Clinical RL (GRPO)](https://github.com/mrabhigyan/prescription-ocr-rl)
<a href="https://github.com/mrabhigyan/prescription-ocr-rl"><img src="./assets/card_rx.svg" width="100%" alt="Prescription OCR & GRPO Safety Benchmark"/></a>

- Handwritten medicine recognition engineered around **asymmetric clinical risk**: non-word misspellings get flagged by pharmacists, whereas confident wrong-drug substitutions silently harm patients.
- Benchmarked `EasyOCR`, `Qwen2.5-VL-3B` (exposing VLM priors fabricating dosages), `TrOCR-base`, and `TrOCR-large` across in-domain and **zero-shot OOV** medicines.
- Combined **LoRA SFT**, **7-attack RL reward red-teaming** (closing a *1-char typo boundary-evasion* exploit), and **dual-adapter GRPO** (`< 3 GB` VRAM) for **`83.1%` accuracy & `3.5×` fewer silent errors**.

<sub><code>TrOCR-Large</code> · <code>LoRA / PEFT</code> · <code>GRPO RL</code> · <code>Reward Red-Teaming</code> · <code>Qwen2.5-VL</code></sub>

</td>
<td width="50%" valign="top">

#### 🔒 [Indratos & Velmask — Sovereign Security & Zero-Trust Suite](https://github.com/mrabhigyan/velmask-privacy-tools)
<a href="https://velmask.com/tools/"><img src="./assets/card_velmask.svg" width="100%" alt="Indratos & Velmask Zero-Exfiltration Security Stack"/></a>

- Founded **[Indratos](https://indratos.com)** (**IndraShield** agentless attack-surface diagnostics, DNS/TLS/CSP posture auditing & `Ed25519` signed compliance snapshots) and launched **[velmask.com/tools](https://velmask.com/tools/)** (**10+ offline client-side AI PII-Redaction & binary metadata-scrubbing tools**).
- Runs 100% client-side in browser RAM — architecturally incapable of exfiltrating user payloads (`CSP: Trusted Types; connect-src 'none'`), backed by **Playwright** zero-network E2E assertions.
- Paired with an **Android Hardware Keystore** & **TURN-relayed WebRTC** voice stack preventing peer-to-peer STUN IP leaks.

<sub><code>TypeScript / JS</code> · <code>Ed25519</code> · <code>Android Keystore</code> · <code>WebRTC TURN</code> · <code>CSP Trusted Types</code> · <code>Playwright</code></sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🧠 [MediAgent — Stateful Multimodal Agentic RAG](https://github.com/mrabhigyan/Medical-Agentic-Bot)
<a href="https://github.com/mrabhigyan/Medical-Agentic-Bot"><img src="./assets/card_mediagent.svg" width="100%" alt="MediAgent Multimodal LangGraph RAG"/></a>

- Stateful **LangGraph** (`StateGraph` + `SqliteSaver`) workflow orchestrating SHA-256 deduplicated **PyMuPDF** ingestion, `768`-dim **Pinecone Serverless** retrieval, and confidence-gated routing (`score < 0.62` triggering **Tavily** live web fallback).
- Multimodal **Gemini Vision** image analysis and **Audio** transcription served via **FastAPI + Pydantic** REST APIs (`/api/chat`, `/api/transcribe`, `/api/health`).
- Hardened with timing-safe `hmac.compare_digest` Bearer auth and clinical/prompt-injection guardrails.

<sub><code>LangGraph</code> · <code>FastAPI</code> · <code>Pinecone</code> · <code>Gemini Vision/Audio</code> · <code>Tavily</code> · <code>Pydantic</code></sub>

</td>
<td width="50%" valign="top">

#### 🛸 [Alien First Contact — Emergent Multi-Agent Grammar](https://github.com/mrabhigyan/alien-first-contact)
<a href="https://github.com/mrabhigyan/alien-first-contact"><img src="./assets/card_alien.svg" width="100%" alt="Alien First Contact Emergent Communication"/></a>

- Multi-agent referential signaling environment where two isolated agents invent a shared lexicon and compositional syntax from scratch with zero pre-agreed symbols.
- Evaluates zero-shot compositional generalization on held-out attribute combinations and cross-dialect intelligibility across independently evolved agent populations.
- Benchmarks LLM protocol emergence (**`~20` games**) head-to-head against from-scratch PyTorch neural signaling networks (**`~15,000` games**).

<sub><code>Multi-Agent Systems</code> · <code>Emergent Communication</code> · <code>PyTorch</code> · <code>Streamlit</code> · <code>SQLite</code></sub>

</td>
</tr>
</table>

---

### 🌐 Upstream Open-Source Contributions & Technical Competitions

| Upstream / Ecosystem | Contribution & Live Proof | Stack & Verified Impact |
| :--- | :--- | :--- |
| **[`tensorpass/aiconnect`](https://github.com/tensorpass/aiconnect)**<br/><sub>(`TensorPass` BYOK AI SDK & MCP)</sub> | **[PR #2167](https://github.com/tensorpass/aiconnect/pull/2167)** (`#2163`) · **[PR #2173](https://github.com/tensorpass/aiconnect/pull/2173)** (`#2041`, `#1470`, `#1476`) · **[PR #2053](https://github.com/tensorpass/aiconnect/pull/2053)** · **Reviews ([#2026](https://github.com/tensorpass/aiconnect/pull/2026), [#2035](https://github.com/tensorpass/aiconnect/pull/2035), [#1848](https://github.com/tensorpass/aiconnect/pull/1848))** | **`TypeScript (Node 26)` · `React 19` · `OpenAI Responses Wire` · `CommonMark §6.2`**<br/>Retained answered `ToolCall` items under answer-scoped `fc_${context.id}_${index}` IDs for `item_reference` in `openAiResponses.ts` (`#2167`), implemented a linear-time $O(n)$ CommonMark 0.31.2 §6.2 `*` delimiter-run stack in `answerAsterisks.ts` & `answerInline.ts` (`#2173`, `2,728/2,728` tests), and reviewed 4 contributor PRs to `peer-approved`. |
| **[`commaai/opendbc`](https://github.com/commaai/opendbc/pull/4247)**<br/><sub>(`openpilot` Automotive Safety)</sub> | **[PR #4247](https://github.com/commaai/opendbc/pull/4247)** — *Fuzz outgoing `CarController` TX messages against `panda` safety* | **`C (MISRA C:2012)` · `Python` · `CAN Bus`**<br/>Built 100 Hz CAN TX fuzzer (`test_panda_safety_tx_fuzzy`) across **192 vehicle platforms** (`305` route tests, `100%` safety branch coverage); uncovered & patched **Ford Maverick/Mach-E (`ford.h`)** curvature speed-lag and **Volkswagen MEB** ISO lateral-jerk wind-down bugs. |
| **[`cognizant-ai-labs/agentic-web`](https://github.com/cognizant-ai-labs/agentic-web/pull/372)**<br/><sub>(Open Agentic Web / Neuro SAN)</sub> | **[PR #372](https://github.com/cognizant-ai-labs/agentic-web/pull/372)** · **[VerdictSLA Live](https://mrabhigyan.github.io/verdict-sla/)** · **[Source](https://github.com/mrabhigyan/verdict-sla)** | **`JavaScript` · `Multi-Agent Neuro SAN` · `SHA-256`**<br/>Deterministic sweep-line outage SLA credit auditor across 8 Cloud/AI contracts + browser multi-agent network passing **`100%` (`0 FAIL, 0 WARN`)** of Open Agentic Web MVP 0.3 conformance checks. |
| **[`Bodhan-AI/Bodhan-AI-Cookbook`](https://github.com/Bodhan-AI/Bodhan-AI-Cookbook/pull/42)**<br/><sub>(Multimodal Indic AI)</sub> | **[PR #42](https://github.com/Bodhan-AI/Bodhan-AI-Cookbook/pull/42)** & **[Issue #34](https://github.com/Bodhan-AI/Bodhan-AI-Cookbook/issues/34)** — *Exam Paper Reader & Voice Digital Scribe* | **`Python` · `OCR / TTS / STT` · `Streamlit`**<br/>End-to-end multimodal accessibility pipeline (`indic-ocr` → `indic-translate` → `indic-speak` / `indic-transcribe`) + breaking `/v1/chat/completions` API migration diagnosis across 4 official notebooks. |
| **Global Hackathons**<br/><sub>Stellar · NVIDIA/Nebius · C9×JetBrains</sub> | **[DoraHacks BUIDL #56169](https://dorahacks.io/build/56169)** (`QuasarVault`) · **[ClawLattice-VL](https://mrabhigyan.github.io/clawlattice-vl/)** · **[SkyPulse C9](https://mrabhigyan.github.io/skypulse-c9/)** | **`Rust/WASM` · `Python` · `TypeScript` · `Qodana CI`**<br/>Shipped 4 live competition deployments spanning post-quantum Stellar Protocol 30 smart accounts, formal OpenShell lattice compilers, agentic FinOps, and 60-FPS `BroadcastChannel` telemetry apps. |

---

### 🛠️ Technical Stack

**LLM Pre-Training, Cloud TPU Kernels, RL Post-Training & Formal Verifiers**

<p>
  <img src="https://img.shields.io/badge/PyTorch_(CUDA_%2F_BF16)-0b1120?style=flat-square&logo=pytorch&logoColor=ee4c2c" height="26" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/JAX_·_XLA_HLO_·_Pallas_(TPU)-0b1120?style=flat-square&logo=googlecloud&logoColor=38bdf8" height="26" alt="JAX XLA Pallas"/>
  <img src="https://img.shields.io/badge/Rust_no__std_·_WASM_·_FIPS_204_PQ-0b1120?style=flat-square&logo=rust&logoColor=f97316" height="26" alt="Rust WASM Post-Quantum"/>
  <img src="https://img.shields.io/badge/RoPE_·_SwiGLU_·_DeepSeek_MLA-0b1120?style=flat-square" height="26" alt="Transformer Internals"/>
  <img src="https://img.shields.io/badge/LoRA_%2F_PEFT_·_GRPO_RL-0b1120?style=flat-square" height="26" alt="GRPO RL"/>
  <img src="https://img.shields.io/badge/Model_Context_Protocol_(MCP)-0b1120?style=flat-square" height="26" alt="MCP"/>
  <img src="https://img.shields.io/badge/AST_%26_Knaster--Tarski_Verifiers-0b1120?style=flat-square" height="26" alt="Verifiers"/>
  <img src="https://img.shields.io/badge/LangGraph_·_Agentic_RAG-0b1120?style=flat-square" height="26" alt="LangGraph"/>
</p>

**Systems Languages, Backend, Sandboxing & Zero-Trust Security**

<p>
  <img src="https://skillicons.dev/icons?i=py,rust,cpp,c,ts,js,fastapi,nextjs,react,tailwind,postgres,sqlite,docker,linux,git&perline=15" alt="Languages and Systems"/>
</p>

---

### 💼 Enterprise B2B Sprints & Senior AI / ML Systems Contracting (via [Indratos](https://indratos.com))

- **Senior Remote Engineering Roles & Fractional AI/ML Architecture:** Available for high-impact global remote ML Engineer, LLM Inference/Post-Training, GPU/Compiler, Data Science, and Principal Full-Stack/Security roles.
- **Fixed-Price B2B Engineering Sprints under [Indratos](https://indratos.com):** Custom **Docker-Sandboxed RLVR & MCP Agent Evaluation Harnesses** (`EvalForge-MCP`), **PyTorch/LLM Data-Leakage, Supply-Chain & GPU Roofline Audits** (`TorchDoctor` + `FlashGPU`), and **Zero-Trust SOC 2 / Ed25519 Security Architecture**.
- **Direct Contact:** **[`singhabhigyankumar@gmail.com`](mailto:singhabhigyankumar@gmail.com)** · **[indratos.com](https://indratos.com)** · **[velmask.com](https://velmask.com)** · **[LinkedIn](https://linkedin.com/in/abhigyan-kumar-singh-102455214)**

<img src="./assets/footer.svg" width="100%" alt="Footer"/>
