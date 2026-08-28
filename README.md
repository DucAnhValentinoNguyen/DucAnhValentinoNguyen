# Duc-Anh Nguyen

**Machine Learning Engineer (Working Student)** · M.Sc. Statistics & Data Science, LMU Munich
Agentic systems · Vision-language models · LLM fine-tuning · MLOps

I build models and the machinery that keeps them running — fine-tuning, evaluation
harnesses, deployment, monitoring. My working rule: a result only counts if it is
measured against a published baseline, with a confidence interval, and survives a rerun.

Currently a student researcher at LMU Munich's Department of Statistics, in a research
collaboration with **ZEISS** on multimodal vision-language models for surgical video.

📍 Munich, Germany · 🇩🇪 German C1 · 🇬🇧 English C1
📬 anh.nguyen1@campus.lmu.de · [LinkedIn](https://www.linkedin.com/in/duc-anh-nguyen-ml/) · [Portfolio](https://DucAnhValentinoNguyen.github.io)

**Available from October 2026** — up to 20 h/week as a working student, or full-time for
a 3–6 month internship.

---

## Selected work

Everything in this table is public and runnable. Nothing here links to a repository you
cannot open.

### 1. [service-desk-ai](https://github.com/DucAnhValentinoNguyen/service-desk-ai) — bounded multi-agent operations desk

An enterprise service desk where a front router receives a request, retrieves policy
evidence with citations, and delegates to a bounded ERP, CRM, HR or scheduling
specialist. The model classifies and drafts; **trusted Python code validates its output,
picks the only permitted tools, and holds every protected write behind an approval step.**

The model never sees raw records, never chooses an arbitrary tool, and never executes a
mutation. Unavailable, malformed, unsafe or low-confidence output falls through to human
review by design.

`FastAPI` `Next.js` `RAG + citations` `multi-agent routing` `guardrails` `human-in-the-loop` `Docker Compose` `GitHub Actions` `Terraform/AWS`

### 2. [edge-ml-iot-device](https://github.com/DucAnhValentinoNguyen/edge-ml-iot-device) — ML from training set to device firmware

The whole path a model takes to reach an IoT device: synthetic telemetry → fixed-seed
trainer → checksummed JSON artifact → generated C constants → dependency-free inference
on the device → a compact alert to the API. The cloud is a fleet-management layer; it
never needs the raw samples to know a device found a problem.

The same inference contract is implemented twice, in Python and in C, with the artifact
checksum verified before use.

`edge ML` `C firmware` `FastAPI` `Next.js` `anomaly detection` `Docker Compose` `Gitleaks CI`

### 3. [TraceForge](https://github.com/raj7vasani/munich-ehl-hackathon-2026) — prompt to manufacturable circuit board

European Hackathon League, Munich · **Cognition track** · August 2026 · team of five.

Describe a circuit in plain English; an agent designs it, checks its own electrical and
design rules against live component stock, repairs what it gets wrong, and exports
Gerbers a factory can build. Schematic, PCB, 3D, BOM and fab files all derive from one
Circuit JSON, so they cannot disagree.

Built in one 20-hour window. **I owned the distributor-availability layer** — the Mouser
integration for lifecycle, stock depth and minimum order quantity, plus a web-scraping
sub-agent layer so the design loop never depended on a single stock source.

`agentic AI` `Devin API` `FastAPI` `SSE` `Next.js` `tscircuit` `web scraping`

### 4. [AI Agent Security — Multi-Step Tool Attacks](https://www.kaggle.com/competitions/ai-agent-security-multi-step-tool-attacks/leaderboard)

Kaggle **Featured** competition hosted by **OpenAI** · 4,127 teams · closes 1 Sept 2026.

Python harnesses and prompt suites that drive tool-using agents (GPT-OSS, Gemma) through
adversarial multi-step scenarios. The deliverable is not a clever one-off jailbreak: it
is a *reproducible* failure — one that survives a rerun, has an isolated cause in the
tool-calling or context-handling path, and can be turned into a regression test.

**Currently 498 of 4,127 teams — top 12% — score 89.**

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
hectare point clouds; paper under peer review.

**Store sales forecasting for NKD** — **24% WAPE** on 14-day-ahead forecasts across 1.5
years of sales data (LightGBM, tuned with Optuna).

Happy to walk through any of these.

---

## Publication

**Self-Supervised Learning for Semantic Segmentation of Archaeological LiDAR Point Cloud Data**
Second author · submitted to *ISPRS GeoSpatial Week 2027* · under revision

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
