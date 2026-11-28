<div align="center">

# 📰 Fake News Detection System

**An end-to-end Machine Learning and Natural Language Processing (NLP) web application built with Python, Scikit-Learn, and Streamlit that classifies news articles as Real or Fake with confidence scoring, key linguistic indicators, and suspicious pattern detection.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Web_App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Logistic_Regression-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-TF--IDF_Vectorizer-4B8BBE?style=for-the-badge)
![Pickle](https://img.shields.io/badge/Serialization-Pickle_(.pkl)-2E8B57?style=for-the-badge)

</div>

---

## Table of Contents
- [Problem Statement & Solution](#problem-statement--solution)
- [ML Pipeline & Architecture](#ml-pipeline--architecture)
- [Core Features](#core-features)
- [Tech Stack & File Formats](#tech-stack--file-formats)
- [Project Structure](#project-structure)
- [Local Setup & Installation](#local-setup--installation)
- [Model Evaluation Metrics](#model-evaluation-metrics)
- [Screenshots](#screenshots)
- [Future Improvements](#future-improvements)

---

## Problem Statement & Solution

### The Challenge
Misinformation and fabricated viral posts spread rapidly across social and digital platforms, making manual verification slow and unreliable. Users need an instant way to check article credibility and understand *why* a piece of text looks suspicious.

### The Solution
This system combines **TF-IDF feature extraction** with a trained **Logistic Regression** classifier served through an interactive **Streamlit** interface. Beyond a binary Real/Fake label, it surfaces prediction confidence, extracts high-weight trigger keywords (**Key Indicators**), and flags suspicious phrasing patterns in real time.

---

## ML Pipeline & Architecture

```mermaid
flowchart LR
    Input([📰 User Pastes News Article]) --> Clean[🧹 NLP Text Preprocessing\nCleaning • Normalization • Tokenization]
    Clean --> TFIDF[🔢 TF-IDF Vectorizer\nLoaded via Pickle .pkl]
    TFIDF --> Model[🤖 Logistic Regression Model\nLoaded via Pickle .pkl]
    Model --> Output{Prediction & Analysis}
    Output --> Label[✅ Real / ❌ Fake + Confidence %]
    Output --> Keywords[🔍 Top Key Indicators Extraction]
    Output --> Alert[⚠️ Suspicious Pattern Detection]
