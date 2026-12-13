<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,45:4f46e5,100:14b8a6&height=230&section=header&text=Abhigyan%20Kumar%20Singh&fontSize=50&fontColor=ffffff&fontAlignY=36&desc=ML%20%26%20LLM%20Systems%20Engineer%20%C2%B7%20Pretraining%20%C2%B7%20RL%20Post-Training%20%C2%B7%20Evaluation&descSize=17&descAlignY=59&animation=fadeIn" width="100%" alt="Abhigyan Kumar Singh — ML & LLM Systems Engineer"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3000&pause=900&color=38BDF8&center=true&vCenter=true&width=720&lines=Pretraining+language+models+from+scratch+on+an+8+GB+GPU;GPT-2+vs+LLaMA+vs+DeepSeek+MLA+%C2%B7+6.4x+KV-cache+compression;RL+post-training+(GRPO)+%26+adversarial+reward+red-teaming;Shipping+end-to-end+AI+systems+%26+zero-telemetry+tools" alt="ML & LLM Systems Engineering"/>

<p>
  <a href="mailto:singhabhigyankumar@gmail.com"><img src="https://img.shields.io/badge/Email-singhabhigyankumar%40gmail.com-4f46e5?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://velmask.com/tools/"><img src="https://img.shields.io/badge/Live%20Product-velmask.com-0d9488?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Velmask"/></a>
  <img src="https://img.shields.io/badge/Open%20to-ML%20%2F%20AI%20Engineering%20Roles-1e293b?style=for-the-badge" alt="Open to ML / AI Roles"/>
</p>

</div>

---

### ⚡ What I Build

I am an ML engineer focused on **model internals, rigorous evaluation, and shipping reliable systems under real hardware budgets** — from pretraining transformers and custom tokenizers from scratch to post-training vision-language readers with reinforcement learning.

| Proof of Work | Measured Result |
|---|---|
| **[MedSLM — Biomedical LM From Scratch](https://github.com/mrabhigyan/Medical_SLM)** | `46.9M` transformer pretrained on **`903.7M` PubMed/PMC tokens** on a single 8 GB GPU (`16.17` untouched test perplexity; **`6.4×` smaller KV cache** with DeepSeek-V2 MLA) |
| **[Prescription OCR & Clinical RL (GRPO)](https://github.com/mrabhigyan/prescription-ocr-rl)** | **`83.06%` handwritten medicine accuracy** while cutting dangerous Look-Alike/Sound-Alike wrong-drug substitutions by **`3.5×`** via LASA-margin decoding + dual-adapter **GRPO** in `< 3 GB` VRAM |
| **[Alien First Contact — Multi-Agent Language](https://github.com/mrabhigyan/alien-first-contact)** | Two LLM agents with zero shared vocabulary invent a compositional grammar & generalize to unseen objects in **`~20` games** (vs. `15,000` for from-scratch neural baselines) |
| **[Velmask — Zero-Telemetry Privacy Suite](https://github.com/mrabhigyan/velmask-privacy-tools)** | **`10` offline browser security & AI PII-redaction utilities** live at [velmask.com/tools](https://velmask.com/tools/) with **`0` network bytes**, strictly enforced by `CSP: connect-src 'none'` |

---

### 🚀 Flagship Projects

<table>
<tr>
<td width="50%" valign="top">

#### 🧬 [MedSLM — 47M Biomedical LM From Scratch](https://github.com/mrabhigyan/Medical_SLM)
<a href="https://github.com/mrabhigyan/Medical_SLM"><img src="https://raw.githubusercontent.com/mrabhigyan/Medical_SLM/main/results/app_screenshot.png" width="100%" alt="MedSLM interface"/></a>

- Trained from random weights on **`903.7M` cleaned biomedical tokens** (`1.0M` PubMed abstracts + `84k` PMC papers) on one 8 GB laptop GPU.
- Built a custom `16,384`-vocab byte-level BPE tokenizer (`"thrombocytopenia"` = **1 token** vs. GPT-2's **7**).
- Controlled 250M-token ablation across **GPT-2**, **LLaMA** (RMSNorm, RoPE, SwiGLU — wins **`96.1%`** of `29,976` unseen test windows, $t = 298.9$), and **DeepSeek MLA** (**`6.4×` KV-cache compression**).
- Fine-tuned on **PubMedQA (`66.8%` vs. `55.2%` baseline)** with an explicit 13-gram pretraining decontamination audit (`66.9%` on clean subset).

`PyTorch` · `bf16` · `Custom BPE` · `RoPE / SwiGLU` · `DeepSeek MLA` · `KV Cache`

</td>
<td width="50%" valign="top">

#### 🩺 [Prescription OCR & RL Safety Suite](https://github.com/mrabhigyan/prescription-ocr-rl)
<a href="https://github.com/mrabhigyan/prescription-ocr-rl"><img src="https://raw.githubusercontent.com/mrabhigyan/prescription-ocr-rl/main/results/model_comparison.png" width="100%" alt="Prescription OCR model comparison"/></a>

- Built a clinical prescription reader reflecting **asymmetric patient harm**: non-word misspellings get caught by a pharmacist, whereas wrong valid drugs silently reach patients.
- Benchmarked `EasyOCR`, `Qwen2.5-VL-3B` (caught LLM priors fabricating un-written dosages like `Amoxicillin 500mg`), `TrOCR-base`, and `TrOCR-large` across seen, **zero-shot OOV**, and non-drug strata.
- Paired LoRA SFT with **7-attack RL reward red-teaming** (discovering & closing a *1-char typo boundary-evasion* exploit) and **dual-adapter GRPO** (`< 3 GB` VRAM), reaching **`83.06%` accuracy** and **`3.5×` fewer silent substitutions**.

`TrOCR-Large` · `LoRA / PEFT` · `GRPO RL` · `Reward Red-Teaming` · `Qwen2.5-VL`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🛸 [Alien First Contact — Emergent Agent Grammar](https://github.com/mrabhigyan/alien-first-contact)
<a href="https://github.com/mrabhigyan/alien-first-contact"><img src="https://raw.githubusercontent.com/mrabhigyan/alien-first-contact/main/results/dashboard.png" width="100%" alt="Alien First Contact dashboard"/></a>

- Multi-agent referential game where two isolated agents invent a shared language and compositional syntax from scratch with zero pre-agreed symbols.
- Evaluates zero-shot compositional generalization on held-out object combinations and cross-dialect intelligibility between independently evolved populations.
- Benchmarks LLM in-context protocol emergence (**`~20` games**) head-to-head against PyTorch neural signaling baselines (**`~15,000` games**).

`Multi-Agent Systems` · `PyTorch` · `Gemini API` · `Streamlit` · `SQLite`

</td>
<td width="50%" valign="top">

#### 🛡️ [Velmask — 10 Zero-Trust Offline Privacy Tools](https://github.com/mrabhigyan/velmask-privacy-tools)
<p>
  <a href="https://velmask.com/tools/"><img src="https://img.shields.io/badge/LIVE-velmask.com%2Ftools-14b8a6?style=for-the-badge&logo=vercel&logoColor=white" alt="Live at velmask.com/tools"/></a>
  <img src="https://img.shields.io/badge/CSP-connect--src%20'none'-4f46e5?style=for-the-badge&logo=shield&logoColor=white" alt="CSP connect-src none"/>
</p>

- Shipped **10 browser-native security & privacy utilities** executing 100% locally on the user's device:
  - **AI PII Redactor** · **UPI / QR Scam Inspector** · **PDF & EXIF Metadata Scrubber**
  - **Screenshot Redactor** · **SHA-256 Verifier** · **Tracking-Link Cleaner** · **Fingerprint & Entropy Audit**
- Architecturally incapable of exfiltrating user files — enforced at the browser sandbox layer via strict `Content-Security-Policy: connect-src 'none'` and automated Playwright network-zero tests.

`JavaScript / TypeScript` · `Client-Side AI` · `CSP Security` · `Zero-Telemetry`

</td>
</tr>
</table>

---

### 🛠️ Technical Stack

**LLM Internals, Post-Training & Evaluation**

<p>
  <img src="https://img.shields.io/badge/PyTorch-0f172a?style=for-the-badge&logo=pytorch&logoColor=ee4c2c" height="28" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/Hugging%20Face-0f172a?style=for-the-badge&logo=huggingface&logoColor=ffd21e" height="28" alt="Hugging Face"/>
  <img src="https://img.shields.io/badge/Pretraining%20%26%20Custom%20BPE-0f172a?style=for-the-badge" height="28" alt="Pretraining & Custom BPE"/>
  <img src="https://img.shields.io/badge/RoPE%20%C2%B7%20SwiGLU%20%C2%B7%20DeepSeek%20MLA-0f172a?style=for-the-badge" height="28" alt="RoPE SwiGLU MLA"/>
  <img src="https://img.shields.io/badge/LoRA%20%2F%20PEFT-0f172a?style=for-the-badge" height="28" alt="LoRA PEFT"/>
  <img src="https://img.shields.io/badge/GRPO%20%26%20RL%20Reward%20Design-0f172a?style=for-the-badge" height="28" alt="GRPO RL"/>
  <img src="https://img.shields.io/badge/VLMs%20%26%20HTR%20(TrOCR%20%C2%B7%20Qwen--VL)-0f172a?style=for-the-badge" height="28" alt="VLMs & HTR"/>
</p>

**Languages, Backend & Production Tooling**

<p>
  <img src="https://skillicons.dev/icons?i=py,cpp,c,ts,js,fastapi,nextjs,react,tailwind,postgres,docker,linux,git,githubactions&perline=14" alt="Tech Stack"/>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:14b8a6,55:4f46e5,100:0f172a&height=110&section=footer" width="100%" alt=""/>
