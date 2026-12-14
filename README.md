<div align="center">

# AtillAI — هوش مصنوعی آتیلا

### AI models · Disease detection · Machine learning · Deep learning · Reinforcement learning · Statistics & data science

**شرکت هوش مصنوعی فردیس داده‌پردازان آتیلا** · Tabriz, Iran · [atillai.ir](https://atillai.ir)

[![Website](https://img.shields.io/badge/atillai.ir-orange?style=for-the-badge)](https://atillai.ir)
[![Focus](https://img.shields.io/badge/AI%20·%20Medical%20AI%20·%20ML%20·%20DL%20·%20RL-blue?style=for-the-badge)](https://atillai.ir)
[![Contact](https://img.shields.io/badge/Start%20a%20project-Contact%20us-success?style=for-the-badge)](https://atillai.ir)

</div>

---



## ⭐ Research code — statistics × modern ML
Paper-style, Colab-runnable implementations built from scratch (zero-dependency Python, tested, CI green), each with measured results and architecture visuals at the top of its README.
| Project | What it implements | Measured result |
|---|---|---|
| [**hybrid-forecasting**](https://github.com/AtillaAiGroup/hybrid-forecasting) | GBDT, LSTM (manual BPTT), PatchTST-lite, N-BEATS, DeepAR-lite, TFT-lite + ridge stacking and split-conformal intervals | Stack MASE **0.240**; 90% conformal coverage **0.918** |
| [**quantum-regression**](https://github.com/AtillaAiGroup/quantum-regression) | Variational quantum regressor (data re-uploading, parameter-shift), ZZ/IQP quantum-kernel ridge, hybrid quantum–classical ensemble, noise & barren-plateau diagnostics | Hybrid test R² **0.954–0.981**; no quantum-advantage claim |
| [**conformal-prediction**](https://github.com/AtillaAiGroup/conformal-prediction) | Split / Mondrian / CV+ / jackknife+ / APS / RAPS / EnbPI / ACI, weighted covariate shift | α=0.10 coverage **0.920**; weighted shift 0.840 → **0.920** |
| [**offline-reinforcement-learning**](https://github.com/AtillaAiGroup/offline-reinforcement-learning) | BC, offline DQN, CQL-lite, IQL-lite, TD3+BC-lite, off-policy evaluation (WIS/FQE) | GridWorld IQL **8.59** (success 0.93), best of the suite |
| [**diffusion-flow-matching**](https://github.com/AtillaAiGroup/diffusion-flow-matching) | DDPM, DDIM, score matching + Langevin, classifier-free guidance, rectified flow + reflow, EMA | Two-moons DDIM-20 MMD² **0.0018**; mode coverage **1.00** |
![Hybrid forecasting — measured results](https://raw.githubusercontent.com/AtillaAiGroup/hybrid-forecasting/main/docs/assets/results.svg)
![Quantum regression — measured results](https://raw.githubusercontent.com/AtillaAiGroup/quantum-regression/main/docs/assets/results.svg)

## ⭐ Flagship & special repositories

- [**trading-bot-backtester**](https://github.com/AtillaAiGroup/trading-bot-backtester) — Event-driven trading-bot backtester with seven strategies, a Q-learning RL agent, risk management, and realistic costs.
- [**time-series-forecasting-lab**](https://github.com/AtillaAiGroup/time-series-forecasting-lab) — From-scratch forecasting lab: ETS/Holt-Winters, Theta, Croston, AR/ARIMA-lite, lag-ridge, and conformal intervals, all tested.
- [**awesome-persian-ai**](https://github.com/AtillaAiGroup/awesome-persian-ai) — Curated, link-verified resources for Persian/Farsi NLP, LLMs, speech, OCR, datasets, and evaluation.
- [**ml-statistics-cookbook-fa**](https://github.com/AtillaAiGroup/ml-statistics-cookbook-fa) — Persian cookbook of 28 tested ML & statistics recipes in pure stdlib Python: bootstrap, conformal prediction, calibration, and more.
- [**persian-rag-benchmark**](https://github.com/AtillaAiGroup/persian-rag-benchmark) — Original Persian RAG QA dataset (74 questions) with a BM25 baseline and retrieval/answer evaluation.
- [**QNNRegressorfor-Predictive-Analysis-of-Target-Variable**](https://github.com/AtillaAiGroup/QNNRegressorfor-Predictive-Analysis-of-Target-Variable) — Variational quantum neural-network regressor in pure Python, with an exact statevector simulator — no quantum SDK needed.
- [**avaledger-android**](https://github.com/AtillaAiGroup/avaledger-android) — Offline Persian voice finance for Android: speak تومان commands, confirm, and keep the ledger on-device.

**AtillAI** is an AI company building production systems that work on real
Persian data — contracts, invoices, medical and industrial records — where
generic English-first tooling breaks: Arabic/Persian code-point mixing, ZWNJ,
Jalali dates, checksum-validated identifiers, and evaluation protocols that
must survive peer review.

We deliver research-grade engineering across artificial intelligence,
disease-detection models, machine learning, deep learning, reinforcement
learning, statistics and data science: tested, reproducible, and honest
about its limits. No inflated claims — code, tests and documented
limitations speak for themselves.

> **Open to projects & collaboration** — AI/RAG systems, disease detection &
> medical AI, ML/DL/RL models, statistics and data science.
> Start at **[atillai.ir](https://atillai.ir)** or write to **mahdi.pourabdollah@atillai.ir**.

## 🗂️ Fields & repositories — رسته‌ها و ریپوها

### 🤖 Artificial Intelligence — مدل‌های هوش مصنوعی

LLM/RAG chatbots and Document AI for Persian language and documents.

| Project | What it does |
|---|---|
| [**persian-rag-toolkit**](https://github.com/AtillaAiGroup/persian-rag-toolkit) | Persian-first RAG / chatbot building blocks: normalisation, hybrid BM25 + dense retrieval, citation-grounded answers that refuse without evidence |
| [**persian-rag-demo**](https://github.com/AtillaAiGroup/persian-rag-demo) | Citation-grounded Persian RAG demo — BM25 from scratch, ZWNJ-aware tokenization, refusal without evidence |
| [**document-ai-fa**](https://github.com/AtillaAiGroup/document-ai-fa) | Persian Document AI: OCR post-processing, Jalali dates, checksum-validated national IDs, IBANs and invoices with confidence scores |
| [**contract-analyzer-fa**](https://github.com/AtillaAiGroup/contract-analyzer-fa) | Persian contract clause & risk extraction demo — transparent rule-based scoring, CLI + RTL web UI |
| [**invoice-ocr-fa**](https://github.com/AtillaAiGroup/invoice-ocr-fa) | Extract & validate fields from Persian invoice OCR text — Jalali dates, sheba/national-code checks |

### 🩺 Disease Detection & Medical AI — مدل‌های تشخیص بیماری

Models and rigorous evaluation for clinical and tabular medical data.

| Project | What it does |
|---|---|
| [**tabular-ml-benchmark-fa**](https://github.com/AtillaAiGroup/tabular-ml-benchmark-fa) | Leakage-safe evaluation for disease-detection / clinical tabular models: nested CV, calibration, exact McNemar and bootstrap inference |
| [**disease-diagnosis-ml**](https://github.com/AtillaAiGroup/disease-diagnosis-ml) | Disease-risk ML pipeline on labelled synthetic data — logistic regression from scratch, calibration, fairness |
| [**medical-ai-stats-fa**](https://github.com/AtillaAiGroup/medical-ai-stats-fa) | Rigorous ML evaluation for medical tabular data — AUC, calibration, bootstrap CI, decision curves |

### 📈 Machine Learning — یادگیری ماشین

| Project | What it does |
|---|---|
| [**tabular-ml-benchmark-fa**](https://github.com/AtillaAiGroup/tabular-ml-benchmark-fa) | Rigorous tabular ML benchmarking with honest baselines and reproducible, appendix-ready reports |
| [**persian-name-intelligence**](https://github.com/AtillaAiGroup/persian-name-intelligence) | Dictionary-first hybrid + character n-gram Naive Bayes (from scratch) for Persian name gender & origin classification |
| [**disease-diagnosis-ml**](https://github.com/AtillaAiGroup/disease-diagnosis-ml) | Disease-risk ML pipeline on labelled synthetic data — logistic regression from scratch, calibration, fairness |

### 🧠 Deep Learning — یادگیری عمیق

Neural models built and tested with the same reproducible standard.

| Project | What it does |
|---|---|
| [**deep-learning-fa**](https://github.com/AtillaAiGroup/deep-learning-fa) | Neural network from scratch in pure Python — MLP, backprop, Adam, gradient checking, Persian RTL UI |

### 🎮 Reinforcement Learning — یادگیری تقویتی

RL agents and environments with honest baselines and reproducible evaluation.

| Project | What it does |
|---|---|
| [**reinforcement-learning-fa**](https://github.com/AtillaAiGroup/reinforcement-learning-fa) | Bandits (UCB, Thompson) with regret analysis + Q-learning gridworld — seeded, pure Python, Persian RTL UI |

### 📊 Statistics & Data Science — آمار و علم داده

| Project | What it does |
|---|---|
| [**tabular-ml-benchmark-fa**](https://github.com/AtillaAiGroup/tabular-ml-benchmark-fa) | Calibration (ECE/Brier), exact McNemar, paired-bootstrap AUC inference and leakage guards |
| [**medical-ai-stats-fa**](https://github.com/AtillaAiGroup/medical-ai-stats-fa) | Statistics for medical AI — AUC, calibration, bootstrap CI, decision curves |
| [**data-science-toolkit-fa**](https://github.com/AtillaAiGroup/data-science-toolkit-fa) | Persian EDA toolkit — profiling, outliers, correlation, Jalali dates, Persian reports. Pure stdlib |
| [**persian-rag-toolkit**](https://github.com/AtillaAiGroup/persian-rag-toolkit) | Persian NLP data pipelines: normalisation, chunking, hybrid retrieval and evaluation |
| [**document-ai-fa**](https://github.com/AtillaAiGroup/document-ai-fa) | Validated extraction from Persian documents with provenance offsets |
| [**persian-name-intelligence**](https://github.com/AtillaAiGroup/persian-name-intelligence) | Hand-curated Persian name dataset and transparent held-out metrics |

## 📱 Practical Persian apps

Small, focused, Persian-first (RTL) applications — built, tested and shipped:

| App | Purpose |
|---|---|
| [**shop-ledger-fa**](https://github.com/AtillaAiGroup/shop-ledger-fa) | Shop ledger / دفتر حساب فروشگاه — products, sales, تومان invoices, profit reports |
| [**study-planner-fa**](https://github.com/AtillaAiGroup/study-planner-fa) | Study planner / برنامه‌ریز مطالعه — SM-2 spaced repetition and exam countdowns |
| [**crm-lite-fa**](https://github.com/AtillaAiGroup/crm-lite-fa) | Lightweight CRM / مدیریت مشتری — pipeline, notes and follow-up reminders |
| [**expense-tracker-fa**](https://github.com/AtillaAiGroup/expense-tracker-fa) | Expense tracker / مدیریت هزینه — budgets and Jalali-month summaries |

## 🛠️ Tools & stack

`Python` · `PyTorch` · `scikit-learn` · `Transformers / LLMs` · `RAG & vector search` ·
`OCR / Document AI` · `Statistics & calibration` · `FastAPI` · `TypeScript` ·
`GitHub Actions CI` · `pytest`

## ℹ️ About AtillAI

AtillAI (شرکت هوش مصنوعی فردیس داده‌پردازان آتیلا) is based in Tabriz, Iran,
and was founded by Dr. Mahdi Pourabdollah. The company builds Persian-first,
research-grade AI for language, documents, medical data and decision-making.

## 🤝 Work with us — سفارش پروژه و همکاری

Have Persian documents, medical/clinical data, or a product idea that generic
AI tools handle poorly? We accept project orders, consulting and research
collaboration:

1. **Tell us the problem** — via [atillai.ir](https://atillai.ir) or mahdi.pourabdollah@atillai.ir
2. **We scope honestly** — feasibility, data needs, evaluation plan and limits up front
3. **We build & validate** — tested code, reproducible results, documented trade-offs

## 📬 Contact — تماس

| Channel | Link |
|---|---|
| 🌐 Website / سایت | [atillai.ir](https://atillai.ir) |
| ✉️ Work email / ایمیل کاری | [mahdi.pourabdollah@atillai.ir](mailto:mahdi.pourabdollah@atillai.ir) |
| 💼 LinkedIn | [linkedin.com/in/dr-mahdi-pourabdollah-89191516b](https://www.linkedin.com/in/dr-mahdi-pourabdollah-89191516b/) |
| 🎨 Twine | [twine.net/mahdipourabdollah](https://www.twine.net/mahdipourabdollah) |
| 🎓 ORCID | [0009-0007-4768-1068](https://orcid.org/0009-0007-4768-1068) |
| 📚 Zenodo (DOI) | [10.5281/zenodo.25132274](https://doi.org/10.5281/zenodo.25132274) |
| 🐙 GitHub | [github.com/AtillaAiGroup](https://github.com/AtillaAiGroup) |
| 📍 Location | Tabriz, Iran (Asia/Tehran) |

---

<div dir="rtl" align="right">

**آتیلا (AtillAI)** — شرکت هوش مصنوعی فردیس داده‌پردازان آتیلا، تبریز.
ما در همه رسته‌های هوش مصنوعی کار می‌کنیم: مدل‌های هوش مصنوعی و RAG/چت‌بات فارسی،
مدل‌های تشخیص بیماری و هوش مصنوعی پزشکی، یادگیری ماشین، یادگیری عمیق،
یادگیری تقویتی، آمار و علم داده. ریپوهای نمونهٔ هر رسته در بالا لینک شده‌اند.
برای سفارش پروژه، مشاوره یا همکاری پژوهشی از طریق [atillai.ir](https://atillai.ir)
یا ایمیل mahdi.pourabdollah@atillai.ir در تماس باشید.

</div>
