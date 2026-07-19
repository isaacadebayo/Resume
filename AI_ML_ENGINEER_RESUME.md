# ISAAC ADEBAYO
### AI/ML Engineer • MLOps • Agentic & LLM Systems
📍 Canada • ✉️ isaac.adebayojr@gmail.com • 🔗 [LinkedIn](https://linkedin.com/in/isaac-adebayo-ai) • 💻 [GitHub](https://github.com/isaacadebayo)

---

## PROFESSIONAL SUMMARY
AI/ML Engineer who ships end-to-end, production-grade systems—from data ingestion and feature engineering to model training, experiment tracking, and containerized deployment. Built a hybrid fraud detector reaching 0.994 ROC-AUC on 57K held-out transactions, financial forecasters achieving R² up to 0.998, and an agentic multimodal RAG assistant serving voice, text, and image over a cloud data lake via the Model Context Protocol. Fluent across the full MLOps lifecycle (MLflow, DVC, Docker, FastAPI) with a neuroscience and psychology background that anchors a focus on explainable, ethically grounded AI. M.Sc. in Data Science, AI & ML Engineering, Meharry Medical College (May 2026).

---

## TECHNICAL SKILLS
* **Languages:** Python, SQL, Cypher (Neo4j), JavaScript, Bash
* **ML / DL Frameworks:** PyTorch, TensorFlow/Keras, Scikit-learn, XGBoost, LightGBM, Optuna, PyTorch Geometric, Hugging Face Transformers
* **LLM & Agentic:** LangChain,  LangGraph, OpenAI (GPT-5, Whisper, gpt-image-1), Anthropic Claude, FastMCP / Model Context Protocol, RAG, Gradio, BERTScore
* **Deep Learning:** LSTM, Graph Neural Networks (GCNConv), CNN, Vision Transformer (ViT), Whisper audio transformer
* **MLOps & Deployment:** MLflow, DVC, Docker, FastAPI, React, ngrok
* **Data & Cloud:** Google Cloud Storage, PySpark, MongoDB, MySQL, Neo4j, yfinance

---

## SELECTED ENGINEERING PROJECTS

### Real-Time Transaction Fraud Detector — Hybrid XGBoost + Graph Neural Network
* **Stack:** XGBoost · PyTorch Geometric · Optuna · FastAPI · Docker
* Protected revenue and cut manual-review cost by detecting fraud at 0.994 ROC-AUC across 56,962 held-out transactions, using an Optuna-tuned XGBoost + a 7→16→2 GCN that propagates fraud signal across a transaction graph to surface rings per-transaction models miss.
* Reduced wrongful customer declines while catching 90%+ of fraud by tuning the fraud-recall vs. false-positive balance with overall accuracy held at ~1.00.
* Made the metrics trustworthy for deployment by eliminating temporal data leakage from shuffled K-fold and scaler-on-unsplit-data leakage that had inflated scores.
* Enabled live scoring in production by shipping as a FastAPI + Gradio service in Docker with a React dashboard.

### Agentic Multimodal RAG Assistant — MCP Server over a Cloud Data Lake
* **Stack:** LangChain · FastMCP · OpenAI · Gradio · GCS · Whisper · edge-tts
* Replaced manual document lookup with plain-language self-service by building a production FastMCP server (stdio transport) that connects Claude Desktop to a GCS data lake, ingesting 100+ mixed CSV / PDF / TXT documents.
* Gave the chatbot memory and safe tool access by adding a memory agent that persists context across turns and standardizing external data-tool calls over the Model Context Protocol (MCP), so it recalls prior queries and pulls live data reliably.
* Made the assistant usable hands-free and beyond text via a multimodal Gradio UI — voice input (Whisper), text-to-speech (edge-tts), and image generation (gpt-image-1).
* Ensured reliable, reproducible serving through modular, lazy-initialized components (rag_core, rag_mcp_server, UI) validated end-to-end via JSON-RPC and MCP Inspector.


### Apple & NYSE LSTM Stock Forecaster — Full MLOps Stack
* **Stack:** PyTorch · LSTM · MLflow · DVC · yfinance · FastAPI · React · Docker
* Delivered near-index-level forecasting signal by predicting NYSE closes at R² = 0.998 (RMSE ≈ $8) with a Lasso-scaled pipeline and R² up to 0.99 on Apple OHLCV using a two-layer LSTM with 4-fold TimeSeriesSplit.
* Enabled fully auditable experimentation by engineering RSI and EMA features and tracking every Dense vs. LSTM run in MLflow (hyperparameters, MAE/RMSE/R², artifacts).
* Guaranteed reproducibility and production serving via DVC dual GCS + Google Drive remotes, a FastAPI backend, React dashboard, and Dockerized Hugging Face Space.


### Walmart Demand Forecaster — Deep Learning + Gradient Boosting   
* **Stack:** Keras LSTM · Gradient Boosting · MLflow · Scikit-learn
* Reduced overstock waste and optimized store staffing by forecasting weekly sales to within ~11% error (LSTM MAPE 0.106) and R² = 0.90 (Gradient Boosting) using a Keras LSTM and Gradient Boosting.
* Made forecasts simpler for planners to trust by using VIF-based feature selection to remove multicollinearity and benchmarking RF, GB, Linear, and LSTM models under MLflow.


### Ad-Click Prediction Engine — CTR Optimization   
* **Stack:** Scikit-learn · XGBoost · MLflow
*	Sharpened audience targeting and return on ad spend by predicting ad clicks at 96–97% accuracy (macro F1 0.96–0.97) across dual models.
*	Enabled reproducible comparison and one-click rollback by logging all runs and artifacts to MLflow.


### MLOps & Experiment Tracking — Reproducible ML with MLflow + GenAI Tracing   
* **Stack:** MLflow · ngrok · OpenAI · Keras · Scikit-learn
*	Eliminated the “it works on my machine” problem by managing the end-to-end ML lifecycle in MLflow — logging hyperparameters (learning rate, batch size, dropout) and metrics (RMSE, accuracy, loss) so every run is versioned and exactly reproducible.
*	Brought the same observability to LLMs with MLflow GenAI tracing, capturing tokens, inputs, and outputs across prompt chains to debug and cost-track RAG and agentic pipelines.
*	Made experiment dashboards shareable in real time by exposing the local MLflow tracking server through an ngrok tunnel secured with a header/auth file, with OpenAI-to-MLflow autologging streaming traces straight from Colab.


---

## EXPERIENCE

### AI/ML Technical Lead — Graduate Research 
**Meharry Medical College — School of Applied Computational Science** | *Aug 2024 – May 2026*
* Drove measurable outcomes across finance, retail, and healthcare by designing and deploying agentic and predictive ML systems end-to-end, from data to Dockerized deployment.
*	Kept research reproducible and auditable through a disciplined MLOps practice — DVC dataset versioning, MLflow tracking and model registry, Docker containerization.
* Delivered a published capstone thesis from independent research on RAG hallucination and LLM evaluation, and supported coursework in predictive modeling, NLP, and research ethics.


---

## EDUCATION
* **M.Sc. Data Science, AI & ML Engineering** — Meharry Medical College (*May 2026*)
* **B.Sc. Neuroscience | B.A. Psychology** — University of Winnipeg (*Golden Key International Honour Society — Top 15%*)

---

## RESEARCH & PUBLICATIONS
* Adebayo, I. (2026). *RAG Hallucination in LLM Chatbots: Chunking Strategies, Coherence Score, and Fallback Rate as Evaluation Metrics.* M.Sc. Capstone Thesis, Meharry Medical College.
* Adebayo, I. (2025). *Predictive Modeling of Global Life Expectancy (2001–2019): XGBoost and Gradient Boosting Analysis.* MSDS 580.
*	Adebayo, I. (2025). Bias Detection in Clinical NLP: Gradient Boosting vs. Logistic Regression. MSDS 560.![Uploading image.png…]()

---
