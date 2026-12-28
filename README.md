<div align="center">

# Hi, I'm Ahmed 👋

### Agentic AI Engineer · LLMs · RAG · Evaluation

**M2 Systèmes Intelligents @ Sorbonne Université · Paris**

<a href="https://www.linkedin.com/in/ahmed-walid-bouanzoul-25648328b/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:Ahmed.walid.bouanzoul@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://huggingface.co/Walid692"><img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"></a>

> **Building, evaluating and deploying reliable AI systems — beyond the prompt.**

</div>

---

## About Me

I build **agentic LLM systems**: agents that choose their tools, ground their answers in retrieved evidence, and are evaluated before anyone relies on them.

With a background in **electronics and automation**, I approach AI like any engineered system: measure it, validate it, understand its failure modes, then ship it.

---

## Featured Projects

### 🚗 [GarageMind](https://github.com/AhmedWalidbou/GarageMind) — Agentic vehicle diagnostic copilot

`Question → ReAct Agent → Retrieval · DTC · VIN · CAN tools → Cited diagnosis`

- **93%** exact tool selection, **0** hallucinated citations, **3/3** trap questions declined, on 15 scenarios written before the agent
- Benchmarked an LSTM autoencoder against Isolation Forest for CAN-bus anomalies: the simpler model won on 3 of 4 attacks

### 🤖 [AgentForge](https://github.com/AhmedWalidbou/AgentForge) — Multi-agent RAG system

`Reader → Analyst → Critic → Retry if score < 0.7`

- **LangGraph** orchestration with an LLM-as-Judge critic and a RAG strategy that adapts to retrieval confidence
- **Mistral 7B** fine-tuned with QLoRA and published on Hugging Face

### 📈 [FinSentinel](https://github.com/AhmedWalidbou/FinSentinel) — Financial NLP with production monitoring

`CamemBERT → FastAPI → Docker → Prometheus → Grafana`

- **0.776** weighted F1 on financial news sentiment, with live drift detection (PSI)
- Monitoring exposed a class the model never predicted, which the accuracy score was hiding

### 🕒 [TempoRAG](https://github.com/AhmedWalidbou/TempoRAG) — RAG for knowledge that changes over time

`RSS → Temporal parsing → Event graph → Agent → Contradiction detection`

- **122** dated events linked by **114** temporal relations
- Dedicated agent that compares events and reports contradictions

---

## Tech Stack

| Area | Tools |
|---|---|
| **Agents & LLMs** | `LangGraph` `LangChain` `Qdrant` `Hugging Face` `QLoRA` `Mistral` |
| **Machine Learning** | `PyTorch` `Transformers` `Scikit-learn` |
| **Backend & MLOps** | `FastAPI` `Docker` `MLflow` `Prometheus` `Grafana` |
| **Languages** | `Python` `SQL` `C/C++` `MATLAB` |
