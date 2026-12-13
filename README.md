<div align="center">

<img src="./assets/hero.svg" width="100%" alt="Abhigyan Kumar Singh — ML & LLM Systems Engineer"/>

<br/>

<p>
  <a href="mailto:singhabhigyan007@gmail.com"><img src="https://img.shields.io/badge/Email-singhabhigyan007%40gmail.com-4f46e5?style=flat-square&logo=gmail&logoColor=white" height="26" alt="Email"/></a>&nbsp;
  <a href="https://velmask.com/tools/"><img src="https://img.shields.io/badge/Live_Product-velmask.com%2Ftools-0d9488?style=flat-square&logo=googlechrome&logoColor=white" height="26" alt="Velmask"/></a>&nbsp;
  <a href="https://github.com/mrabhigyan?tab=repositories"><img src="https://img.shields.io/badge/Status-Open_to_ML_%2F_AI_Engineering_Roles-1e293b?style=flat-square" height="26" alt="Open to ML / AI Roles"/></a>
</p>

</div>

### 🚀 Flagship Engineering Work

<table>
<tr>
<td width="50%" valign="top">

#### 🧬 [MedSLM — 47M Biomedical LM From Scratch](https://github.com/mrabhigyan/Medical_SLM)
<a href="https://github.com/mrabhigyan/Medical_SLM"><img src="./assets/card_medslm.svg" width="100%" alt="MedSLM Architecture Ablation"/></a>

- Pretrained from random initialization on **`903.7M` cleaned PubMed & PMC tokens** on a single 8 GB laptop GPU with a custom `16,384`-vocab biomedical BPE tokenizer.
- Controlled 250M-token study comparing **GPT-2**, **LLaMA** (wins **`96.1%`** of `29,976` unseen test windows, $t = 298.9$), and **DeepSeek-V2 MLA** (**`6.4×` smaller real KV cache**).
- Fine-tuned on **PubMedQA (`66.8%` vs. `55.2%` baseline)** with a 13-gram pretraining decontamination audit (`66.9%` on clean holdout).

<sub><code>PyTorch</code> · <code>bf16</code> · <code>Custom BPE</code> · <code>RoPE / SwiGLU</code> · <code>DeepSeek MLA</code> · <code>KV Cache</code></sub>

</td>
<td width="50%" valign="top">

#### 🩺 [Prescription OCR & Clinical RL (GRPO)](https://github.com/mrabhigyan/prescription-ocr-rl)
<a href="https://github.com/mrabhigyan/prescription-ocr-rl"><img src="./assets/card_rx.svg" width="100%" alt="Prescription OCR & GRPO Safety Benchmark"/></a>

- Handwritten medicine reader modeled around **asymmetric clinical risk**: non-word misspellings get caught by a pharmacist, whereas wrong valid drugs silently reach patients.
- Benchmarked `EasyOCR`, `Qwen2.5-VL-3B` (exposed LLM priors fabricating dosages like `Amoxicillin 500mg`), `TrOCR-base`, and `TrOCR-large` across seen & **zero-shot OOV** drugs.
- Combined LoRA SFT, **7-attack RL reward red-teaming** (closing a *1-char typo boundary-evasion* exploit), and **dual-adapter GRPO** (`< 3 GB` VRAM) for **`83.1%` accuracy & `3.5×` fewer silent errors**.

<sub><code>TrOCR-Large</code> · <code>LoRA / PEFT</code> · <code>GRPO RL</code> · <code>Reward Red-Teaming</code> · <code>Qwen2.5-VL</code></sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🛸 [Alien First Contact — Emergent Agent Grammar](https://github.com/mrabhigyan/alien-first-contact)
<a href="https://github.com/mrabhigyan/alien-first-contact"><img src="./assets/card_alien.svg" width="100%" alt="Alien First Contact Emergent Communication"/></a>

- Multi-agent referential game where two isolated agents invent a shared lexicon and compositional syntax from scratch with zero pre-agreed symbols.
- Evaluates zero-shot compositional generalization on unseen attribute combinations and cross-dialect intelligibility across independently evolved agent pairs.
- Benchmarks LLM protocol emergence (**`~20` games**) head-to-head against from-scratch PyTorch neural signaling networks (**`~15,000` games**).

<sub><code>Multi-Agent Systems</code> · <code>Emergent Communication</code> · <code>PyTorch</code> · <code>Streamlit</code> · <code>SQLite</code></sub>

</td>
<td width="50%" valign="top">

#### 🛡️ [Velmask — 10 Zero-Trust Offline Privacy Tools](https://github.com/mrabhigyan/velmask-privacy-tools)
<a href="https://velmask.com/tools/"><img src="./assets/card_velmask.svg" width="100%" alt="Velmask Offline Privacy Suite"/></a>

- Shipped **10 browser-native security & AI privacy tools** at **[velmask.com/tools](https://velmask.com/tools/)**: AI PII Redactor, QR/UPI Scam Inspector, PDF & EXIF Scrubber, Screenshot Redactor, Fingerprint Audit, and SHA-256 Verifier.
- Runs 100% client-side in browser memory — architecturally incapable of uploading user files, enforced by `Content-Security-Policy: connect-src 'none'`.
- Verified continuously with automated Playwright zero-network exfiltration assertions.

<sub><code>TypeScript / JS</code> · <code>Client-Side AI</code> · <code>CSP Security</code> · <code>Playwright</code> · <code>Zero-Telemetry</code></sub>

</td>
</tr>
</table>

### 🛠️ Technical Stack

**LLM Internals, Post-Training & Evaluation**

<p>
  <img src="https://img.shields.io/badge/PyTorch-0b1120?style=flat-square&logo=pytorch&logoColor=ee4c2c" height="26" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/Hugging_Face-0b1120?style=flat-square&logo=huggingface&logoColor=ffd21e" height="26" alt="Hugging Face"/>
  <img src="https://img.shields.io/badge/Pretraining_%26_Custom_BPE-0b1120?style=flat-square" height="26" alt="Pretraining & Custom BPE"/>
  <img src="https://img.shields.io/badge/RoPE_·_SwiGLU_·_DeepSeek_MLA-0b1120?style=flat-square" height="26" alt="RoPE SwiGLU MLA"/>
  <img src="https://img.shields.io/badge/LoRA_%2F_PEFT-0b1120?style=flat-square" height="26" alt="LoRA PEFT"/>
  <img src="https://img.shields.io/badge/GRPO_%26_RL_Reward_Red--Teaming-0b1120?style=flat-square" height="26" alt="GRPO RL"/>
  <img src="https://img.shields.io/badge/VLMs_%26_HTR_(TrOCR_·_Qwen--VL)-0b1120?style=flat-square" height="26" alt="VLMs & HTR"/>
</p>

**Languages, Backend & Systems**

<p>
  <img src="https://skillicons.dev/icons?i=py,cpp,c,ts,js,fastapi,nextjs,react,tailwind,postgres,sqlite,docker,linux,git&perline=14" alt="Languages and Systems"/>
</p>

<img src="./assets/footer.svg" width="100%" alt="Footer"/>
