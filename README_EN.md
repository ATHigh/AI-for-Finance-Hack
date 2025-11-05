# 🤖 AI for Finance Hack 2025 — LLM-based Financial Assistant

This repository contains a solution developed for **AI for Finance Hack 2025**, focused on generating accurate answers to financial questions using **LLM + knowledge retrieval**.

## 🎯 Goal
Build an assistant that answers banking-related questions (deposits, loans, commissions, investments, insurance) using knowledge from the provided dataset.

## ⚙️ Technology Stack
- Python 3.12+
- LLM (API access)
- Retrieval-Augmented Generation (RAG)
- Markdown preprocessing

## 🏗️ Functionality
- Processes knowledge base articles (`train_data.csv`)
- Retrieves relevant context for each query
- Uses an LLM API for controlled generation
- Evaluates and selects the best response
- Saves final results to CSV

## 📦 Data Included
- `train_data.csv` — 350 financial articles (Markdown format)
- `questions.csv` — questions to answer
- `baseline.py` — starter implementation
- `requirements.txt` — dependency list

## ✅ Output
The solution produces:
1) A working LLM-powered assistant  
2) A CSV file containing generated answers for all requested questions

## 🔒 Execution Environment
The solution is executed on:
- Intel Cascade Lake, 16 vCPU
- 32 GB RAM
- 200 GB HDD storage

## ▶️ Run
```bash
pip install -r requirements.txt
python baseline.py
