---
permalink: /
title: "About"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I work on multilingual language models. My research asks which languages are worth training on when data is scarce in the language we want a model to use. Before joining UCL, I worked on language model training and multimodal systems at HTX in Singapore. I’m interested in machine learning engineering roles where I can build and evaluate NLP systems.

## Research

### Typological Proximity Over Script Overlap: Cross-Lingual Transfer in Continual Pre-Training of Multilingual Large Language Models {#typological-proximity-over-script-overlap}

_Co-first author · Submitted to ARR in October 2026. Decision pending._

Hindi and Urdu are closely related but use different scripts. Persian and Urdu share many written characters. Which relationship matters more when adapting a language model to Urdu? We continued pretraining Mistral NeMo 12B on over two billion tokens across source languages. We then fine-tuned and evaluated the models in Urdu, and also studied Persian as a target language.

### QMAVIS: Long Video-Audio Understanding using Fusion of Large Multimodal Models {#qmavis}

_Co-author · FUSION 2025_

The system combines visual, audio, and speech signals to understand long videos. [Read the paper on arXiv](https://arxiv.org/abs/2601.06573).

## Experience

### AI Engineer Intern · HTX (Home Team Science and Technology Agency), Singapore

Q Team · January–September 2025 and January–July 2026 (part-time in 2026)

- Worked on continued pretraining, supervised fine-tuning, and direct preference optimization for Mistral models. Used PyTorch FSDP and LoRA to train on NVIDIA H100 clusters,

- Built synthetic data generation and curation pipelines on AWS SageMaker for supervised fine-tuning.

- Led and co-authored research papers on topics relating to Multilingual LLMs and VLMs.

### Undergraduate Researcher · NTU Cyber Security Research Center (CYSREN)

Final-year project · September 2025–May 2026

I built a multi-agent application that turns stakeholder conversations into software requirements specifications. It used FastAPI, React, LangGraph, LangChain, PostgreSQL, and Firebase, with human review built into the workflow for refining requirements.

I evaluated the generated specifications against a human-written baseline across five dimensions using an LLM as the evaluator. The generated specifications scored higher for completeness and traceability.

## Education

- **University College London.** MSc Machine Learning, September 2026–September 2027 (expected). Coursework includes supervised learning, probabilistic and unsupervised learning, machine vision, and Bayesian deep learning.
- **Nanyang Technological University, Singapore.** BEng (Honours) in Computer Engineering, specialising in Artificial Intelligence, August 2022–May 2026. Honours (Distinction), GPA 4.43/5.00. Coursework included machine learning, natural language processing, artificial intelligence, and intelligent agents.
- **Linköping University, Sweden.** Exchange semester, August 2024–January 2025.

## Technical skills

- **Programming.** Python, Java, C, C++, JavaScript
- **Machine learning.** PyTorch, TensorFlow, Hugging Face Transformers, OpenCV, PEFT/LoRA
- **Training infrastructure.** PyTorch FSDP, AWS SageMaker, Slurm, Weights & Biases, Docker
- **Applications and data.** LangGraph, LangChain, FastAPI, React, Flutter, PostgreSQL, SQLite, Firebase, Polars, pandas
- **Languages.** English (native), Chinese (fluent)

## Résumé {#resume}

{% assign resume_pdf = '/files/lee-jun-yang-resume.pdf' | relative_url %}

<p>
  <a href="{{ resume_pdf }}" target="_blank" rel="noopener">Open PDF</a>
  ·
  <a href="{{ resume_pdf }}" download="Lee-Jun-Yang-Resume.pdf">Download PDF</a>
</p>

<iframe class="resume-viewer" src="{{ resume_pdf }}" title="Lee Jun Yang’s résumé (PDF)" loading="lazy"></iframe>
