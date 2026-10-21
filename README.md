# Duc-Anh Nguyen

**Machine Learning Engineer (Working Student)** · M.Sc. Statistics & Data Science, LMU Munich
Agentic systems · Vision-language models · LLM fine-tuning · MLOps

I build models and the machinery that keeps them running — fine-tuning, evaluation
harnesses, deployment, monitoring. My working rule: a result only counts if it is
measured against a published baseline, with a confidence interval, and survives a rerun.

Currently a student researcher at LMU Munich's Department of Statistics, in a research
collaboration with **ZEISS** on multimodal vision-language models for surgical video.

🔧 **Open source:** merged fixes in two public repositories —
[Project-MONAI/MONAI](https://github.com/Project-MONAI/MONAI) (8.7k ★;
[PR #9117](https://github.com/Project-MONAI/MONAI/pull/9117), a collapsed minority class that
the aggregate score could not see) and [kunchenguid/gnhf](https://github.com/kunchenguid/gnhf)
(3.8k ★; [PR #213](https://github.com/kunchenguid/gnhf/pull/213), a 183x undercount in the
agent's token-budget safety cap).

📍 Munich, Germany · 🇩🇪 German C1 · 🇬🇧 English C1
📬 anh.nguyen1@campus.lmu.de · [LinkedIn](https://www.linkedin.com/in/duc-anh-nguyen-ml/) · [Portfolio](https://DucAnhValentinoNguyen.github.io)

**Available from October 2026** — up to 20 h/week as a working student, or full-time for
a 3–6 month internship.

---

## Selected work

Everything in this table is public and runnable. Nothing here links to a repository you
cannot open.

### 1. [MONAI](https://github.com/Project-MONAI/MONAI) — merged fix to a metric that missed a collapsed class (8.7k stars)

**[PR #9117](https://github.com/Project-MONAI/MONAI/pull/9117) · merged into `dev` on 16 October 2026 · closes [#9116](https://github.com/Project-MONAI/MONAI/issues/9116)**

`EmbeddingCollapseMetric` is meant to warn when a model's embeddings lose their
representational diversity. Its summary score ignored the one indicator that can see
collapse confined to a single class: per-class rank was computed, returned, and then left
out of every reduction. With `reduction="max"` — documented as the worst-case score for
safety-critical use — a class could be **fully collapsed (`per_class_rank == 1.0`) while
the aggregate reported a healthy embedding space.**

I folded the worst per-class score into the reduction as a single term, so `max` is now
the worst case across every indicator and `mean` keeps one vote per indicator instead of
drifting as the number of classes grows. Four regression tests use a synthetic set with a
healthy 200-sample majority class and a collapsed 8-sample minority class, including one
showing that the global indicators alone miss it. Docstrings updated; 2 files, +78 / −4 lines.

`Python` `PyTorch` `metric design` `regression testing`

### 2. [gnhf](https://github.com/kunchenguid/gnhf) — merged fix to a 3.8k-star autonomous coding agent

**[PR #213](https://github.com/kunchenguid/gnhf/pull/213) · merged into `main` · shipping in v0.1.46 · closes [#212](https://github.com/kunchenguid/gnhf/issues/212)**

gnhf runs a coding agent in an unattended loop against an objective. Its `--max-tokens`
safety cap was **undercounting spend by 183x**: adapters report four token buckets, the
orchestrator stored two, and the budget check silently dropped cache reads and writes.
One reported run believed it was at 22% of a 1M-token budget while it had already
billed 41.1M tokens and $48.64. The cap never fired.

I widened orchestrator state to carry all four buckets and normalized the adapter
boundary so they stay mutually exclusive — **Claude was folding cache reads into
`inputTokens`, Codex nests cached tokens inside OpenAI's `input_tokens`** — then
threaded the corrected total through the renderer, exit summary and CLI help so the
displayed numbers agree with the enforced cap.

Merged through the maintainer's `no-mistakes` gate: three AI review rounds, all
findings resolved, 760 tests green, 6 CI checks passed.

`TypeScript` `token accounting` `provider adapter normalization` `regression testing` `conventional commits`

### 3. [service-desk-ai](https://github.com/DucAnhValentinoNguyen/service-desk-ai) — bounded multi-agent operations desk

An enterprise service desk where a front router receives a request, retrieves policy
evidence with citations, and delegates to a bounded ERP, CRM, HR or scheduling
specialist. The model classifies and drafts; **trusted Python code validates its output,
picks the only permitted tools, and holds every protected write behind an approval step.**

The model never sees raw records, never chooses an arbitrary tool, and never executes a
mutation. Unavailable, malformed, unsafe or low-confidence output falls through to human
review by design.

`FastAPI` `Next.js` `RAG + citations` `multi-agent routing` `guardrails` `human-in-the-loop` `Docker Compose` `GitHub Actions` `Terraform/AWS`

### 4. [edge-ml-iot-device](https://github.com/DucAnhValentinoNguyen/edge-ml-iot-device) — ML from training set to device firmware

The whole path a model takes to reach an IoT device: synthetic telemetry → fixed-seed
trainer → checksummed JSON artifact → generated C constants → dependency-free inference
on the device → a compact alert to the API. The cloud is a fleet-management layer; it
never needs the raw samples to know a device found a problem.

The same inference contract is implemented twice, in Python and in C, with the artifact
checksum verified before use.

`edge ML` `C firmware` `FastAPI` `Next.js` `anomaly detection` `Docker Compose` `Gitleaks CI`

### 5. [TraceForge](https://github.com/raj7vasani/munich-ehl-hackathon-2026) — prompt to manufacturable circuit board

European Hackathon League, Munich · **Cognition track** · August 2026 · team of five.

Describe a circuit in plain English; an agent designs it, checks its own electrical and
design rules against live component stock, repairs what it gets wrong, and exports
Gerbers a factory can build. Schematic, PCB, 3D, BOM and fab files all derive from one
Circuit JSON, so they cannot disagree.

Built in one 20-hour window. **I owned the distributor-availability layer** — the Mouser
integration for lifecycle, stock depth and minimum order quantity, plus a web-scraping
sub-agent layer so the design loop never depended on a single stock source.

`agentic AI` `Devin API` `FastAPI` `SSE` `Next.js` `tscircuit` `web scraping`

### 6. [AI Agent Security — Multi-Step Tool Attacks](https://www.kaggle.com/competitions/ai-agent-security-multi-step-tool-attacks/leaderboard)

Kaggle **Featured** competition hosted by **OpenAI** · 4,187 teams · closed September 2026.

Python harnesses and prompt suites that drive tool-using agents (GPT-OSS, Gemma) through
adversarial multi-step scenarios. The deliverable is not a clever one-off jailbreak: it
is a *reproducible* failure — one that survives a rerun, has an isolated cause in the
tool-calling or context-handling path, and can be turned into a regression test.

**Finished at rank 461 of 4,187 teams on the public leaderboard.**

`LLM agents` `tool calling` `MCP` `red teaming` `evaluation`

---

## Also public

[**neetcode-gpt**](https://github.com/DucAnhValentinoNguyen/neetcode-gpt) — a GPT built from scratch ·
[**NN-from-scratch**](https://github.com/DucAnhValentinoNguyen/NN-from-scratch) ·
[**dtMBO**](https://github.com/DucAnhValentinoNguyen/dtMBO) — decision-theoretic acquisition functions for Bayesian optimization (bachelor thesis) ·
[**VCM-Track**](https://github.com/DucAnhValentinoNguyen/VCM-Track-a-relational-database-of-voluntary-carbon-market-projects) — SQL database of voluntary carbon market projects ·
[**NVIDIA Nemotron reasoning challenge**](https://github.com/DucAnhValentinoNguyen/NVIDIA-Nemotron-Model-Reasoning) ·
[**BirdCLEF+**](https://github.com/DucAnhValentinoNguyen/BirdCLEF-) ·
[**InstaSHAP benchmarks**](https://github.com/DucAnhValentinoNguyen/InstaSHAP-benchmarks)

## Not public, described instead

**Surgical vision-language foundation model** (LMU × ZEISS) — fine-tuned SigLIP2 into a
surgical-domain vision encoder that beats MedSigLIP, Qwen3-VL-8B and LLaVA-OneVision-7B
by **more than 10 points** balanced accuracy on 16-class frame classification
(Hyper-Kvasir), scaled to 120-minute videos.

**Archaeological LiDAR segmentation** — self-supervised autoencoder pipeline over 10+
hectare point clouds; manuscript in preparation.

**Store sales forecasting for NKD** — **24% WAPE** on 14-day-ahead forecasts across 1.5
years of sales data (LightGBM, tuned with Optuna).

Happy to walk through any of these.

---

## Publication

**Self-Supervised Learning for Semantic Segmentation of Archaeological LiDAR Point Cloud Data**
Second author · in preparation for *ISPRS GeoSpatial Week 2027* · not yet submitted

---

## Tools I actually use

**Languages** Python · SQL · C/C++ · CUDA · R · Bash

**ML / DL** PyTorch · Hugging Face Transformers · PEFT/LoRA · scikit-learn · LightGBM · Optuna

**LLM & agents** Tool calling · MCP · structured outputs · RAG & vector search · multi-agent
routing · guardrails and human-in-the-loop approval · prompt and context engineering ·
quantization (int4) and pruning

**Evaluation** Standing eval harnesses · confidence intervals · per-class error analysis ·
benchmarking against published baselines · Weights & Biases sweeps

**MLOps & backend** FastAPI · Next.js · Docker & Compose · GitHub Actions CI/CD · DVC ·
Hydra · Evidently · Prometheus · pytest/ruff/mypy

**Cloud & infra** GCP (Vertex AI, Cloud Run, Cloud Build) · AWS (S3, EC2/SageMaker, Terraform) ·
Linux · SLURM GPU clusters (H100, A100) — which I also administer for my department

---

## Background

**M.Sc. Statistics & Data Science** — LMU Munich, 2025–present
MLOps · Applied Deep Learning · Deep Learning for NLP · Explainable AI · Statistical Learning

**B.Sc. Statistics & Data Science** (CS minor) — LMU Munich, 2021–2025 · final grade **1.8**

Before this I spent two and a half years as a teaching assistant for two undergraduate
courses of 100+ students each, which is where I learned that an explanation only works if
the person listening can use it afterwards.

---

<sub>If you are hiring for machine learning, LLM or MLOps work in Munich — I read every message.</sub>
