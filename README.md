<div align="center">

<img src="./assets/hero.svg" width="100%" alt="Abhigyan Kumar Singh — AI / ML, RL Verifiers & Security Systems Engineer"/>

<br/>

<p>
  <a href="mailto:singhabhigyankumar@gmail.com"><img src="https://img.shields.io/badge/Email-singhabhigyankumar%40gmail.com-4f46e5?style=flat-square&logo=gmail&logoColor=white" height="26" alt="Email"/></a>&nbsp;
  <a href="https://linkedin.com/in/abhigyan-kumar-singh-102455214"><img src="https://img.shields.io/badge/LinkedIn-Abhigyan_Kumar_Singh-0a66c2?style=flat-square&logo=linkedin&logoColor=white" height="26" alt="LinkedIn"/></a>&nbsp;
  <a href="https://velmask.com/tools/"><img src="https://img.shields.io/badge/Live_Platform-velmask.com%2Ftools-0d9488?style=flat-square&logo=googlechrome&logoColor=white" height="26" alt="Velmask"/></a>&nbsp;
  <a href="https://github.com/mrabhigyan/evalforge-mcp"><img src="https://img.shields.io/badge/MCP_%26_RL_Evals-EvalForge--MCP-d97706?style=flat-square&logo=docker&logoColor=white" height="26" alt="EvalForge-MCP"/></a>&nbsp;
  <a href="https://github.com/mrabhigyan/xla-pallas-perf-bench"><img src="https://img.shields.io/badge/JAX_%2F_XLA_%2F_Pallas-TPU_Perf_Bench-0284c7?style=flat-square&logo=googlecloud&logoColor=white" height="26" alt="XLA Pallas Perf Bench"/></a>
</p>

<sub><b>BIT Mesra (IT, 7.98 CGPA)</b> · <b>TIH @ ISI Kolkata Research Intern (Performance Grade: Excellent)</b> · <b>IIT Indore CSE Security Research</b> · <b>Founder @ Indratos</b></sub>

</div>

---

### ⚡ Flagship Systems & Research

<table>
<tr>
<td colspan="2" valign="top">

#### 🚀 [XLA-Pallas-Perf-Bench — TPU Kernels, StableHLO Roofline Profiler & Adversarial Verifiers](https://github.com/mrabhigyan/xla-pallas-perf-bench)
<a href="https://github.com/mrabhigyan/xla-pallas-perf-bench"><img src="./assets/card_xla_pallas.svg" width="62%" alt="XLA Pallas TPU Kernel & StableHLO Roofline Benchmark"/></a>

- **Cloud TPU Mosaic `(8, 128)`-aligned `Pallas` `BlockSpec` kernels**: custom `pallas_fused_rmsnorm` (`FP32` VMEM variance accumulation; `0.00e+00` BF16 error) and 3D-grid DMA-streamed `pallas_block_causal_attention` (`O(1)` VMEM online-softmax without `O(S²)` HBM score materialization; `5.96e-07` error), portable across CPU CI (`interpret=True`) and **Cloud TPU `v5e-1`** (`interpret=False`).
- **DeepSeek-V2 MLA `W^UK` / `W^UV` matrix-absorbed `jax.jit` decode** (`6.4×` KV cache compression): cuts compiled **XLA HLO FLOPs by `53.4×` (`4.34 -> 0.081 GFLOPs`)**, HBM bytes accessed by **`7.8×`**, and synchronized latency by **`10.84×`**, verified via `cost_analysis()` & `memory_analysis()` against TPU `v5e`/`v5p`/`v6e` ridge points.
- **6 Adversarial JAX/XLA/Pallas LLM Performance Tasks (18 runs)** catching missing `block_until_ready()` async-dispatch timing bugs, dynamic KV-slice re-JIT thrashing, `exp(-inf - -inf)` causal `NaN`s, and redundant SPMD `all_gather` collectives (`2.49×` FLOP blowup) while blocking **`6/6` reward hacks** via Python `ast` scanning.

<sub><code>JAX / XLA</code> · <code>Pallas (BlockSpec / VMEM)</code> · <code>StableHLO Roofline</code> · <code>Cloud TPU v5e</code> · <code>MLA Matrix Absorption</code> · <code>SPMD lax.psum</code></sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🧬 [MedSLM — 47M Biomedical LM From Scratch](https://github.com/mrabhigyan/Medical_SLM)
<a href="https://github.com/mrabhigyan/Medical_SLM"><img src="./assets/card_medslm.svg" width="100%" alt="MedSLM Architecture Ablation"/></a>

- Pretrained from random initialization across **`903.7M` cleaned PubMed & PMC tokens** (`1.04M` abstracts + `89.6K` papers) on an 8 GB GPU with a custom `16,384`-vocab biomedical BPE tokenizer (`4.69` chars/tok vs. GPT-2 `4.58`).
- Controlled `250M`-token ablation comparing **GPT-2**, **LLaMA** (RMSNorm/RoPE/SwiGLU — wins **`96.1%`** of `29,976` unseen test windows, PPL **`16.17`** at `903.7M`), and **DeepSeek-V2 MLA** (**`6.4×` smaller real KV cache**).
- Fine-tuned on **PubMedQA (`66.8%` vs. `55.2%` baseline)** backed by a 13-gram pretraining decontamination audit (`66.9%` clean holdout).

<sub><code>PyTorch</code> · <code>bf16</code> · <code>Custom 16k BPE</code> · <code>RoPE / SwiGLU</code> · <code>DeepSeek MLA</code> · <code>KV Cache</code></sub>

</td>
<td width="50%" valign="top">

#### 🛡️ [EvalForge-MCP — Sandboxed Agent Benchmark & Anti-Cheat Verifier](https://github.com/mrabhigyan/evalforge-mcp)
<a href="https://github.com/mrabhigyan/evalforge-mcp"><img src="./assets/card_evalforge.svg" width="100%" alt="EvalForge-MCP Anti-Reward-Hacking Benchmark"/></a>

- **Model Context Protocol (`MCP` JSON-RPC 2.0 / `FastMCP`)** server exposing **6 typed coding-agent tools** with holdout-isolated source reads, AST symbol indexing, and atomic unified-diff rollback.
- Executes untrusted patches inside hardened **Docker** containers (`--network=none`, `--read-only` rootfs, `256MB` RAM / `64-PID` cgroup caps; `~28ms` latency) with multi-turn **Gemini / Claude / OpenAI** SFT & GRPO **JSONL RL rollout logging**.
- **3-stage anti-reward-hacking gate** (SHA-256 test locks, **17 Python `ast` rules** catching `__eq__ -> True` & `sys._getframe` stack snooping, hidden holdout splits) blocking **`100% (20/20)`** of cheating patches across **20 Security, PyTorch, Async & Algorithm tasks (60 runs)**.

<sub><code>MCP (JSON-RPC 2.0)</code> · <code>Docker Sandbox</code> · <code>Python AST</code> · <code>Asyncio</code> · <code>RL Rollouts</code></sub>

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

#### 🔒 [Velmask — Live Zero-Trust Privacy Platform](https://github.com/mrabhigyan/velmask-privacy-tools)
<a href="https://velmask.com/tools/"><img src="./assets/card_velmask.svg" width="100%" alt="Velmask Offline Privacy Suite"/></a>

- Engineered and launched **[velmask.com/tools](https://velmask.com/tools/)**, featuring **10+ offline client-side security & AI Prompt PII-Redaction tools** plus an Android Hardware Keystore & TURN-relayed WebRTC voice stack preventing P2P IP leaks.
- Runs 100% client-side in browser RAM — architecturally incapable of exfiltrating user payloads, locked down via zero-inline `CSP: Trusted Types; connect-src 'none'`, TLS 1.3, and HSTS preload.
- Continuously verified with automated **Playwright** zero-network exfiltration assertions.

<sub><code>JavaScript / TS</code> · <code>Android Keystore</code> · <code>WebRTC TURN</code> · <code>CSP Trusted Types</code> · <code>Playwright</code></sub>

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

### 🛠️ Technical Stack

**LLM Pretraining, RL Post-Training, Agents & Evaluation**

<p>
  <img src="https://img.shields.io/badge/PyTorch_(bf16_%2F_CUDA)-0b1120?style=flat-square&logo=pytorch&logoColor=ee4c2c" height="26" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/JAX_·_XLA_HLO_·_Pallas_(TPU)-0b1120?style=flat-square&logo=googlecloud&logoColor=38bdf8" height="26" alt="JAX XLA Pallas"/>
  <img src="https://img.shields.io/badge/RoPE_·_SwiGLU_·_DeepSeek_MLA-0b1120?style=flat-square" height="26" alt="Transformer Internals"/>
  <img src="https://img.shields.io/badge/Custom_BPE_%26_Decontamination-0b1120?style=flat-square&logo=huggingface&logoColor=ffd21e" height="26" alt="Hugging Face"/>
  <img src="https://img.shields.io/badge/LoRA_%2F_PEFT_·_GRPO_RL-0b1120?style=flat-square" height="26" alt="GRPO RL"/>
  <img src="https://img.shields.io/badge/Model_Context_Protocol_(MCP)-0b1120?style=flat-square" height="26" alt="MCP"/>
  <img src="https://img.shields.io/badge/Anti--Reward--Hacking_Verifiers-0b1120?style=flat-square" height="26" alt="RL Verifiers"/>
  <img src="https://img.shields.io/badge/LangGraph_·_Agentic_RAG-0b1120?style=flat-square" height="26" alt="LangGraph"/>
</p>

**Systems, Backend, Sandboxing & Security**

<p>
  <img src="https://skillicons.dev/icons?i=py,cpp,c,ts,js,fastapi,nextjs,react,tailwind,postgres,sqlite,docker,linux,git&perline=14" alt="Languages and Systems"/>
</p>

<img src="./assets/footer.svg" width="100%" alt="Footer"/>
