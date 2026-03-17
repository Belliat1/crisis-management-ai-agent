# 🌍 Crisis Management Agentic System: AI-Augmented Macroeconomic Dashboard

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red.svg)
![XGBoost](https://img.shields.io/badge/XGBoost-Enabled-orange.svg)
![LangChain](https://img.shields.io/badge/LangChain-Integration-green.svg)
![Ollama](https://img.shields.io/badge/Ollama-Local_LLM-black.svg)

## 📌 Business Context & Objective

Following the geopolitical escalation in early 2026 and the closure of the Strait of Hormuz,
global energy supply chains experienced a historic disruption. This project builds an
end-to-end **Agentic AI System** to analyze, predict, and explain the cascading macroeconomic
risks (inflation and GDP contraction) across global economies.

This application transitions traditional Descriptive Analytics into **Prescriptive AI**,
allowing stakeholders to dynamically assess national vulnerabilities and generate executive
summaries using a local Large Language Model (LLM).

---

## 🏗️ System Architecture & Features

1. **Automated Data Ingestion:** Custom Python pipeline extracting and processing geopolitical
   and pricing data.
2. **Feature Engineering & EDA:** A Macroeconomic Risk Matrix built with `Plotly` to identify
   stagflation thresholds vs. windfall economies.
3. **Predictive Engine (XGBoost):** A machine learning classifier trained to predict national
   vulnerability levels based on fuel price shocks and GDP impact projections.
4. **Multi-Prompt AI Orchestration (LangChain + Llama 3):** Integration of a local LLM via
   Ollama to translate raw ML predictions into human-readable briefings. The system implements
   advanced Prompt Engineering techniques:
   - **Zero-Shot:** Direct instruction evaluation.
   - **Few-Shot:** Strict structural formatting.
   - **Chain-of-Thought (CoT):** Step-by-step logical reasoning to minimize hallucinations.
   - **Meta-Analysis:** AI-on-AI critique, where the model evaluates its own reasoning across
     different cognitive frameworks.

---

## 📊 Visual Showcase

*(Note to recruiters: Screenshots and demo GIFs can be added here to showcase the dashboard
and AI orchestrator outputs.)*

---

## ⚙️ How to Run Locally (Reproducibility)

This project is designed for seamless local deployment using open-source LLMs to ensure
data privacy and zero API costs.

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/crisis-management-ai-agent.git
cd crisis-management-ai-agent
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Ensure Ollama is installed and download the local LLM
```bash
ollama run llama3.2:1b
```

### 4. Launch the Streamlit Application
```bash
streamlit run app.py
```

---

## 👨‍💻 Author

**Johan Felipe Gomez Quintero** | Data Scientist & AI Engineer  
Building scalable data systems and bridging the gap between Machine Learning,
Generative AI, and Business Strategy.

---

## 📄 .gitignore
```text
# Archivos temporales de Python y Jupyter
__pycache__/
.ipynb_checkpoints/
*.pyc

# Entornos virtuales
venv/
env/
.env

# Archivos del sistema operativo
.DS_Store
Thumbs.db
```

---

## 🚀 Git Deployment Commands
```bash
# 1. Inicializa el repositorio local
git init

# 2. Agrega todos los archivos limpios
git add .

# 3. Crea el commit con un mensaje profesional
git commit -m "feat: complete AI orchestrator with XGBoost and local Llama 3 integration"

# 4. Asegura la rama principal
git branch -M main

# 5. Conecta con tu repositorio vacío en GitHub (REEMPLAZA LA URL)
git remote add origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git

# 6. Sube el código a la nube
git push -u origin main
```
