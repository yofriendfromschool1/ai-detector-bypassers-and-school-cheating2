# 🤖 AI Detector Bypassers

# 🚨WARNING: [Regarding Claudes New Invisible AI Generated Watermark](https://support.claude.com/en/articles/16266773-how-claude-marks-ai-generated-content)
# 🚨WARNING: [Regarding ChatGPT's New Invisible AI Generated Watermark](https://openai.com/index/eu-text-provenance/)
- https://aclanthology.org/2024.findings-emnlp.821/
- strip via CleanPaste + plain-text paste; don’t submit from Claude’s export if it embeds markers.

[![Discord](https://img.shields.io/badge/Discord-Join%20Server-7289DA?logo=discord&logoColor=white)](https://discord.gg/8mtJc3w4DT)
[![GitHub](https://img.shields.io/badge/GitHub-@yofriendfromschool1-181717?logo=github)](https://github.com/yofriendfromschool1)
prompt optimization: https://coursiv.io/tools/prompt-optimizer https://benchlm.ai/tools/prompt-optimizer https://github.com/linshenkx/prompt-optimizer https://promptoptimizer.tools/
> Bypass AI detectors, AI tools, cheating resources, and more.

> **📌 NOTE:** If any links are down, use [archive.org](https://archive.org) to find cached versions.
> **Disclaimer:** This repo is for educational research on AI detection limitations and local LLM tooling. Academic dishonesty can violate school policy. Use local models and writing tools responsibly.

---

- Always use low - high thinking also never use plan or goal just normal

## 📑 Table of Contents

- [Remote Access Setup](#-remote-access-setup)
- [Optima by Artificial Analysis (Custom Benchmarking)](#-optima-by-artificial-analysis-custom-benchmarking)
- [Local Fine-Tuning with Unsloth](#-local-fine-tuning-with-unsloth-train-on-your-writing-style)
- [Local AI Stack (Ollama / LM Studio)](#-local-ai-stack-ollama--lm-studio--open-webui)
- [Cheap Multi-Model Access](#-cheap-multi-model-access)
- [AI Tools & Chatbots](#-ai-tools--chatbots)
- [AI Comparison & Benchmarking Platforms](#-ai-comparison--benchmarking-platforms)
- [AI Smart Glasses & Accessories](#-ai-smart-glasses--accessories)
- [AI Bypassers & Humanizers](#-ai-bypassers--humanizers)
- [AI Detectors](#-ai-detectors)
- [Uncensored AI & Jailbreak Prompts](#-uncensored-ai--jailbreak-prompts)
- [Self-Grading Tools](#-self-grading-tools)
- [Cheating Tools & Extensions](#-cheating-tools--extensions)
- [Platform-Specific Cheats](#-platform-specific-cheats)
- [Secure Browser / Lockdown Browser Bypass](#-secure-browser--lockdown-browser-bypass)
- [Useful Prompts for Humanized Writing](#-useful-prompts-for-humanized-writing)
- [My Personal Workflow](#-my-personal-workflow)
- [Best Tools (My Opinion / Researched)](#-best-tools-my-opinion--researched)
- [Student Discounts (.edu)](#-student-discounts-edu)
- [Extra Tips & Tricks](#-extra-tips--tricks)
- [AI Leaderboards & Benchmarks](#-ai-leaderboards--benchmarks)
- [Agentic Browsers](#-agentic-ai-browsers)

---

### BEST HARNESSES
- https://hermes-agent.nousresearch.com/
- https://omp.sh/
- https://factory.com/news/frontier-harness
- https://claude.com/product/claude-code
- https://openai.com/codex/
- https://github.com/storytold/craft-anything
- https://github.com/morluto/rea

---

## ✍️ Oh My Pi + OmniRoute: The Human-Sounding Writing Stack

> **Why this section exists:** Most people here are using OMP (Oh My Pi) with OmniRoute already. This is the exact setup for writing, schoolwork, and essays that actually sounds human — not just "passes a detector" but reads like a real student wrote it. This is the workflow that pairs with the humanizers and detectors below.

### Why OMP + OmniRoute for writing?

- **OMP is the harness.** It supports sub-agents, skills, plugins, and output styles. You can run a real essay pipeline (research → outline → draft → critique → polish) instead of one-shot generation.
- **OmniRoute is the model router.** You point writing tasks at a strong model for drafting and a cheaper one for cleanup. OMP talks to OmniRoute instead of hitting providers directly.
- **You keep multi-model flexibility.** Rotating writers (Claude → GLM → Qwen → local fine-tune) beats using one model forever, and OMP + OmniRoute makes that trivial.

**Don't switch harnesses for writing.** The bottleneck is skills and model routing, not the harness. OMP gives you both.

### Setup

```bash
# Wire OMP to OmniRoute
omniroute setup-omp
```

This writes an OmniRoute provider into `~/.omp/agent/models.yml` and can merge model roles into `~/.omp/agent/config.yml`. OMP now routes through OmniRoute.

### Install the writing skills

These change OMP's behavior far more than a harness swap would:

| Skill | What it does | Install |
|-------|-------------|---------|
| **`essay-skills`** (`clyderankin/essay-skills`) | Six-step pipeline: **brief → outline → draft → revise → review → polish**. Creates artifacts so the essay stays coherent across steps. | `npx skills add clyderankin/essay-skills` |
| **`human-readable-writing`** (`JangHyun-bin/human-readable-writing`) | OMP-native. Rewrites compressed noun phrases, keeps claims next to evidence, orders info for the reader. | Manual install into `~/.omp/agent/` |
| **`carpenter`** (`Jeffallan/writing-with-agents`) | Turns an approved outline into clear prose, section by section. | Install via skills CLI |
| **`pi-output-styles`** (`LoneExile/pi-output-styles`) | Live `/style` switching: `teacher`, `reviewer`, `concise`, `explanatory`, `ste`. | Install into OMP |
| **`academic-research-skills`** (`Imbad0202/academic-research-skills`) | 13-agent research team, 12-agent paper writer, multi-perspective reviewer. For longer papers. | Install via skills CLI |
| **`slidev`** (in `pi-skills`) | Build/export Slidev presentations. For school decks. | `omp install` from repo |

### Install the humanization skills

This is the part that makes it **sound human**, not just structured:

| Skill | What it does | Notes |
|-------|-------------|-------|
| **`speak-like-you-eat` (SLYE)** | Pi/OMP-native plugin. Plain-language rewrite after generation. Strips big empty words. | Run `/slye` on demand or `/slye on` for auto. Built for your exact environment. |
| **`humanizer`** (`kvokov/oh-my-ai/humaniser`) | Deep pattern-based cleaning. Targets `-ing` phrases, vague attributions, AI vocabulary (`delve`, `tapestry`, `pivotal`), em-dash overuse, boldface spam. **Voice calibration**: feed it your own writing samples and it matches your rhythm/diction. | The strongest general-purpose humanizer skill. |
| **`anti-ai-detector`** (`jaychouya/anti-ai-detector`) | Tuned specifically to lower AI-detection risk in **academic writing** while preserving technical meaning. | Use as a final pass on graded essays. |
| **`blader humanizer`** (`blader/humanizer`) | Tuned specifically to lower AI-detection risk in **academic writing** while preserving technical meaning. | Use as a final pass on graded essays. |

### The workflow (draft → humanize → verify)

```
1. DRAFT      → Use essay-skills pipeline in OMP (brief → outline → draft)
2. QUICK PASS → /slye in OMP for immediate plain-language rewrite
3. DEEP PASS  → Run humanizer skill (with voice calibration if you have samples)
4. ACADEMIC   → Run anti-ai-detector skill for graded work
5. VERIFY     → ZeroGPT / GPTZero / Sapling / Originality (see detectors section)
```

---

## 🧠 Gentle AI: The Heavier Harness Layer for Pi / OMP

> **Why this section exists:** The OMP + OmniRoute stack above is the lightweight, writing-focused setup. Gentle AI is the next step up if you want a **disciplined engineering environment** layered on top of Pi or OMP — SDD workflows, strict TDD evidence, subagent orchestration, memory, and review guardrails. It is not a replacement for OMP; it sits on top of it.

### What Gentle AI is

Gentle AI is an open-source project from Gentleman Programming that turns AI coding agents into "disciplined engineering environments" with SDD workflows, skills, memory integrations, model routing, and review guardrails across multiple agents. It is not tied to a single agent — it supports Pi, OpenCode, Claude Code, Codex, Cursor, and more than a dozen other agents, each using that agent's native capabilities.

For Pi specifically, Gentle AI installs the **Gentleman harness** as Pi packages, then lets Pi own its own persona, models, SDD agents, chains, and memory wiring. The core package is `gentle-pi`, which adds:

- **Gentleman persona** — a senior-architect operating layer, not a generic chatbot.
- **Work routing discipline** — small tasks stay inline; context-heavy exploration can be delegated; large or risky changes go through SDD/OpenSpec.
- **SDD/OpenSpec assets** — phase agents and chains for init, explore, proposal, spec, design, tasks, apply, verify, and archive.
- **Subagent orchestration** — one parent session stays responsible while child agents explore, implement, test, or review with focused context.
- **Strict TDD support** — apply/verify phases must record RED → GREEN → TRIANGULATE → REFACTOR evidence when a test command is declared.
- **Reviewer protection** — surfaces review workload risk before a task turns into an oversized PR.
- **Per-agent model assignment** — Pi-native modal for assigning stronger or cheaper models to specific SDD/custom agents.
- **Skill discovery registry** — maintains `.atl/skill-registry.md` so review/comment/PR workflows do not silently miss the right skill.
- **Delivery skills** — issue-first PRs, chained PRs, work-unit commits, cognitive docs, comment writing, and Judgment Day review.
- **Shell safety** — blocks destructive shell commands and asks for confirmation on sensitive operations.

### Install (Pi)

```bash
gentle-ai install --agent pi
```

This installs the Pi support stack, which runs exactly these steps:

```bash
pi install npm:gentle-pi
pi install npm:gentle-engram
pi install npm:pi-mcp-adapter
pi exec --yes --package gentle-engram@latest -- pi-engram init
pi install npm:@juicesharp/rpiv-ask-user-question
pi install npm:pi-web-access
pi install npm:pi-btw
```

Start Pi in your project and run `/gentle-ai:status` to check package, SDD assets, OpenSpec, and more.

### Gentle AI + OMP (Oh My Pi)

As of now, **OMP is a separate terminal agent and does not have first-class support in Gentle AI** — there is an open feature request to add OMP as a supported agent using Gentle AI's standard lifecycle while respecting OMP's native configuration, profiles, resource discovery, plugins, extensions, and MCP support. The integration is not yet shipped, so OMP users should treat Gentle AI as a **companion** rather than a drop-in layer: you can still use Gentle AI's concepts and skills alongside OMP, but the automated `gentle-ai install --agent pi` path targets Pi, not OMP.

If you want the full Gentle AI harness experience on top of OMP right now, the practical options are:

1. **Run Gentle AI with Pi** in parallel for engineering-heavy work, and keep OMP for writing (the stack above).
2. **Use Gentle Shell** — a separate Pi workspace that adds ODD (Organic Driven Development), focused sub-agents, native diff review, Engram memory, background jobs, and permission modes. It is built on the Pi agent and is the closest "Gentle AI workspace" for Pi users.
3. **Wait for the OMP integration** to land (track the issue above), then wire it in.

### When to use Gentle AI vs. OMP alone

| Need | Use |
|------|-----|
| Essays, schoolwork, prose, humanization | **OMP + OmniRoute** (the stack above) |
| Structured engineering, SDD, TDD evidence, multi-file PRs | **Gentle AI + Pi** (or Gentle Shell) |
| Both, in one workflow | OMP for writing; Gentle AI/Pi for code; OmniRoute routes models for both |
| One harness to rule them all | Wait for first-class OMP support in Gentle AI, or use Gentle Shell as the Pi-based middle ground |

Gentle AI is not a writing harness — it is an **engineering discipline layer**. The writing stack above remains the right choice for essays. Gentle AI is the answer to "I want OMP's power but with senior-architect guardrails and SDD/TDD structure."

---

### Best Writing Harness

| Tier | Tool | Why |
|------|------|-----|
| **Best overall** | **Oh My Pi (OMP) + OmniRoute** | Multi-model routing, skills, sub-agents, writing pipeline. See the dedicated section above. |
| **Most polished** | Claude Code | Mature writing skill ecosystem (`essay-skills`), strong long-form quality. Closed harness, no easy multi-model routing. |
| **Heavier layer** | **Gentle AI / gentle-pi** | SDD/OpenSpec, strict TDD evidence, subagent orchestration, memory, review guardrails. Sits *on top of* Pi (OMP support pending). Not a writing harness — an engineering discipline layer. |
| **Pi workspace** | Gentle Shell | ODD, focused sub-agents, native diff review, Engram memory. Built on Pi. |
| **Editor-first** | Cursor | Good for selection-based prose editing. Not agent-first. |

---

**Key idea:** OMP is the writing harness. The skills are the writing process. OmniRoute is the model plumbing. The humanizers are the voice layer. Do not rely on OMP's coding defaults alone for essays.

### Prompting for a human voice (works with any model)

When drafting in OMP, add these constraints to your prompt:

- **Vary sentence length dramatically** — mix 6-word sentences with 30-word ones.
- **Use active voice.**
- **Be specific and concrete.** No high-probability generic phrases.
- **One contraction per paragraph.**
- **Don't open paragraphs with meta-organizational language.**
- **Avoid AI vocabulary:** `delve`, `tapestry`, `testament`, `vibrant`, `pivotal`, `showcase`, `fostering`, `underscore`, `landscape` (abstract).
- **No em dashes or en dashes.**

### Style cloning without training (fast)

If you can't fine-tune yet (see Unsloth section below), paste 3–5 of your real paragraphs into OMP and prompt:

> Analyze my writing samples (vocabulary level, sentence length variety, common transitions, how I open paragraphs, how formal I am). Then rewrite the following assignment **indistinguishably in my voice**. Do not sound more educated than the samples. Do not use em dashes. Vary sentence length. Avoid generic AI transitions (Furthermore, In conclusion, It is important to note).

Works best on Claude / GLM / Qwen. This is the single highest-leverage humanization technique — **detectors struggle more with text that matches a real student's voice than with generic humanizers.**

### When to consider switching harnesses

Stay on OMP unless you hit a specific wall:

- **Switch to Claude Code + `essay-skills`** only if OMP keeps "printing code instead of writing prose" even with writing skills installed, or if you want a single `/essay` command with zero setup. That's a polish trade-off, not a capability gap.
- **Gentle-AI for Pi** is worth knowing if you want a heavier harness layer on top of Pi/OMP (SDD, TDD, RDD, 15 agents). It sits *on top of* your setup, not instead of it.
- **Cursor** is editor-first, not agent-first. Less suited to a skill-driven pipeline.

---

### 🎯 Optima by Artificial Analysis (Custom Benchmarking)

> **Optima** is a self-serve platform from [Artificial Analysis](https://artificialanalysis.ai/) that lets you build **custom benchmarks** around your own tasks, datasets, or agent traces [[1], [4]]. 
> 
> Instead of relying on generic public leaderboards, you can upload your own "humanized" writing prompts, essay datasets, or bypass workflows to see exactly which model performs best for *your* specific needs [[22]]. It compares models on intelligence, output speed, latency, and API cost efficiency so you don't waste credits guessing which model sounds the most human or evades detectors the best [[25]].
>
> - **Link:** [artificialanalysis.ai/optima](https://artificialanalysis.ai/optima)
> - **Best for:** Finding the absolute best model for your specific bypass prompts, choosing a base model for Unsloth fine-tuning, or testing automated agentic workflows.

---

## 🖥️ Remote Access Setup

Use **Sunshine + Moonlight + Tailscale** to remotely connect to your home PC from your school laptop (e.g., if your school laptop has been reset).

- [Sunshine](https://github.com/LizardByte/Sunshine) — Host/server on your home PC
- [Moonlight](https://moonlight-stream.org/) — Client on your school device
- [Tailscale](https://tailscale.com/) — VPN mesh network to connect them

> **Optional but recommended:** Use a VPN like [Cloudflare WARP / 1.1.1.1](https://1.1.1.1/) for extra privacy.

---

## 🧠 AI Tools & Chatbots

### General Purpose AI

| # | Name | Link | Notes |
|---|------|------|-------|
| 1 | Gemini (Google) | [gemini.google.com](https://gemini.google.com/) | Best for research/medical |
| 2 | DeepSeek | [chat.deepseek.com](https://chat.deepseek.com) | — |
| 3 | ChatGPT | [chatgpt.com](https://chatgpt.com) | General purpose |
| 4 | Perplexity.ai | [perplexity.ai](https://www.perplexity.ai/) | Research-focused |
| 5 | Copilot (Microsoft) | [copilot.microsoft.com](https://copilot.microsoft.com/) | — |
| 6 | Grok (X/Twitter) | [grok.com](https://grok.com/) | Sounds like Gen Z |
| 7 | Meta AI | [meta.ai](https://www.meta.ai/) | — |
| 8 | Claude | [claude.ai](https://claude.ai/) | Most human-sounding |
| 9 | PentestGPT | [pentestgpt.ai](https://pentestgpt.ai) | Security-focused |

### Writing & Essay AI

| # | Name | Link |
|---|------|------|
| 5 | Conch AI | [getconch.ai](https://www.getconch.ai/) |
| 6 | StealthGPT | [stealthgpt.ai](https://www.stealthgpt.ai/) |
| 7 | WriteSonic | [writesonic.com](https://writesonic.com/) |
| 12 | Ai Thor | [aithor.com](https://aithor.com/) / [aithor.io](https://aithor.io/) |
| 17 | Essay Writer (Editpad) | [editpad.org](https://www.editpad.org/tool/ai-essay-writer) |

### Presentation AI

| # | Name | Link |
|---|------|------|
| 8 | SlidesGPT | [slidesgpt.com](https://slidesgpt.com/) |
| 9 | Presentations.ai | [presentations.ai](https://www.presentations.ai/) |

### Voice Cloning & Text-to-Speech AI

| # | Name | Link |
|---|------|------|
| 18 | Kwicut (Voice Cloner) | [media.io](https://www.media.io/studio/shortcut/voice_clone?lang=en) |
| 19 | Speechify | [speechify.com](https://speechify.com/) |
| 20 | ElevenLabs | [elevenlabs.io](https://elevenlabs.io) |
| 21 | Descript | [web.descript.com](https://web.descript.com/) |
| 22 | Genny Lovo AI | [genny.lovo.ai](https://genny.lovo.ai/) |
| 23 | Zyphra/Zonos | [Playground](https://playground.zyphra.com/chat) / [GitHub](https://github.com/Zyphra/Zonos) |
| 24 | Real-Time Voice Cloning | [GitHub](https://github.com/CorentinJ/Real-Time-Voice-Cloning) |
| 25 | OpenVoice | [GitHub](https://github.com/myshell-ai/OpenVoice) |

### Study & Tutoring AI

| # | Name | Link |
|---|------|------|
| 10 | StudyFetch | [studyfetch.com](https://studyfetch.com) |
| 26 | AI Tutor Pro | [aitutorpro.ca](https://www.aitutorpro.ca/) |
| 29 | Youlearn | [app.youlearn.ai](https://app.youlearn.ai/) |

### Research AI

| # | Name | Link |
|---|------|------|
| 27 | Consensus | [consensus.app](https://consensus.app/search/) |
| 28 | Elicit | [elicit.com](https://elicit.com/) |

### Other Notable AI Tools

| Name | Link | Notes |
|------|------|-------|
| Gizmo AI | [gizmo.ai](https://gizmo.ai/) | OP if you put your school & know each other; has flashcards |

---

## 🦥 Local Fine-Tuning with Unsloth (Train on YOUR Writing Style)

> **Why this matters:** The strongest free method is fine-tuning a local model on *your* old essays, discussion posts, and lowest-AI-detected writing. Detectors struggle more with text that matches a real student's voice than with generic humanizers. This is the endgame version of the "style cloning without training" tip in the OMP section above.

**Official docs:** [unsloth.ai/docs](https://unsloth.ai/docs) · [GitHub](https://github.com/unslothai/unsloth) · [Notebooks](https://docs.unsloth.ai/get-started/unsloth-notebooks)

### What is Unsloth?

Unsloth makes LoRA/QLoRA fine-tuning ~2× faster and uses ~60–70% less VRAM/unified memory than stock Hugging Face. You can:
- Train on Colab/Kaggle for free, or locally on NVIDIA / some AMD / Apple (via export + llama.cpp)
- Start from 4-bit models and export to **GGUF** for **Ollama**, **LM Studio**, **llama.cpp**
- Teach a model *your* tone, vocabulary, and essay structure

> **Note:** Unsloth *training* is best on **Linux / WSL / Windows + NVIDIA CUDA**. On **Mac (Apple Silicon)**, train in Colab or a cheap cloud GPU, then run the exported GGUF locally in LM Studio/Ollama using unified memory.

---

### Install Unsloth (Local — NVIDIA recommended)

#### Option A — Pip (simplest)

```bash
# Python 3.10–3.12, CUDA GPU, recent PyTorch already installed
pip install --upgrade pip
pip install unsloth
```
Option B — Conda (more controlled)
```bash
conda create --name unsloth_env python=3.11 pytorch-cuda=12.1 pytorch cudatoolkit -c pytorch -c nvidia -y
conda activate unsloth_env
pip install unsloth
```
Option C — Free cloud (no GPU at home)
Open an Unsloth Colab notebook(opens in new tab)
Start with Llama 3.1 8B Alpaca or Qwen3 4B/8B notebook
Upload your dataset → train → download LoRA or GGUF
Option D — Docker
See: unsloth.ai/docs — Docker install(opens in new tab)

Check your memory first
What you have	How to check
NVIDIA VRAM	nvidia-smi
Apple unified memory	Apple menu → About This Mac → Memory (M1/M2/M3/M4)
Total usable (rough)	VRAM or unified RAM − ~4–8 GB for OS/apps
Rules of thumb:

Fine-tune (QLoRA 4-bit): needs more headroom than inference
Inference (GGUF Q4): file size ≈ minimum RAM/VRAM; add 2–8 GB for context
MoE models: memory follows total params, not “active” params
Models by unified memory / VRAM
Numbers are practical minimums for Q4 / QLoRA-style use. Leave headroom for OS + context.

Inference (running a model — Ollama / LM Studio / llama.cpp)
Unified memory / VRAM	Recommended models	Hugging Face / Unsloth IDs (examples)	Best for
8 GB	Phi-4-mini, Qwen3 1.7B–4B, Gemma 4 E2B, Llama 3.2 3B	unsloth/Llama-3.2-3B-Instruct, small Qwen3	Short paragraphs, outlines
12–16 GB	Qwen3.5 9B, Gemma 4 12B, Llama 3.1 8B, gpt-oss-20B (tight), Mistral 7B/12B	unsloth/Meta-Llama-3.1-8B-Instruct-bnb-4bit, Gemma 4 12B GGUF	Everyday essays
24 GB	Qwen3 14B–27B, Gemma 4 27–31B, gpt-oss-20B (comfortable), Qwen3.6 35B-A3B (Q3/Q4)	unsloth/Qwen3-14B-bnb-4bit, Gemma 4 31B Q4	Best single-GPU quality
32–36 GB	Qwen3.6 35B-A3B (sweet spot), 32B dense Q4/Q5	Qwen3.6-35B-A3B Q4_K_M	Best local all-rounder
48–64 GB	70B-class Q3/Q4, large MoEs lightly, Qwen coder-class	Llama 70B Q3/Q4, large Qwen	Near-API quality offline
64 GB+	70B Q5/Q6, big MoEs, multi-model	—	Power users / Mac Studio
Fine-tuning with Unsloth (QLoRA 4-bit — approximate minimums)
Model size	QLoRA (4-bit) VRAM	LoRA (16-bit) VRAM	Good starter models
~3B	~3.5 GB	~8 GB	Llama 3.2 3B, Qwen3 4B, Ministral 3B
~7–8B	~5–6 GB	~19–22 GB	Llama 3.1 8B, Qwen3 8B
~14B	~8.5 GB	~33 GB	Qwen3 14B
~20–27B	~14–22 GB	~44–64 GB	gpt-oss-20B, Gemma 4 27B
~32B	~26 GB	~76 GB	Qwen 32B-class
~70B	~41 GB	~164 GB	Needs datacenter / multi-GPU
If you OOM: set per_device_train_batch_size=1, lower max_seq_length (e.g. 1024–2048), enable 4-bit, reduce LoRA r (e.g. 8–16).

Quick pick guide (writing-style fine-tunes)
Your hardware	Train this	Then run via
Colab free / 8–12 GB	Llama 3.2 3B or Qwen3 4B	GGUF → LM Studio
16 GB (RTX 4060 Ti / laptop)	Llama 3.1 8B or Qwen3 8B Instruct	Ollama / LM Studio
24 GB (3090 / 4090 / 5090)	Qwen3 14B or gpt-oss-20B	Ollama / vLLM
Mac 16 GB unified	Train in Colab → export GGUF	LM Studio (Gemma 4 12B / Llama 8B)
Mac 32–64 GB unified	Train remote or small local	Qwen3.6-35B-A3B or Gemma 4 31B Q4
64 GB+ Mac Studio / multi-GPU	Larger Qwen / 70B Q4	LM Studio / llama.cpp
Minimal fine-tune example (your writing style)
1. Build a dataset from your real work (JSONL), 100–500+ high-quality examples beat 10k junk:


{"conversations": [
  {"role": "user", "content": "Write a short paragraph on climate policy for a high school essay."},
  {"role": "assistant", "content": "PASTE YOUR REAL WRITING HERE — same tone, length, mistakes style you actually use."}
]}
Tips:

Use old essays, journal entries, graded papers (your words)
Include variety: short answers, long essays, different subjects
Keep your vocabulary level — don’t “upgrade” every sample to college-professor English
Optional: mix in “rewrite this more like me” pairs
2. Load + attach LoRA


from unsloth import FastLanguageModel

model, tokenizer = FastLanguageModel.from_pretrained(
    model_name = "unsloth/Meta-Llama-3.1-8B-Instruct-bnb-4bit",  # or unsloth/Qwen3-8B-bnb-4bit
    max_seq_length = 2048,
    load_in_4bit = True,
)

model = FastLanguageModel.get_peft_model(
    model,
    r = 16,
    lora_alpha = 16,
    lora_dropout = 0,
    target_modules = [
        "q_proj", "k_proj", "v_proj", "o_proj",
        "gate_proj", "up_proj", "down_proj",
    ],
)
3. Train with SFTTrainer (see Unsloth notebooks for full trainer block). Start with:

per_device_train_batch_size = 2
gradient_accumulation_steps = 4
learning_rate = 2e-4
max_steps = 60 (test) or num_train_epochs = 1–3 (full)
Aim for training loss roughly 0.5–1.0 (task-dependent); loss → 0 often means overfitting
4. Export for local chat apps


# GGUF for Ollama / LM Studio / llama.cpp
model.save_pretrained_gguf(
    "my-writing-model",
    tokenizer,
    quantization_method = "q4_k_m",
)

# Ollama
echo 'FROM ./my-writing-model/unsloth.Q4_K_M.gguf' > Modelfile
ollama create my-writer -f Modelfile
ollama run my-writer "Write a body paragraph about the New Deal in my usual style."
Or drag the GGUF into LM Studio(opens in new tab).

Recommended Unsloth model IDs for writing fine-tunes
Tier	Model ID (examples)	Why
Beginner / low VRAM	unsloth/Llama-3.2-3B-Instruct	Fast experiments
Best starter	unsloth/Meta-Llama-3.1-8B-Instruct-bnb-4bit	Docs + notebooks everywhere
Best open writing (mid)	unsloth/Qwen3-8B-bnb-4bit or Qwen3.5 9B-class	Strong prose + instruct
24 GB sweet spot	Qwen3 14B / gpt-oss-20B Unsloth quants	Serious local writer
Quality per GB	Gemma 4 12B / 31B (Unsloth or GGUF)	Great on 16–24 GB
Style sandbox	Any Instruct model you actually like zero-shot	Fine-tune only helps if base already writes well
Prefer unsloth/...-unsloth-bnb-4bit or official Unsloth quants when available (dynamic 4-bit ≈ better accuracy than naive BnB).

End-to-end local workflow (pairs with Personal Workflow)
Collect 20–100+ of your past writings
Format as chat/instruction JSONL
QLoRA fine-tune 8B–14B with Unsloth (Colab if needed)
Export Q4_K_M GGUF → Ollama or LM Studio
Generate draft locally with system prompt: “Write like the samples you were trained on. No em dashes. Varied sentence length.”
Light human pass + CleanPaste(opens in new tab)
Verify on ZeroGPT / GPTZero / Originality / Sapling
Privacy win: drafts never leave your machine.

Links
Resource	URL
Unsloth docs	https://unsloth.ai/docs(opens in new tab)
Install	https://unsloth.ai/docs/get-started/install(opens in new tab)
VRAM table	https://unsloth.ai/docs/get-started/fine-tuning-for-beginners/unsloth-requirements(opens in new tab)
Free notebooks	https://docs.unsloth.ai/get-started/unsloth-notebooks(opens in new tab)
GGUF export	https://unsloth.ai/docs(opens in new tab) (Saving to GGUF)
Ollama	https://ollama.com(opens in new tab)
LM Studio	https://lmstudio.ai(opens in new tab)
Open WebUI	https://github.com/open-webui/open-webui(opens in new tab)
Hugging Face Unsloth models	https://huggingface.co/unsloth(opens in new tab)


---
## 💻 Local AI Stack (Ollama / LM Studio / Open WebUI)

| Tool | Link | Role |
|------|------|------|
| **LM Studio** | https://lmstudio.ai | Easiest GUI; great on Mac unified memory |
| **Ollama** | https://ollama.com | CLI + API; `ollama run qwen2.5` etc. |
| **Open WebUI** | https://github.com/open-webui/open-webui | ChatGPT-like UI on top of Ollama |
| **llama.cpp** | https://github.com/ggml-org/llama.cpp | Backend for GGUFs |
| **vLLM** | https://github.com/vllm-project/vllm | Fast multi-user (NVIDIA server) |

**Mac tip:** Unified memory (M-series) runs Q4/Q5 GGUFs very well. Prefer **LM Studio** or **Ollama**. Train with Unsloth on Colab/NVIDIA, run at home on Mac.
C. Cheap multi-model access

## 💸 Cheap Multi-Model Access

| Platform | Why use it |
|----------|------------|
| [OpenRouter](https://openrouter.ai/) | One key → Claude, GLM, Qwen, DeepSeek, Mistral, etc. Pay-as-you-go |
| [Arena](https://arena.ai) | Free side-by-side; pick which model sounds most human |
| ~~[Yupp AI](https://yupp.ai)~~ | ~~Many models + community~~ |
| [Together AI](https://chat.together.ai/) | DeepSeek V4.1 Flash 1214/ Kimi K3.1 Pro / GLM 5.3 / Sign-Up / Up To 110 Daily |
| [ISH](https://beta.ish.chat) | Mentioned in workflow; cheap experiments |
| [Groq](https://groq.com/) | Fast Llama/Qwen-class inference |
| [Together](https://together.ai/) / [Fireworks](https://fireworks.ai/) | Open-model APIs |

> Rotate models. Detectors and teachers both overfit on “sounds like ChatGPT.”
D. Expand “Best AI Models” table

### Best AI Models (Writing-Focused)

| Model | Strength | Best used for | Cost vibe |
|-------|----------|---------------|-----------|
| Claude (Opus/Sonnet) | Most human long-form | Final rewrite + prompt 10 | $$ |
| GLM (z.ai) | Human-sounding, less GPT cadence | Rewrite alternative to Claude | $ |
| Qwen3.x / Max | Instruction + solid prose | Drafts + local fine-tune base | $ / free local |
| DeepSeek V3/V4 | Strong cheap generalist | First drafts, STEM explainers | ¢ |
| Gemini Pro/Flash | Research + structure | Sources, outlines, STEM | $ / free tier |
| Grok | Casual Gen Z voice | Informal tone only | $ |
| Kimi | Long context | Long papers from many PDFs | $ |
| Mistral Large | Different “accent,” clean prose | When US models feel samey | $ |
| ChatGPT | General / tools / browsing | Outlines, not always final voice | $ |
| Local fine-tune (Unsloth) | **Your** voice | Final voice match offline | Free (hardware) |

**Ranked workflow suggestion:**
1. Research: Perplexity / Gemini / Kimi  
2. Structure: any smart model  
3. Human prose pass: **Claude or GLM** + prompt 10  
4. Optional: local Unsloth model trained on your writing  
5. Humanizer only if still flagged (Verva (formerly TwainGPT) etc.)  
6. CleanPaste → multi-detector check
E. Dataset / style-cloning tip (under workflow or Unsloth)

### 🧬 Style cloning without training (fast)

If you can't fine-tune yet, paste 3–5 of your real paragraphs and prompt:

> Analyze my writing samples (vocabulary level, sentence length variety, common transitions, how I open paragraphs, how formal I am). Then rewrite the following assignment **indistinguishably in my voice**. Do not sound more educated than the samples. Do not use em dashes. Vary sentence length. Avoid generic AI transitions (Furthermore, In conclusion, It is important to note).

Works best on Claude / GLM / Qwen. (This is also built into the OMP + OmniRoute writing stack section above — see "Style cloning without training.")

---

## 🌐 Agentic AI Browsers

> **Agentic browsers** go beyond traditional browsing—they can autonomously navigate websites, fill forms, extract data, and execute multi-step tasks using natural language prompts.

### Standalone AI Browsers

| Name | Link | Pricing | Best For | Notes |
|------|------|---------|----------|-------|
| Perplexity Comet | [perplexity.ai](https://www.perplexity.ai/) | **Free** | Research & automation | Comet Assistant can navigate web, access email/calendar, complete tasks autonomously |
| BrowserOS | [browseros-ai/BrowserOS](https://github.com/browseros-ai/BrowserOS) | Free | w | Agent Mode for multi-step autonomous tasks |
| Dia Browser | [thebrowser.company](https://thebrowser.company/) | Free (waitlist) | Privacy-conscious users | From Arc team; AI sidebar, context-aware assistant, learns from browsing history |
| Fellou | [fellou.ai](https://fellou.ai/) | $20–$297/mo | Deep research | Deep Action Agent converts prompts to workflows; shows execution plan before acting |
| Genspark | [genspark.ai](https://genspark.ai/) | Free / $25/mo Plus | Offline model access | Autopilot mode; can download and run models locally |
| Sigma AI Browser | — | **Free** | Privacy-first | SigmaGPT runs locally; no cloud dependency; Windows/macOS/Linux/Android/iOS |
| Opera Neon | [opera.com/neon](https://www.opera.com/) | $19.90/mo | Power users | Ad blocker, VPN, highlight-to-explore; Chromium-based |

### AI Features in Traditional Browsers

| Browser | AI Feature | Pricing | Agentic Level | Notes |
|---------|------------|---------|---------------|-------|
| Chrome + Gemini | Auto Browse | Limited free | Full | Google's agentic browsing via Gemini integration (might need canary and to enable in flags glic) |
| Microsoft Edge | Copilot Mode | **Free** | Partial | Multi-tab context awareness; natural voice navigation |
| Claude for Chrome | Extension | Subscription | Full | Anthropic's Claude; site-level permissions; action confirmations |
| Brave Leo | Built-in | Free / Premium | None (assistant only) | Chat, summarization—not autonomous |
| Browserfly | Extension | BYOK | autonomous |
| HARPA.AI | Extension | BYOK | autonomous |
| Agentic Browser | Extension | BYOK | autonomous |
| rtrvr.ai | Extension | BYOK | autonomous |

---

## 🛠️ Developer & Open Source Agentic Tools

> For developers, researchers, and power users who want programmatic control or self-hosted solutions.

### Open Source Frameworks

| Name | Link | Notes |
|------|------|-------|
| Browser Use | [github.com/browser-use](https://github.com/browser-use/browser-use) | **89.1% WebVoyager benchmark**; LangChain integration; Python library or API |
| Vercel Agent Browser | [github.com/vercel/agent-browser](https://github.com/vercel/agent-browser) | Rust CLI; 14k+ GitHub stars; snapshot-based workflow with refs (@e1, @e2) |
| Stagehand | [github.com/browserbase/stagehand](https://github.com/browserbase/stagehand) | TypeScript SDK; `act()`, `extract()`, `observe()` primitives |
| Steel.dev | [steel.dev](https://steel.dev/) | Open-source browser control API; stealth capabilities; web-based debugging UI |
| Open Operator | [github.com/browser-use](https://github.com/browser-use/browser-use) | Browser-Use team's Operator alternative; approval mode available |
| Agent-E | — | DOM Distillation approach; 73.1% WebVoyager; no vision models needed |
| Nanobrowser | Chrome Extension | Quick tasks from browser toolbar; no server setup |
| AgentGPT | [agentgpt.reworkd.ai](https://agentgpt.reworkd.ai/) | No-code agent configuration; self-hostable |

### Cloud Browser Infrastructure

| Name | Link | Notes |
|------|------|-------|
| Browserbase | [browserbase.com](https://browserbase.com/) | Headless Chrome as a service; Stagehand SDK included |
| Bright Data Agent Browser | [brightdata.com](https://brightdata.com/) | Enterprise; 1M+ concurrent sessions; built-in CAPTCHA solving |
| Hyperbrowser | [hyperbrowser.ai](https://hyperbrowser.ai/) | Natural language APIs; managed infrastructure |
| Amazon Nova Act | [aws.amazon.com](https://aws.amazon.com/) | SDK for browser agents; Playwright integration; 0.939 ScreenSpot benchmark |

---

## 🏆 AI Comparison & Benchmarking Platforms

| Name | Link | Notes |
|------|------|-------|
| Arena | [arena.ai](https://arena.ai/?mode=side-by-side) | 2 models side-by-side, includes paid models, community voting |
| Yupp AI | [yupp.ai](https://yupp.ai/) | More community support, more models, includes paid ones like o3 pro |
| LMCouncil | [lmcouncil.ai](https://lmcouncil.ai/) | Benchmarks, comparing, paid models |
---

## 👓 AI Smart Glasses & Accessories

### Available Now

| Name | Link | Notes |
|------|------|-------|
| Meta AI Glasses | [meta.com/ai-glasses](https://www.meta.com/ai-glasses/) | Can livestream via Instagram and have AI answer questions in real-time |
| Solo Glasses | [solosglasses.com](https://solosglasses.com/) | Works with any AI (ChatGPT/Gemini) |
| Even G1 | [evenrealities.com](https://www.evenrealities.com/products/g1-b) | — |
| Envision | [letsenvision.com](https://shop.letsenvision.com/products/glasses-home) | — |
| Xiaomi Smart Glasses | [mi.com](https://www.mi.com/global/product/xiaomi-smart-audio-glasses/) | — |

### Coming Soon

| Name | Link |
|------|------|
| Gemini Google Smart Glasses | [Google Blog](https://blog.google/products/android/android-xr-gemini-glasses-headsets/) |
| Meta Orion | [meta.com/orion](https://www.meta.com/emerging-tech/orion/) |

### Meta AI Glasses Mods & Tips

> The glasses have a built-in mic — you can use "Hey Siri" or "Hey Google" (Android) to interact with AI through them.

- [meta-glasses-gpt (GitHub)](https://github.com/jovanovski/meta-glasses-gpt)
- [Grok Share Link](https://grok.com/share/c2hhcmQtMg%3D%3D_b11ecb8a-3512-4423-89ad-7b443b860bed)
- [Easiest Method (YouTube)](https://www.youtube.com/watch?v=ssnI8_aVdKw)
- [Demo Video (YouTube)](https://youtu.be/wD-PSITnO6Q?si=GoCFNGk_yrByGKWz)

---

## 🔓 AI Bypassers & Humanizers

### Dedicated Humanizer Tools
- https://huggingface.co/how-to-humanize-claude-output-2026

| Name | Link |
|------|------|
| AHumane| [AHumane](https://github.com/yofriendfromschool1/AHumane) |
| Undetectable.aipro | [undetectableai.pro](https://www.undetectableai.pro/) |
| HumanizeMyPaper | [humanizemypaper.com](https://humanizemypaper.com/) |
| ThesisHuman | [thesishuman.com](https://www.thesishuman.com/) |
| Walter Writes AI | [walterwrites.ai](https://walterwrites.ai/) |
| CleverHumanizer | [cleverhumanizer.ai](https://cleverhumanizer.ai/) |
| RewriteIQ | [rewriteiq.com](https://rewriteiq.com/) |
| TheContentGPT | [TheContentGPT](https://thecontentgpt.com) |
| GPTinf | [app.gptinf.com](https://app.gptinf.com/) |
| Cognibypass | [cognibypass.com](https://cognibypass.com/bypass) |
| Spinbot | [spinbot.com](https://spinbot.com/) |
| Humbot | [humbot.ai](https://humbot.ai/) |
| Quillbot | [quillbot.com](https://quillbot.com/paraphrasing-tool) |
| Semihuman | [semihuman.ai](https://www.semihuman.ai/) |
| uPassAI | [upass.ai](https://upass.ai/) |
| Conch AI | [getconch.ai](https://www.getconch.ai/) |
| Undetectable AI | [undetectable.ai](https://undetectable.ai/detector-humanizer) |
| Verva (previously TwainGPT) | [verva.com](https://verva.com/) |
| Lady Bug AI | [ladybugai.us](https://ladybugai.us/humanizer) |
| Grubby.AI | [grubby.ai](https://grubby.ai/dashboard/humanizer) |
| Surferseo | [surferseo.com](https://surferseo.com/ai-humanizer/) |
| WriteHuman | [writehuman.ai](https://writehuman.ai/) |
| WriteSonic | [writesonic.com](https://writesonic.com/) |
| Hix | [bypass.hix.ai](https://bypass.hix.ai/) |
| StealthGPT | [stealthgpt.ai](https://www.stealthgpt.ai/) |
| HumanizeAIPro | [humanizeai.pro](https://www.humanizeai.pro/) |
| DetectGPT | [detectgpt.com](https://detectgpt.com/ai-humanizer) |
| UndetectedGPT | [undetectedgpt.ai](https://www.undetectedgpt.ai/) |
| UnAIMyText | [unaimytext.com](https://unaimytext.com/) |
| Litero AI | [litero.ai](https://litero.ai/) |
| Rephrasy | [rephrasy.ai](https://www.rephrasy.ai/) |
| Cleverspinner | [cleverspinner.com](https://cleverspinner.com/) |
| AI Text Humanizer | [ai-text-humanizer.com](https://ai-text-humanizer.com/) |
| AI Text Converter | [aitextconverter.com](https://aitextconverter.com/) |
| BypassGPT | [bypassgpt.co](https://bypassgpt.co/features/chatgpt-humanizer) |

### Manual Word-Changing Tools

| Name | Link | Notes |
|------|------|-------|
| WordReference | [wordreference.com](https://www.wordreference.com/synonyms/wordhere) | Synonyms |
| Thesaurus | [thesaurus.com](https://www.thesaurus.com/browse/wordhere) | Synonyms |
| Hemingway Editor | [hemingwayapp.com](https://hemingwayapp.com/) | Readability |
| CleanPaste | [CleanPaste.site](https://cleanpaste.site) | AI Watermarks/Non standard words |

### 💡 Pro Tip

> If an AI bypasser doesn't get you to 0% on the first try, **copy the still-detected text and put it back into the bypasser**. Regenerate again and repeat until you hit 0%. This works with most humanizer tools (tested with undetectable.aipro).

---

## 🔍 AI Detectors

> **⚠️ ALWAYS CHECK BEFORE SUBMITTING!** Don't just assume your text is undetectable.

### Free Detectors

| # | Name | Link |
|---|------|------|
| 1 | ZeroGPT | [zerogpt.com](https://www.zerogpt.com/) |
| 2 | GPTZero | [gptzero.me](https://www.gptzero.me/) |
| 3 | Sapling.ai | [sapling.ai](https://sapling.ai/ai-content-detector) |

### Paid Detectors

| # | Name | Link | Notes |
|---|------|------|-------|
| 3 | CopyLeaks | [copyleaks.com](https://copyleaks.com/ai-content-detector) | — |
| 4 | Originality.ai | [originality.ai](https://originality.ai/) | — |
| 5 | Pangram | [pangram.com](https://www.pangram.com/dashboard) | — |
| — | Turnitin AI | — | Bad reviews, not really recommended |
| — | Winston AI | — | — |

---

## 🔓 Uncensored AI & Jailbreak Prompts

### Uncensored AI Platforms

| Name | Link | Notes |
|------|------|-------|
| Venice AI | [venice.ai](https://venice.ai/chat) | — |
| Cleus AI | [cleus.ai](https://cleus.ai/chat) | — |
| LM Studio | [lmstudio.ai](https://lmstudio.ai/) | Windows/Mac/Linux only; search "uncensored" |

### Jailbreak Prompt Resources

- [l0gicx/ai-model-bypass](https://github.com/l0gicx/ai-model-bypass)
- [r/ChatGPTJailbreak](https://www.reddit.com/r/ChatGPTJailbreak/)
- [r/PromptEngineering](https://www.reddit.com/r/PromptEngineering/)
- [Getting Started with Prompt Engineering](https://www.reddit.com/r/PromptEngineering/comments/120fyp1/useful_links_for_getting_started_with_prompt/)
- [Updated LLM Jailbreaking Guide (2025)](https://www.reddit.com/r/ChatGPTJailbreak/comments/1l56aus/updated_llm_jailbreaking_guide/)
- [The True Way to Jailbreak Any AI](https://www.reddit.com/r/ChatGPTJailbreak/comments/1kky3ym/the_true_way_to_jailbrake_any_ai/)
- [jailbreakprompts.cc](https://jailbreakprompts.cc/)
- [LLM Jailbreak Study Taxonomy](https://sites.google.com/view/llm-jailbreak-study/taxonomy)
- [cyberark/FuzzyAI](https://github.com/cyberark/FuzzyAI)
- [elder-plinius/L1B3RT4S](https://github.com/elder-plinius/L1B3RT4S)
- [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S)
- [Discord: basi](https://discord.gg/basi)

### Practice Prompt Injection

- [Gandalf Challenge](https://gandalf.lakera.ai/baseline)
- [Emoji Encoder](https://emoji-encoder.vercel.app/?mode=encode)
- [YouTube: Prompt Injection Tutorial 1](https://www.youtube.com/watch?v=Qvx2sVgQ-u0)
- [YouTube: Prompt Injection Tutorial 2](https://www.youtube.com/watch?v=QoiTBYx6POs)
- [Gandalf Writeup (GitHub)](https://github.com/tpai/gandalf-prompt-injection-writeup)
- [5 Prompt Injection Techniques (Reddit)](https://www.reddit.com/r/PromptEngineering/comments/1k6806u/5_prompt_injection_techniques_i_learned_while/)

---

## 📝 Self-Grading Tools

| Name | Link |
|------|------|
| Cograder | [v2.cograder.com](https://v2.cograder.com/app) |
| EssayGrader | [app.essaygrader.ai](https://app.essaygrader.ai/) |

---

## 🎓 Cheating Tools & Extensions

### All-in-One Answer Tools

| Name | Link | Extension | App |
|------|------|-----------|-----|
| AnswersAI | [answersai.com](https://answersai.com/) | [Chrome](https://chromewebstore.google.com/detail/answersai/kmdgaoalcjcefbgaiookdaigjeepoldf?hl=en) | [Apple](https://apps.apple.com/us/app/answersai-snap-solve/id6459510321) / [Android](https://play.google.com/store/apps/details?id=com.answersai.app&hl=en_US&pli=1) |
| AnswerAI Pro | [answerai.pro](https://answerai.pro/) | [Extension](https://answerai.pro/ext) | [Apple](https://apps.apple.com/us/app/answer-ai-your-ai-tutor/id6446047896) / [Android](https://play.google.com/store/apps/details?id=com.cyberdavinci.gptkeyboard) |
| Monica | [monica.im](https://monica.im/home) | [All Downloads](https://monica.im/download) | — |
| SchoolCheats | [schoolcheats.net](https://schoolcheats.net/) | [Chrome](https://chromewebstore.google.com/detail/school-cheats/dcecjjjnjecoiehclollekjmfgblkkha?hl=en) | [GitHub](https://github.com/schoolcheats) |
AI Calculator: https://github.com/JonasHeselschwerdt/ChatGPT-mod-for-calculators
### Math Solvers

| Name | Link |
|------|------|
| Gauthmath | [gauthmath.com](https://www.gauthmath.com/) |
| Photomath | [photomath.com](https://photomath.com/) |
| Mathway | [mathway.com](https://www.mathway.com/) |

### Canvas Hacks

- [StudyDock](https://github.com/yofriendfromschool1/StudyDock) Open-Source Canvas cheat extension.
- [CanvasHack](https://canvashack.com/) https://discord.gg/8mtJc3w4DT ;)
- [strix/canvas-hack (GitHub)](https://github.com/strix/canvas-hack)
- [Cracked CanvasHack](https://github.com/WendellBounty/CanvasHackCrack) *(also look at commits/directory 😉)*
- [Canvas Quiz Loader (Chrome)](https://chromewebstore.google.com/detail/canvas-quiz-loader/pfagnepdndhkmilceinbebdfbmiddagl?hl=en)
- [Always Active Window](https://webextension.org/listing/always-active.html)
- [brian-girko/always-active (GitHub)](https://github.com/brian-girko/always-active)

> **Canvas Tip:** Use Canvas Blocker or a browser in a VM so it doesn't detect when you leave the page.

### McGraw-Hill

- [brian-girko/always-active](https://github.com/brian-girko/always-active)
- [nrkorte/McGraw-Bot](https://github.com/nrkorte/McGraw-Bot)

### Video Speed Controller

> Useful for finishing required videos quickly. You can also use Cheat Engine attached to the browser to speed things up. also [TimerHooker](https://greasyfork.org/en/scripts/372673-%E8%AE%A1%E6%97%B6%E5%99%A8%E6%8E%8C%E6%8E%A7%E8%80%85-%E8%A7%86%E9%A2%91%E5%B9%BF%E5%91%8A%E8%B7%B3%E8%BF%87-%E8%A7%86%E9%A2%91%E5%B9%BF%E5%91%8A%E5%8A%A0%E9%80%9F%E5%99%A8)

- [Chrome Extension](https://chromewebstore.google.com/detail/video-speed-controller/nffaoalbilbmmfgbnbgppjihopabppdk?hl=en)
- [GitHub Source](https://github.com/igrigorik/videospeed)
- [Firefox Add-on](https://addons.mozilla.org/en-US/firefox/addon/videospeed/)

> **Tip:** Press `X` to advance speed by 10x (customizable in settings).

---

## 🎮 Platform-Specific Cheats

### Quill
- [quill-cheat](https://github.com/ImPotassium/quill-cheat)
- - [quill-cheat](https://github.com/yofriendfromschool1/quill-cheat) (my fork)
- [Always Active Window](https://webextension.org/listing/always-active.html)

### Kahoot

- [CPScript/Kitty-Tools](https://github.com/CPScript/Kitty-Tools)
- [SchoolCheats](https://schoolcheats.net/)

### Edgenuity

- [kaidadnd/Edgenuity-Cheats](https://github.com/kaidadnd/Edgenuity-Cheats)
- [Revolt](https://revolt.ly/download) *(also look at commits/directory 😉)* https://discord.gg/8mtJc3w4DT ;)
- [varTapexe/EdgyPro](https://github.com/varTapexe/EdgyPro)
- [sassysassysalad/edgenuity](https://github.com/sassysassysalad/edgenuity)
- [BINKS3435/edgenuity-hack](https://github.com/BINKS3435/edgenuity-hack)

### Gimkit

- [VillainsRule/Gimmick](https://github.com/VillainsRule/Gimmick)
- [WorleyQ/Gmkites](https://github.com/WorleyQ/Gmkites)
- [penguinify/gimkit-hacks](https://github.com/penguinify/gimkit-hacks)

### Blooket

- [Glixerz/Blooket-Hacks](https://github.com/Glixerz/Blooket-Hacks)
- [therealgliz/blooket-hacks](https://github.com/therealgliz/blooket-hacks)
- [randomstuff69/blooketcheatsplus](https://github.com/randomstuff69/blooketcheatsplus)
- [Yourmother13/minesraft2-blooket-cheats](https://github.com/Yourmother13/minesraft2-blooket-cheats)
- [Blooket-Council/Blooket-Cheats](https://github.com/Blooket-Council/Blooket-Cheats)

### EdPuzzle

- [ading2210/edpuzzle-answers](https://github.com/ading2210/edpuzzle-answers)

### Stukent

- https://github.com/smotired/stukent-stock-predictor
- https://github.com/yofriendfromschool1/stukent-stock-predictor-vibe-rewrite
- https://gpt-stukent-predictor.netlify.app/
- https://claude-stukent-predictor.netlify.app/
- https://gemini-stukent-predictor.netlify.app/

### Quizizz & Quizlet

- [UndercoverGoose/classroom-cheats](https://github.com/UndercoverGoose/classroom-cheats) *(both Quizizz & Quizlet)*
- [gbaranski/quizizz-cheat](https://github.com/gbaranski/quizizz-cheat)
- [jokeri2222/Quizlet-Hack](https://github.com/jokeri2222/Quizlet-Hack)
- [xelaoliver/quizlet-match-solver](http://github.com/xelaoliver/quizlet-match-solver)

### DeltaMath

- [Alex347XD/DMIx](https://github.com/Alex347XD/DMIx)
- [bribes/deltamath-equation-copier](https://github.com/bribes/deltamath-equation-copier)
- [School Cheats](https://schoolcheats.net/deltamath)

### CrosswordLabs

- [connor33341/CrossWordLabs-Hacks](https://github.com/connor33341/CrossWordLabs-Hacks)
- [gdavib/crosswordlabs-hack](https://github.com/gdavib/crosswordlabs-hack)
- [gkamtzir/crosswordlabs-solver](https://github.com/gkamtzir/crosswordlabs-solver)
- [lilamdimadethis/crosswordlabs-Answers-Revealer](https://github.com/lilamdimadethis/crosswordlabs-Answers-Revealer-by-lil-ami)
- [grabovv/js-crossword-labs-solver](https://github.com/grabovv/js-crossword-labs-solver)

### NitroType

- [connor33341/NitroTypeAutoJS](https://github.com/connor33341/NitroTypeAutoJS)
- [connor33341/NitroTypeAuto](https://github.com/connor33341/NitroTypeAuto)
- [kgsensei/NitroType-AutoTyper](https://github.com/kgsensei/NitroType-AutoTyper)
- [wwwg/UltraTypeBot](https://github.com/wwwg/UltraTypeBot)
- [kgsensei/NitroTypeHack2](https://github.com/kgsensei/NitroTypeHack2)

### Sparx
- [blooket1.com/play/sparx%20helper](https://blooket1.com/play/sparx%20helper/)
- [NajmAjmal/sparxmaths](https://github.com/NajmAjmal/sparxmaths)

### Course Hero

- [OriginalAlien/CourseHero-Tool](https://github.com/OriginalAlien/CourseHero-Tool)
- [luigia/Remove-Coursehero-Monthly-Limit](https://github.com/luigia/Remove-Coursehero-Monthly-Limit)
- [gregcw11/CHDL](https://github.com/gregcw11/CHDL)
- [sean3z/coursehero (Gist)](https://gist.github.com/sean3z/49553cda816d6b3a0795dad74b0bd6d2)
- [daijro/CourseHeroUnblur](https://github.com/daijro/CourseHeroUnblur)

### Other

- [ItzSee/exodusbot](https://github.com/ItzSee/exodusbot)
- [kathool/SHELDONBOT](https://github.com/kathool/SHELDONBOT)
- [Cheat Network](https://cheatnetwork.eu/)

---

## 🔒 Secure Browser / Lockdown Browser Bypass

> **Best approach:** Use a VM (Virtual Machine).

- [Reddit Guide: How to Cheat with Respondus Lockdown Browser](https://www.reddit.com/r/uoguelph/comments/jer6el/how_to_cheat_using_the_respondus_lockdown_browser/)
- [Evadus](https://evadus.wtf/)
- [YouTube Tutorial](https://www.youtube.com/watch?v=mvzHo6GqFeo)
- [Lockdown Browser Cheat Guide 2025 (Reddit)](https://www.reddit.com/r/cheatonlineproctor/comments/1nh5f42/lockdown_browser_cheat_guide_2025/)
- [exampiebypass.com](https://exampiebypass.com/blog/)
- [RemoteControlForLockDownBroswer](https://github.com/BaiJin0224/RemoteControlForLockDownBroswer)
- [onlineexamcheats](https://www.youtube.com/@onlineexamcheats/videos)
- [onlineexamcheating.com](https://onlineexamcheating.com/)
- [onlineschoolexploits.sellpass.io](https://onlineschoolexploits.sellpass.io/)
- [Lockdown-Workaround](https://github.com/EamonnPatt/Lockdown-Workaround)
- [Lockdown-Browser-Bypass-for-Mac](https://github.com/Big964/Lockdown-Browser-Bypass-for-Mac)
- [ldbypass](https://github.com/BotDevPanda/ldbypass) **Respondus**
- [r/cheatonlineproctor](https://www.reddit.com/r/cheatonlineproctor/)
- [Some Example](https://www.reddit.com/r/cheatonlineproctor/comments/1rq1xz7/i_was_wondering_if_this_would_work/)
- [old school cheating](https://www.reddit.com/r/cheatonlineproctor/comments/1rm73vu/old_school_cheating/)
- [UpadtedMethod](https://github.com/AsherAuerbach/UpadtedMethod) **Respondus**
  

---

## ✍️ Useful Prompts for Humanized Writing

| # | Prompt |
|---|--------|
| 1 | Write like Hemingway |
| 2 | Use uncommon verbs |
| 3 | Write in a human, conversational style. Write as if you were the author Arthur C. Clarke. Don't use unnecessary words and phrases. |
| 4 | [Fill with your own info — Google Doc](https://docs.google.com/document/d/1vQoB-AKcVbVZxNyIXAcWnCCZ9dwlSsktnqCLkIJF0hw/edit?pli=1&tab=t.0) |
| 5 | [Fill with your own info — Google Doc](https://docs.google.com/document/d/1i60bsqZ8TtW-smdWR58cFy1hX_C4pq-Idqou0BNQHEk/edit?tab=t.0) |
| 6 | Write like Shakespeare |
| 7 | Write like (any good writer or human) |
| 8 | Use high burstiness and high perplexity. |
| 9 | Rewrite the text below in a natural human voice. Do not use hedging phrases like 'may suggest', 'could be argued', 'it is worth considering', or 'one perspective is'. Vary sentence length dramatically — mix 6-word sentences with 30-word sentences. Use one contraction per paragraph. Do not open paragraphs with meta-organizational language. Keep all factual claims intact. Text to rewrite: [paste your original Claude output] |
| 10 | *(See below — the ultimate prompt)* |

### 🏆 prompt 10 (The Ultimate Prompt)

> Use high burstiness and high perplexity. Don't be too repetitive. Don't use em dashes or en dashes. Write more human-like. Don't use unnecessary words and phrases. Don't use wording or big words that only a person in college or a writer would know. You can use professional writers like Mark Twain, Hemingway, and Shakespeare (or any more writers) as an example for your writing style **BUT DO NOT MENTION THEM**. Make it have 0% in AI detectors like ZeroGPT, GPTZero, Originality.ai, CopyLeaks, TurnItIn. And Non-AI detectors, models like Claude or ChatGPT or Gemini if pasted into there it won't detect it as AI.
>
> *(Best used with unpopular but high-quality latest AI models like Claude or GLM. Ask research AI like Perplexity, Grok, or an unbiased AI which model to use — you can even ask for a prompt for it.)*
> *(Less-common models often score lower on detectors that were tuned mostly on ChatGPT/Claude output. Rotating writers (Claude → GLM → Qwen → local fine-tune) beats using one model forever. Always verify with multiple detectors.)*

---

## 🔄 My Personal Workflow

1. **Research:** Use [Perplexity](https://www.perplexity.ai/) or [Grok 4.20 search](https://grok.com/) for the research assignment
2. **Rewrite:** Copy the text into [Claude](https://claude.ai/) or [GLM](https://z.ai) (can use [OpenRouter](https://openrouter.ai/) to be really cheap or [Arena](https://arena.ai) or [ISH](https://beta.ish.chat) ) and have it rewrite using **prompt 10**
3. **Rewrite again:** Optionally have Claude rewrite it again with the same prompt
4. **Humanize:** Use [Verva (previously TwainGPT)](https://verva.com/) with **English (US)** and **Pro** — run it through **twice** and if thats not good enough use with  [CleverHumanizer](https://cleverhumanizer.ai/)
5. **Remove AI Watermarks** Use [Cleanpaste.site](https://cleanpaste.site)
6. **Verify:** Check with all of these to ensure 0%:
   - [Originality.ai](https://originality.ai/)
   - [ZeroGPT](https://www.zerogpt.com/)
   - [GPTZero](https://www.gptzero.me/)
   - [Sapling.ai](https://sapling.ai/ai-content-detector)
  
**For State Testings** 
1. **Install** Linux Mint and customize it to look like windows 10 as much as possible
2. **Install Test App** on linux mint
3. **Install Browsers** like firefox or chrome or edge or zen browser or valvdi or brave or [ladybird](https://ladybird.org/) (when it comes out lmao)
4. **Install warp-cli**
5. **Install some type of cli for AI or ollama**
6. **or just use vm**
if you need to stay in focus and dont want it to see apps:
sudo apt install xserver-xephyr bubblewrap
Xephyr -br -ac -noreset -screen 1280x720 :1 &
new terminal
DISPLAY=:1 bwrap --dev-bind / / --unshare-pid --unshare-ipc commandtoapphere commandtoapphere
or hide an app entirely:
sudo mount -o remount,rw,hidepid=2 /proc

> **Alternative workflow (OMP + OmniRoute):** If you're using OMP + OmniRoute, you can run the entire draft → humanize → verify pipeline inside OMP with skills (`essay-skills`, `speak-like-you-eat`, `humanizer`, `anti-ai-detector`) instead of bouncing between web tools. See the **Oh My Pi + OmniRoute: The Human-Sounding Writing Stack** section at the top.

---

## ⭐ Best Tools (My Opinion / Researched)

### Best AI Detectors

| Tier | Tools |
|------|-------|
| **Paid** | Originality.ai, Copyleaks, Winston AI, GPTZero, ~~Turnitin AI~~ *(bad reviews, not recommended)* |
| **Free** | ZeroGPT, GPTZero, Sapling.ai |

### Best AI Models

| Model | Strength |
|-------|----------|
| Claude | Most human-sounding |
| GLM | Also human-sounding |
| Grok (X/Twitter) | Sounds like current generation / Gen Z |
| Gemini (Google) | Best for research / medical |
| ChatGPT | General purpose / everything |

### Best AI Bypassers / Humanizers

| Tier | Tools |
|------|-------|
| **Paid** | Verva (previously TwainGPT), Cognibypass, Humbot, BypassGPT, Walter Writes AI, RewriteIQ |
| **Free** | Humbot, Hix.ai, Rephrasy, UnAIMyText, GPTInf, BypassGPT, Clever Humanizer |

> **💡 Another free method:** Feed the AI your own old writing samples so it can train on your style. The more you give, the better. You can also use your lowest AI-detected content as training material. For a skill-based version of this, see the **OMP + OmniRoute** section — `humanizer` skill with voice calibration does exactly this.

### Best Writing Harness

| Tier | Tool | Why |
|------|------|-----|
| **Best overall** | **Oh My Pi (OMP) + OmniRoute** | Multi-model routing, skills, sub-agents, writing pipeline. See the dedicated section above. |
| **Most polished** | Claude Code | Mature writing skill ecosystem (`essay-skills`), strong long-form quality. Closed harness, no easy multi-model routing. |
| **Heavier layer** | Gentle-AI for Pi | SDD/TDD/RDD, 15 agents. Sits *on top of* OMP. |
| **Editor-first** | Cursor | Good for selection-based prose editing. Not agent-first. |

---

## 🎓 Student Discounts (.edu)

> If you're a college student or have a student email ending in **.edu**, these services offer discounts/free trials:

| # | Service | Offer | As Of |
|---|---------|-------|-------|
| 1 | Gemini | 15 months free | May 22, 2025 |
| 2 | X/Grok | ~1 month free (sign up with .edu email; believed to last until end of year or forever) | May 22, 2025 |
| 3 | ChatGPT | 2 months free (until end of May 2025) | May 22, 2025 |

> **Let me know if there are more!**

> **Tip for worksheets:** If you get a printed worksheet or PDF, search the name on Google. If you can't find it, use **Google Dorking** like: `filetype:pdf "worksheet name"`

---

## 🧰 Extra Tips & Tricks

### Extras
https://github.com/drperkybottom10/CheatSheetAI
https://github.com/frfaker/School-User-Scripts-Cheats
https://github.com/GN-math-hub/School-Chaets
https://github.com/DeroXP/gfy
https://github.com/DeroXP/evading-school-blockers
https://github.com/ubn2/CheckMyDraftAI

### Can't Copy Highlighted Text?

- Use an extension to convert to PDF: **"Print Selection to PDF"** or [Glasp](https://glasp.co/)
- Get a copy text extension: **Allow Copy+**, **Copy Text Easily**, or similar
- Use **GoFullPage** or **Lightshot** for screenshots
- **CTRL + P** (or **⌘ + P** on Mac) to print the page as PDF
- **CTRL + SHIFT + P** to print all pages
- Make sure to select **"Microsoft Print to PDF"** or **"Save as PDF"**
- **CTRL + A** to select all text, then **CTRL + P** to print

### Can't Paste? Or want to make so when you do paste, it types it out due to history?

- Get the extension: **"Enable Copy Paste"** or **"Don't F\*\*k with Paste"**
- Also make sure to paste with **CTRL + SHIFT + V** to paste without font.
- [PasteHuman](https://github.com/TheManWhoLikesToCode/PasteHuman)
- [Paste2Type](https://chromewebstore.google.com/detail/paste2type/mlenefmjpkailimgimnkahahmjjmjhnc)
- [ClipType](https://chromewebstore.google.com/detail/cliptype/jbjdlajdpnagnfmjboghohgieipifdic)
- [Clipboard-typer](https://github.com/behaviorism/clipboard-typer)
- [Human Typer](https://chromewebstore.google.com/detail/humantyper-realistic-auto/emnddjmjlkmgkdcfcpgppmibpekkgifp?authuser=0&hl=fr)
- [Human Paste](https://chromewebstore.google.com/detail/human-paste/omjadkbfijjgpkbljbmfhdkbpljabhaf)
- [autotyper](https://github.com/himanshp1656/autotyper)
- [human-typing-simulation](https://github.com/mondemonde/human-typing-simulation)
- [Universal-Human-Paster-Typer](https://github.com/yofriendfromschool1/Universal-Human-Paster-Typer)
- [Chrome-Extension-Human-Typer-Paster](https://github.com/yofriendfromschool1/Chrome-Extension-Human-Typer-Paster)
  
### Slides?
- https://chat.z.ai/
- https://www.kimi.com/

## Restricted device?
- If on chrome and you're really restricted to things like wifi, click 3 dots top right of chrome than "Search this tab with Google Lens" than you can use google search ai with the tab.


### More Info:
- [Free Media Heck Yeah's AI Section](https://fmhy.net/ai)
- [cleverhumanizer community](https://cleverhumanizer.ai/community/)
- [forum.benchmarkreviews.com humanize ai community](https://forum.benchmarkreviews.com/c/ai/197)
- [r/BypassAiDetect](https://www.reddit.com/r/BypassAiDetect/)
- [r/humanizeAIwriting](https://www.reddit.com/r/humanizeAIwriting/)
- [r/bestaihumanizers](https://www.reddit.com/r/bestaihumanizers/)
- [r/WritingWithAI](https://www.reddit.com/r/WritingWithAI/)
- [r/AIDetectionAcademia](https://www.reddit.com/r/AIDetectionAcademia/)
- [Draft44.com](https://draft44.com) (NOTE I DO NOT KNOW IF IT IS LEGIT BUT LAST OPTION)

---

## 📊 AI Leaderboards & Benchmarks

| Name | Link |
|------|------|
| Arena Leaderboard | [arena.ai/leaderboard](https://arena.ai/leaderboard) |
| HumanizerBench | [humanizerbench.com](https://humanizerbench.com/) |
| paperbleach ai humanizer bench | [paperbleach.ai/ai-humanizer-benchmark](https://paperbleach.ai/ai-humanizer-benchmark) |
| HuggingFace Arena | [huggingface.co](https://huggingface.co/spaces/arena-ai/chatbot-arena-leaderboard) |
| OpenLM Arena | [openlm.ai](https://openlm.ai/chatbot-arena/) |
| Vellum LLM Leaderboard | [vellum.ai](https://www.vellum.ai/llm-leaderboard) |
| LLM Stats | [llm-stats.com](https://llm-stats.com/) |
| Snorkel Leaderboard | [leaderboard.snorkel.ai](https://leaderboard.snorkel.ai/) |
| exploitbench | [exploitbench.ai](https://exploitbench.ai) |
| BridgeBench | [bridgebench.ai](https://www.bridgebench.ai) |
| Countless.dev | [countless.dev](https://countless.dev/) |
| LiveCodeBench | [livecodebench.github.io](https://livecodebench.github.io/) |
| Simple Bench | [simple-bench.com](https://simple-bench.com/) |
| Scale Leaderboard | [scale.com/leaderboard](https://scale.com/leaderboard) |
| Next.js AI Agent Evaluations | [next.js.org/evals](https://nextjs.org/evals) |
| DeepResearch Bench | [deepresearch-bench.github.io](https://deepresearch-bench.github.io/) |
| DeepSWE | [deepswe.datacurve.ai](https://deepswe.datacurve.ai) |
| AI Stats (Phaseo) | [ai-stats.phaseo.app](https://ai-stats.phaseo.app/) |
| ARC Prize Leaderboard | [arcprize.org/leaderboard](https://arcprize.org/leaderboard) |
| Epoch AI Benchmarks | [epoch.ai/benchmarks](https://epoch.ai/benchmarks) |
| LM Council Benchmarks | [lmcouncil.ai/benchmarks](https://lmcouncil.ai/benchmarks) |
| Yupp AI Leaderboard | [yupp.ai/leaderboard](https://yupp.ai/leaderboard) |
| Artificial Analysis | [artificialanalysis.ai](https://artificialanalysis.ai/) |
| Artificial Analysis Models | [artificialanalysis.ai/leaderboards/models](https://artificialanalysis.ai/leaderboards/models) |
| Humanity's Last Exam | [artificialanalysis.ai/evaluations/humanitys-last-exam](https://artificialanalysis.ai/evaluations/humanitys-last-exam) |
| Agent's Last Exam | [agents-last-exam.org](https://agents-last-exam.org/) |
| SnitchBench | [snitchbench.t3.gg](https://snitchbench.t3.gg/) |
| SnitchBench (old?) | [www.snitchbench.com](https://www.snitchbench.com/) |
| LiveBench | [livebench.ai](https://livebench.ai/) |
| LLM Arena (.ai) | [larena.ai](https://larena.ai/) |
| CyberGym | [cybergym.io](https://www.cybergym.io/) |
| AGI Safe | [agi.safe.ai](https://agi.safe.ai/) |
| WeirdML | [htihle.github.io/weirdml](https://htihle.github.io/weirdml.html) |
| Math Arena | [matharena.ai](https://matharena.ai/) |

---

## 💬 Community & Contributions

> **LET ME KNOW** if you have anything else that's not on here! Put it in [Issues](../../issues) and I will add and approve it.

> **Also:** Join the Discord for more stuff (including things I can't post here due to DMCA): [discord.gg/8mtJc3w4DT](https://discord.gg/8mtJc3w4DT)

---

*Made with ❤️ by [@yofriendfromschool1](https://github.com/yofriendfromschool1)*
incase they find ai detected, argue:
https://github.com/yofriendfromschool1/Proof
AI detectors have no place in schools – they’re way too broken and unfair.
Here’s the straight truth: these tools that promise to spot if a kid used ChatGPT or whatever are just not good enough. They miss real AI writing all the time and worse, they accuse innocent students of cheating way too often. Schools should stop using them completely. The false positives alone cause real damage, and the whole thing is too messy and biased to trust.
Start with the big one – even OpenAI, the company behind ChatGPT, gave up on their own detector. They built it to catch AI text, but it only nailed 26% of the stuff that was actually written by AI. And it wrongly flagged 9% of real human writing as fake. If the creators can’t get it right, why would any school tool be better? They shut it down in 2023 because it was so unreliable.
Turnitin, the big one lots of teachers use, claims their false positive rate is under 1%. Sounds safe, right? But real tests show otherwise. The Washington Post ran an experiment with high school kids. One girl wrote a full original essay on socialism – her own words, got an A from her teacher. Turnitin flagged parts of it as AI anyway. She could’ve been pulled into an integrity hearing for nothing. Another test on the same tool hit false positives as high as 50% in some samples. And they even had to add warnings because their scores get shaky on anything under 20% AI.
It gets worse when you look at who gets hit hardest. Stanford ran a study on seven different detectors. They tested essays from U.S.-born eighth-graders – near perfect accuracy. But switch to TOEFL essays written by kids whose first language isn’t English? Sixty-one percent got called AI-generated. And 97% of those essays got flagged by at least one of the seven tools. The researcher James Zou put it plain: these numbers raise serious questions about fairness, and foreign-born students could get unfairly accused or punished. Same thing happens with neurodivergent kids or anyone who writes in a more formal or repetitive way – the tools think that screams “robot.”
Then there’s the total lack of agreement between detectors. Run the exact same piece through a few of them and you get wild different answers. One might say 0% AI, the next says 80% or more. I saw a real test where a writer put his own short article – 100% human, typed in 15-20 minutes – into Copyleaks, Brandwell, and ZeroGPT. One tool flagged it hard enough that an editor rejected it, while others gave lower or mixed scores. Same thing with AI text: a detector built for older ChatGPT models often misses newer stuff unless you tweak it. Edit a sentence, add a personal story, or just ask the AI to “write like a teenager” and suddenly another detector lets it slide completely. It’s guesswork.
Even famous documents get caught in the mess. Some detectors tagged the entire U.S. Constitution as 100% AI-written. The Declaration of Independence too. If the tools can’t tell human history from ChatGPT, how are they supposed to judge a kid’s essay?
The reason this matters in schools is simple. A false positive isn’t just a number – it’s a student stressed out, maybe facing detention or a zero on the paper, all because a black-box algorithm guessed wrong. Teachers end up playing cop instead of teaching. And since AI keeps getting better, detectors will always lag behind. One study after another shows the tools aren’t fit for serious use. Universities like Vanderbilt already turned off Turnitin’s AI checker for exactly these reasons.
Instead of leaning on broken tech, schools should focus on what actually works: talk to the student about their process, look at drafts, or teach kids how to use AI as a tool without hiding it. Punishing based on shaky scores just kills trust and hurts the wrong people.
Bottom line, these detectors are inaccurate, biased, and cause way more harm than good. Ditch them in education before more innocent kids pay the price.
