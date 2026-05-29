# Vertex AI Gen AI Evaluation Workshop

## Build With AI | GDG Monastir

[![Presentation](https://img.shields.io/badge/Presentation-Canva-blue)](https://canva.link/e31ic9s3nzye9vg)

---

## Workshop Overview

This workshop provides a hands-on introduction to evaluating LLM Agents and RAG Pipelines using Google Cloud's Vertex AI Evaluation Service. Attendees learn how to move beyond "vibe checks" and implement systematic, data-driven evaluation strategies for production AI systems.

---

## What You'll Learn

### Part 1 — LLM Agent Evaluation

- **Pointwise Evaluation:** Score individual agent responses on coherence, fluency, and safety (1–5 scale)
- **Pairwise Evaluation:** Compare two agents head-to-head (baseline vs candidate)
- **Custom Metrics:** Define domain-specific rubrics (e.g., scientific accuracy for Q&A agents)

### Part 2 — RAG Pipeline Evaluation

- **Reference-Free Metrics:** Evaluate groundedness, relevance, and helpfulness without ground truth
- **Reference-Based Metrics:** Compare against golden answers using ROUGE, BLEU, and exact_match
- **Visualization:** Radar and bar charts for multi-metric model comparison

---

## Prerequisites

- A Google Cloud Platform project with billing enabled
- Vertex AI API enabled on your project
- Basic familiarity with Python and Jupyter notebooks

---

## Quick Start

### 1. Clone this repository

```bash
git clone https://github.com/yourusername/vertex-ai-evaluation-workshop.git
cd vertex-ai-evaluation-workshop
```

### 2. Set up GCP credentials

Create a service account with:

- `roles/aiplatform.user`
- `roles/aiplatform.evaluator`

Download the JSON key and set:

```bash
export GOOGLE_APPLICATION_CREDENTIALS="path/to/your/key.json"
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Open the notebook

```bash
jupyter notebook vertex_ai_evaluation_workshop.ipynb
```

Run cells sequentially — the notebook includes all setup instructions and evaluation examples.

---

## Repository Contents

| File | Description |
|------|-------------|
| `vertex_ai_evaluation_workshop.ipynb` | Complete workshop notebook with evaluation examples |
| `requirements.txt` | Python dependencies (`google-cloud-aiplatform>=1.112.0`) |
| `presentation.pdf` | Workshop slides (also available online) |

---

# Important Notice: Vertex AI SDK Deprecation

The Vertex AI SDK is currently being deprecated and will be removed on **June 24, 2026**.


---

## What This Means

- The `VertexAI` class and its dependencies will no longer be available after June 24, 2026
- New Gemini features are being released exclusively through the Google Gen AI SDK

---

## Migration Path

Users of this workshop should migrate their evaluation pipelines to the Google Gen AI SDK before the June 2026 deadline.

### Migration Resources

- Official Migration Guide
- Google Gen AI SDK Documentation

>  **Note:** While the core Vertex AI SDK is being deprecated, Vertex AI Evaluation features are being integrated into the unified Gemini Enterprise Agent Platform announced at Cloud Next 2026. The evaluation concepts covered in this workshop remain relevant for production AI quality management.

---

## License

This workshop content is provided for educational purposes under the Apache 2.0 license.

---

GDG Monastir Build With AI 
