# Thiruvel Andagurunathan Pandian

**MSc Data Science · University of Bristol** &nbsp;|&nbsp; Data Scientist & AI Engineer

Bridging ML research and production systems — from **multi-omics GNN pipelines** for drug target prediction, to **real-time agentic AI** architectures and **financial time series** forecasting. I build end-to-end: model theory → training → API → deployment.

**Open to UK-based roles in:**
- 🔬 **Healthcare AI & Omics Research** — GNN, multi-omics integration, biomarker & target discovery
- ⚙️ **AI / LLM Engineering** — agentic systems, MCP pipelines, real-time ML APIs
- 💹 **Finance & Quantitative Analysis** — LSTM, time series modelling, risk & churn prediction

📍 Bristol, UK &nbsp;·&nbsp; **Eligible for Skilled Worker Visa sponsorship** &nbsp;·&nbsp; Open to roles across UK

---

## 🏗️ Featured Experiences

### 1 · Multi-Omics GNN Pipeline for Drug Target Prediction &nbsp;`Healthcare AI / Omics`
**MSc Research · University of Bristol** &nbsp;|&nbsp; PyTorch · GAT · ANOVA · z-score normalisation

> 3-stage Graph Neural Network architecture integrating genomics, transcriptomics & proteomics for disease-association ranking — no knowledge graph dependency.

- **Sub-Pipeline 1** — Learnable adjacency matrix via scaled dot-product attention (separate Q/K weight matrices + soft thresholding); purely data-driven graph topology from multi-omics feature correlations
- **Sub-Pipeline 2** — Per-omics GAT₁ transformation → multi-head GAT₂ with sparse adjacency masking
- **Sub-Pipeline 3** — Per-node MLP classifier outputting ranked disease-association probabilities
- Preprocessing: ANOVA feature selection, meta-data alignment, z-score normalisation across omics layers

`PyTorch` `GAT` `GNN` `multi-omics` `bioinformatics` `drug target prediction`

---

### 2 · Agentic AI Systems — MCP Search Agent + Real-Time Voice AI &nbsp;`Technology / LLM Engineering`
**[mcp_searchagent](https://github.com/Thiruvel-AP/mcp_searchagent) · agentic-friend** &nbsp;|&nbsp; Google ADK · LiteLLM · FastAPI · Docker · CUDA

> Production-grade agentic pipelines — LLM agents querying external tools via Model Context Protocol, and a full-duplex real-time voice assistant with barge-in support.

- **MCP Search Agent** — GPT-OSS-20B LLM querying external search providers via Model Context Protocol; structured results persisted to PostgreSQL; provider-agnostic and modular
- **Real-time Voice AI** — Rolling VAD state machine (partial/final flush modes in faster-whisper), TTS on `facebook/mms-tts-eng` with CUDA float16 warm-up, end-to-end barge-in over WebSocket
- **Agentic Automation Platform** *(WIP)* — Manager Agent coordinating dual pipelines (job scraping + application) over Google ADK + LiteLLM + local Ollama; fully configurable via single user JSON

`Google ADK` `LiteLLM` `MCP` `FastAPI` `WebSocket` `CUDA` `Docker` `Ollama`

---

### 3 · Financial ML — Time Series Forecasting & Churn Prediction &nbsp;`Finance / Quantitative Analysis`
**[BitcoinForecasting](https://github.com/Thiruvel-AP/BitcoinForecasting) · [Banking-Customer-Churn-Prediction](https://github.com/Thiruvel-AP/Banking-Customer-Churn-Prediction)** &nbsp;|&nbsp; LSTM · R · TensorFlow · Python

> Sequence modelling on financial price signals and classification pipelines for customer behaviour — covering both price forecasting and retention analytics.

- **Bitcoin OHLCV Forecasting** — LSTM trained on Open/High/Low/Volume data; cyclic date encoding for temporal periodicity; supervised sequence generation predicting Open and Close prices
- **Customer Churn Prediction (R)** — End-to-end ML pipeline: feature engineering, class imbalance handling, model selection and comparison, threshold optimisation for banking retention strategy
- Methods applied: sliding window construction, temporal cross-validation, lag feature engineering, probability calibration

`LSTM` `TensorFlow` `R` `time series` `OHLCV` `churn modelling` `sequence generation`

---

## 💻 Core Stack

| Layer | Tools |
|---|---|
| **ML / DL** | PyTorch · TensorFlow · scikit-learn · GAT · GNN · LSTM |
| **Agentic AI** | Google ADK · LiteLLM · MCP · Ollama · LangChain |
| **MLOps** | Docker · CUDA · FastAPI · REST APIs · Git · Kubernetes |
| **Data Engineering** | NumPy · Pandas · Apache Spark · PostgreSQL · MongoDB |
| **Languages** | Python · R · TypeScript · JavaScript · LaTeX |

---

## 🌐 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/Thiruvel-AP)

💬 *Let's build intelligent systems that solve real problems in healthcare, finance, and beyond.*
