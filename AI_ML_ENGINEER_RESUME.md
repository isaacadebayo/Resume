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
*	Evaluated fraud detection capabilities on 56,962 held-out transactions using an Optuna-tuned XGBoost model paired with a 7→16→2 GCN that propagates fraud signals across transaction graphs to surface multi-node anomalies.
*	Structured precision-recall curves to optimize the fraud-recall vs. false-positive trade-off, catching 90%+ of fraudulent activity while minimizing user friction and targeting a reduction in manual review-queue overhead.
*	Enforced production-grade validation integrity by eliminating temporal data leakage from shuffled K-fold splits and correcting scaler-on-unsplit-data leakage.
*	Enabled real-time pipeline inference by serving the model via a FastAPI + Gradio interface encapsulated in Docker with a React dashboard.


### Agentic Multimodal RAG Assistant — MCP Server over a Cloud Data Lake
* **Stack:** LangChain · FastMCP · OpenAI · Gradio · GCS · Whisper · edge-tts
*	Built a production-ready FastMCP server (stdio transport) connecting Claude Desktop to a GCS data lake, automating text extraction across 100+ mixed CSV, PDF, and TXT documents to provide scalable self-service, targeting a reduction in manual consultation bottlenecks.
*	Implemented a persistent conversational memory agent and standardized external tool routing via the Model Context Protocol (MCP) to minimize hallucination rates and verify live data access.
*	Developed a multimodal Gradio UI supporting automated hands-free tasks, integrating voice transcription (Whisper), text-to-speech (edge-tts), and image generation (gpt-image-1).
*	Validated end-to-end network reliability via JSON-RPC protocol tests and the MCP Inspector tool to ensure modular initialization.



### LSTM Financial Time-Series Forecaster — Full MLOps Stack
* **Stack:** PyTorch · LSTM · MLflow · DVC · yfinance · FastAPI · React · Docker
*	Developed an end-to-end asset price forecasting pipeline using a two-layer LSTM with 4-fold TimeSeriesSplit on historical NYSE and Apple OHLCV data.
*	Built a scalable feature-engineering pipeline incorporating technical indicator constraints (RSI, EMA) to consistently outperform naive random-walk baselines.
*	Managed experiment versioning by logging architectural configurations (Dense vs. LSTM layers), hyperparameters, and loss curves directly into an MLflow Tracking environment.
*	Ensured reproducibility using DVC dual storage remotes (GCS and Google Drive) with serving managed through Dockerized Hugging Face.


### Retail Demand Forecaster — Deep Learning + Gradient Boosting   
* **Stack:** Keras LSTM · Gradient Boosting · MLflow · Scikit-learn
*	Formulated a retail forecasting pipeline analyzing historical Walmart weekly sales data to within ~11% error bounds (LSTM MAPE: 0.106) and an R² of 0.90 via Gradient Boosting, demonstrating a capability to optimize store staffing and mitigate overstock waste.
*	Streamlined feature ingestion pipelines using VIF-based multicollinearity selection to filter redundant features
*	Conducted standardized benchmarking of RF, GB, Linear, and LSTM configurations under unified MLflow run states.


### Ad-Click Prediction Engine — CTR Optimization   
* **Stack:** Scikit-learn · XGBoost · MLflow
*	Built dual-model audience-targeting pipelines predicting ad clicks with high macro F1-scores of 0.96–0.97, offering strong potential to lift conversion accuracy and increase return on ad spend (ROI).
*	Enabled systematic model comparisons and rollback procedures by capturing artifact states and pipeline parameters in MLflow.


### MLOps & Experiment Tracking — Reproducible ML with MLflow + GenAI Tracing   
* **Stack:** MLflow · ngrok · OpenAI · Keras · Scikit-learn
*	Eliminated workspace drift by containerizing and managing model development lifecycles in MLflow, ensuring exact tracking of learning rates, batch sizes, and loss tracking.
*	Extended observability to LLM prompt architectures using MLflow GenAI tracing, auditing tokens, inputs, and outputs across LangGraph chains to evaluate RAG latency and API costs.
*	Exposed internal MLflow tracking infrastructure securely using an ngrok tunnel (header-authenticated) to stream Colab training states to distributed endpoints.

---

## EXPERIENCE

### Graduate Researcher & AI/ML Engineer
**Meharry Medical College — School of Applied Computational Science** | *Aug 2024 – May 2026*
*	Designed, built, and open-sourced predictive and generative ML pipelines across financial, retail, and healthcare datasets using clean, modular code architectures.
*	Maintained reproducible repository standards utilizing DVC dataset versioning, Docker environment isolation, and central MLflow model registries.
*	Authored and defended a peer-reviewed Master's thesis on LLM text chunking strategies; supported department curricula in Predictive Modeling and NLP.

---

## EDUCATION
* **M.Sc. Data Science, AI & ML Engineering** — Meharry Medical College (*May 2026*)
* **B.Sc. Neuroscience | B.A. Psychology** — University of Winnipeg (*Golden Key International Honour Society — Top 15%*)

---

## RESEARCH & PUBLICATIONS
* Adebayo, I. (2026). *RAG Hallucination in LLM Chatbots: Chunking Strategies, Coherence Score, and Fallback Rate as Evaluation Metrics.* M.Sc. Capstone Thesis, Meharry Medical College.
* Adebayo, I. (2025). *Predictive Modeling of Global Life Expectancy (2001–2019): XGBoost and Gradient Boosting Analysis.* MSDS 580.
*	Adebayo, I. (2025). Bias Detection in Clinical NLP: Gradient Boosting vs. Logistic Regression. MSDS 560.

---
