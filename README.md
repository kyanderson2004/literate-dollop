##### literate-dollop

# AI Engineering: A Complete 12-Week Course

A practical, 12-week curriculum and portfolio roadmap for intermediate Python developers moving into AI engineering. Through structured lessons, guided labs, and **8 hands-on projects**, this course takes you from classical machine learning and neural networks from scratch to evaluated RAG systems, LoRA fine-tuning, tool-using agents, and deployed, monitored AI services.

📘 **Full Handbook:** [`AI_Engineering_Course.pdf`](./AI_Engineering_Course.pdf)

---

## Course Roadmap & Projects

| Weeks | Phase | Core Topics | Project |
| :--- | :--- | :--- | :--- |
| **1–2** | ML Foundations | ML lifecycle, leakage-free pipelines, ensembles, metrics, error analysis | **P1:** Customer Churn Prediction |
| **3** | Deep Learning | MLPs, manual backprop in NumPy, optimizers, PyTorch fundamentals | **P2:** MNIST From Scratch, Then PyTorch |
| **4** | Deep Learning | Convolutions, ResNets, transfer learning, data augmentation | **P3:** Waste Image Classifier (TrashNet) |
| **5–6** | Deep Learning | Tokenization, attention from scratch, Transformers, Hugging Face | **P4:** Fine-Tuned Transformer Text Classifier |
| **7–8** | LLM Engineering | Prompting, structured outputs, token economics, hybrid RAG, evals | **P5:** Chat With Your Documents (Evaluated RAG) |
| **9** | LLM Engineering | LoRA/QLoRA fine-tuning, dataset curation, LLM evals, tool-using agents | **P6:** LoRA Fine-Tune + Tool-Using Agent |
| **10–11** | Deployment & MLOps | FastAPI, Docker, load testing, MLflow, GitHub Actions CI, drift & LLMOps | **P7:** Deployed, Monitored Model Service |
| **12** | Capstone | Integration, hardening, evaluation harness, system card, demo | **P8:** Ship an End-to-End AI Product |

---

## Prerequisites & Hardware

* **Skills:** Intermediate Python (`numpy`, `pandas`, basic `git`). No prior ML or advanced math background required.
* **Hardware:**
  * **Weeks 1–3 & 10–11:** Runs comfortably on any standard CPU laptop.
  * **Weeks 4–9:** Free GPU tier (Google Colab, Kaggle Notebooks, or Lightning Studio) is recommended for vision, Transformer, and QLoRA fine-tuning.

---

## Quick Setup

Requires **Python 3.11+**.

```bash
# 1. Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# 2. Install the Week 1–2 core stack
pip install --upgrade pip
pip install numpy pandas matplotlib scikit-learn jupyterlab

# 3. Verify the setup
python -c "import numpy, pandas, sklearn; print('Stack OK')"
```

Heavier dependencies (`torch`, `transformers`, `peft`, `faiss-cpu`, `fastapi`, `mlflow`) are introduced per week as needed—see Appendix B in the handbook for the full toolchain.

---

## Repository Structure

```text
.
├── AI_Engineering_Course.pdf   # Full 12-week course handbook & rubrics
├── projects/
│   ├── p1-churn-prediction/
│   ├── p2-mnist-from-scratch/
│   ├── p3-waste-classifier/
│   ├── p4-text-classifier/
│   ├── p5-evaluated-rag/
│   ├── p6-lora-and-agent/
│   ├── p7-deployed-service/
│   └── p8-capstone/
└── README.md
```

---

## How to Use This Repo

1. Read the week's chapter in [`AI_Engineering_Course.pdf`](./AI_Engineering_Course.pdf) and complete the guided lab.
2. Build the project in its own folder (or dedicated repo) using the dataset and task list in the handbook.
3. Grade your work honestly against the **100-point rubric** at the end of each project brief—prioritizing baselines, error analysis, and evaluation harnesses.
