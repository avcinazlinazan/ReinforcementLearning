# 🔥 RAG + Reinforcement Learning (RL) for Enhanced Question Answering

This repository presents a hybrid **Retrieval-Augmented Generation (RAG)** system enhanced with **Reinforcement Learning (RL)** to improve factual accuracy, chunk selection, and final answer quality.  
The approach combines classical RAG pipelines with a lightweight RL agent that learns to optimize query rewriting, retrieval decisions, and generation strategies.

This project demonstrates measurable improvement over baseline RAG, validated with cosine-similarity–based reward metrics.

---

# 📌 Table of Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Flowchart Diagram](#flowchart-diagram)
- [Key Features](#key-features)
- [Models Used](#models-used)
- [Technical Approach](#technical-approach)
- [Evaluation Metrics](#evaluation-metrics)
- [Results](#results)
- [Reinforcement Learning Design](#reinforcement-learning-design)
- [Future Work](#future-work)
- [Repository Structure](#repository-structure)

---

# 🔍 Overview

Traditional RAG systems often:
- retrieve irrelevant or suboptimal chunks,
- misinterpret the query,
- or generate incomplete answers.

To solve this, we introduce an **RL-enhanced RAG agent** that:
- receives a reward based on similarity to ground truth,
- learns retrieval and rewriting strategies,
- and improves answer accuracy end-to-end.

The RL agent uses **cosine similarity between embedding vectors** as a reward signal, enabling continuous self-improvement without human labeling.

---

# 🏛 Architecture

Below is the system architecture of the RL-enhanced RAG pipeline:

               ┌────────────────────────────────┐
               │            USER QUERY           │
               └────────────────────────────────┘
                               │
                               ▼
   ┌────────────────────────────────────────────────────────┐
   │           RL AGENT (Query & Retrieval Policy)          │
   │ Actions: rewrite_query / select_chunk / regenerate / stop │
   └────────────────────────────────────────────────────────┘
                               │
                     rewritten or original query
                               │
                               ▼
         ┌───────────────────────────────────────────┐
         │           EMBEDDING MODEL (bge-m3)         │
         └───────────────────────────────────────────┘
                               │
                               ▼
         ┌───────────────────────────────────────────┐
         │       VECTOR SEARCH (Cosine Similarity)    │
         └───────────────────────────────────────────┘
                               │
                               ▼
         ┌───────────────────────────────────────────┐
         │         RETRIEVED RELEVANT CHUNKS         │
         └───────────────────────────────────────────┘
                               │
                               ▼
         ┌───────────────────────────────────────────┐
         │          GENERATION MODEL (Qwen / Gemma)    │
         └───────────────────────────────────────────┘
                               │
                               ▼
             final answer produced by LLM + RL policy

### Baseline vs RL Comparison

| Model | Similarity Score |
|-------|------------------|
| Simple RAG | **0.9281** |
| RL-Enhanced RAG | **0.9518** |

### 📌 Improvement: **+2.36%**

### 📌 Reward improvement during training:
- Baseline reward: **0.8360**
- RL best reward: **0.9518**

The RL agent successfully learned better strategies for:
- chunk selection  
- query refinement  
- answer generation  

---

# 🧬 Reinforcement Learning Design

### **State**
Contains:
- current query  
- retrieved chunks  
- last generated answer  
- current step count  

### **Actions**
- `rewrite_query`
- `select_chunk`
- `regenerate_answer`
- `stop`

### **Reward Function**
