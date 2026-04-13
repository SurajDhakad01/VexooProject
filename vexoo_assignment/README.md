# Vexoo Labs – AI Engineer Assignment

## 🚀 Overview

This project implements:

* Document ingestion system using Sliding Window + Knowledge Pyramid
* GSM8K fine-tuning pipeline using HuggingFace Transformers

---

## 🧩 Part 1: Document Ingestion

* Sliding window chunking (1000 chars, 200 overlap)
* Knowledge Pyramid:

  * Raw Text
  * Summary (placeholder)
  * Category (rule-based)
  * Distilled Knowledge (keywords)
* Query retrieval using similarity matching

Run:

```bash
python part1_ingestion.py
```

---

## 🤖 Part 2: GSM8K Training

* Dataset: GSM8K (subset used due to compute limits)
* Model: DistilGPT2 (open alternative to LLaMA)
* Training: HuggingFace Trainer

Run:

```bash
python part2_training.py
```

---

## ⚙️ Setup

```bash
pip install -r requirements.txt
```

---

## 🧠 Key Design Decisions

* Modular architecture (separate components)
* Lightweight model due to hardware constraints
* Simulated summarization and labeling for flexibility

---

## 📌 Notes

* LLaMA model was replaced due to access restrictions
* Evaluation skipped due to notebook limitations
