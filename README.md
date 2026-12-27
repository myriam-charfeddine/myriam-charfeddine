<div align="center">

# Myriam Charfeddine
### AI Engineer · Computer Vision & Generative AI

*Building real-time video analytics systems and LLM-powered applications, from research prototype to production.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/myriam-charfeddine-988876226)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:myriam.charfeddine@gmail.com)
[![Location](https://img.shields.io/badge/Based_in-Tunis,_Tunisia-2ea44f?style=for-the-badge&logo=googlemaps&logoColor=white)](#)

</div>

---

## 👋 About Me

AI Engineer specializing in **Computer Vision** and **Generative AI**, with hands-on experience building and deploying end-to-end AI solutions.

- 🎥 **Computer Vision:** video analytics with object detection, multi-object tracking and re-identification
- 🤖 **Generative AI:** LLM applications using RAG, fine-tuning (LoRA) and multi-agent architectures
- ⚙️ **Engineering:** scalable pipelines with Python, PyTorch and Hugging Face, exposed through APIs and containerized with Docker

**Languages:** English (bilingual) · French (bilingual) · Arabic (native) · German (beginner)

---

## 🧰 Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

| Domain | Skills |
|---|---|
| **Computer Vision** | Object Detection (D-FINE) · Multi-Object Tracking (Norfair) · Re-Identification (Torchreid) · Video Action Recognition (V-JEPA) · Image Processing (OpenCV) |
| **Generative AI** | LLMs · RAG · Prompt Engineering · Multi-Agent Systems · Knowledge Distillation |
| **Deep Learning** | PyTorch · Hugging Face Transformers · PEFT/LoRA Fine-Tuning · Unsloth · ASR (Wav2Vec, Whisper) |
| **Vector Search & Data** | FAISS · Qdrant · SentenceTransformers · Label Studio |
| **Backend & DevOps** | FastAPI · Flask · Docker · Git/GitHub |

---

## 💼 Professional Experience

### Perf Analysis Consulting — AI Engineer
📍 Tunis, Tunisia · 🗓️ Jul 2025 – Jun 2026

> 🔒 *Projects delivered for a client. Source code is confidential and not publicly available; demos and architecture overviews are shown instead.*

<br>

### ⚽ AI-Powered Soccer Video Analytics System

A real-time computer vision system for soccer analysis: player detection, tracking and automatic team classification.

<!-- 🎬 DEMO: see "How to add your media" at the bottom of this file -->
<!-- Option A (best): GIF preview, autoplays in the README -->
<!-- ![Soccer analytics demo](assets/soccer-demo.gif) -->
<!-- Option B: drag & drop your .mp4 into the GitHub editor and paste the generated link on its own line -->
<p align="center">
  <img
    alt="tracking" src="https://github.com/user-attachments/assets/e4a85797-4b1b-496e-ae26-7b69bbe3a9c0"
    width="750"
  />
</p>

#### 🎯 Business Problem
Match analysis relies on tagging and following every player through hours of footage, which is slow, manual and hard to scale. Analysts need **reliable player positions, identities and team assignments** extracted automatically, even in crowded scenes where players constantly occlude each other.
 
#### 💡 Solution
A real-time computer vision system that detects players, tracks them across frames, assigns them to teams automatically and recognizes game actions, all exposed through an API so it plugs into the client's analysis workflow.
 
#### 🏗️ Architecture
 
```mermaid
flowchart LR
    A[Video Input] --> B[D-FINE<br/>Player Detection]
    B --> C[Norfair Tracker<br/>+ ReID]
    C --> D[Jersey Embeddings<br/>+ K-Means]
    D --> E[Human-in-the-loop<br/>Corrections]
    E --> F[FastAPI]
    C --> G[V-JEPA<br/>Action Recognition]
    G --> F
```
 
**Key design decisions**
- **D-FINE for detection:** accurate localization of players in dense scenes.
- **Norfair + ReID for tracking:** appearance embeddings keep identities stable through occlusions, where motion-only tracking fails.
- **K-Means on jersey embeddings:** team classification without labeling jerseys for every match.
- **Human-in-the-loop corrections:** analysts can fix edge cases, keeping the output trustworthy.
- **End-to-end optimization:** profiled and tuned the full pipeline for faster inference.
 
#### 📈 Measured Results
 
| Metric | Result |
|---|---|
| Detection quality (D-FINE) | **mAP 0.70** |
| Inference time | **−25%** after pipeline optimization |
| Action recognition (V-JEPA prototype) | **85% accuracy** |
| Delivery | Served via **FastAPI** endpoints |
 
**Highlights**
- Architected an end-to-end pipeline integrating **player detection, tracking and team classification**
- Detection with **D-FINE (mAP 0.70)**, tracking with **Norfair + ReID** for high-occlusion scenarios
- **Team classification** with K-Means on jersey embeddings, plus a **human-in-the-loop** correction workflow
- Optimized the full pipeline, cutting **inference time by 25%**
- Exposed through **FastAPI** endpoints; prototyped **action recognition with V-JEPA (85% accuracy)**

**Tools:** `Python` `PyTorch` `OpenCV` `Norfair` `Torchreid` `V-JEPA2` `SoccerNet` `D-FINE` `FastAPI` `Git` `Docker`

<br>

### ⚖️ Legal AI System: LLM Fine-Tuning & Multi-Agent RAG Pipeline
 
<!-- 🖼️ Optional: add a screenshot or short GIF of the system here -->
 
#### 🎯 Business Problem
Legal work means searching and reasoning over very large document collections, where **precision matters and hallucinations are unacceptable**. General-purpose LLMs lack legal specialization, and downstream systems need **strictly structured outputs** that don't break on malformed responses.
 
#### 💡 Solution
A domain-specialized legal assistant: a fine-tuned LLM trained on distilled legal data, grounded by retrieval over the legal corpus and orchestrated by independent agents, with validated structured output.
 
#### 🏗️ Architecture
 
```mermaid
flowchart LR
    A[Gemini<br/>Synthetic Legal Data] --> B[LoRA Fine-Tuning<br/>Qwen2.5 + Unsloth]
    B --> C[Fine-Tuned Legal LLM]
    Q[User Query] --> R[LangGraph<br/>Multi-Agent Orchestrator]
    R --> S[FAISS<br/>Semantic Retrieval]
    S --> C
    C --> V[Pydantic Validation<br/>+ JSON Repair]
    V --> O[Structured Answer]
```
 
**Key design decisions**
- **Knowledge distillation with Gemini:** generates a legal training dataset without manual annotation.
- **LoRA (PEFT) via Unsloth:** efficient fine-tuning of Qwen2.5-Instruct on limited compute.
- **Pydantic validation + JSON repair:** responses are checked against a schema and repaired when needed.
- **FAISS retrieval:** answers are grounded in the document corpus.
- **LangGraph multi-agent design:** each reasoning component can be scaled and tested independently.
 
#### 📈 Measured Results
 
| Metric | Result |
|---|---|
| Malformed / invalid structured responses | **Near-zero** with schema validation and JSON repair |
| Retrieval scope | Semantic search across **large legal document corpora** (FAISS) |
| Modularity | Each agent independently scalable and testable |
 
<!-- Add if measured: training dataset size, retrieval hit rate / recall@k, answer accuracy vs. the base model, latency per query, malformed-output rate before vs. after validation -->
 
**Tools:** `Python` `Hugging Face` `Unsloth` `LoRA` `Qwen` `Gemini API` `FAISS` `LangChain` `LangGraph`

---

### Think Tank Business Solutions — End-of-Studies Internship
📍 Tunis, Tunisia · 🗓️ Feb 2024 – Sep 2024
 
### 🎙️ Speech Recognition for Ticket Management (English & Tunisian Dialect)
 
<table>
  <tr>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/3d86d75a-42ba-4527-83e0-3d34494e6c69"
           alt="Audio recorder interface"
           width="100%" />
    </td>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/a361a40b-40f2-416d-8f2e-11a1ddfde1b6"
           alt="Real-time speech recognition and execution"
           width="100%" />
    </td>
  </tr>
</table>
 
#### 🎯 Business Problem
Creating and managing support tickets by typing is slow. Staff needed to **speak naturally, in English or Tunisian dialect**, and have tasks executed automatically. Tunisian dialect is a **low-resource language** with no off-the-shelf ASR suited to this domain, so the training data had to be collected first.
 
#### 💡 Solution
An end-to-end voice pipeline: a web platform to collect domain-specific audio-text data, fine-tuned ASR models for both languages, and real-time integration into the ticket management platform to transcribe speech and trigger task automation.
 
#### 🏗️ Architecture
 
```mermaid
flowchart LR
    A[Data Collection<br/>Web Platform] --> B[Audio-Text Datasets<br/>EN + Tunisian Dialect]
    B --> C[ASR Fine-Tuning<br/>Wav2Vec / Whisper]
    C --> D[Real-Time<br/>Transcription]
    D --> E[Language Model]
    E --> F[Automation Scripts]
    F --> G[Ticket Management<br/>Platform]
```
 
**Key design decisions**
- **Own data collection platform:** built to gather in-domain audio-text pairs where no public dataset fit.
- **Two languages, fine-tuned ASR:** optimized for ticket-management vocabulary in English and Tunisian dialect.
- **Real-time integration:** ASR, language model and automation scripts working together inside the ticket platform.
 
#### 📈 Measured Results
 
| Metric | Result |
|---|---|
| Languages supported | **English + Tunisian dialect** |
| Mode | **Real-time** transcription and task automation |
| Data | Custom audio-text dataset collected through a dedicated web platform |
 
**Tools:** `Python` `Flask` `PyTorch` `Wav2Vec` `Whisper` `Transformers` `Selenium` `Hugging Face` `React` `Docker`
 
---

## 🚀 Personal Projects
 
### 🧴 Multi-Agent Fragrance Intelligence System
 
[![Code](https://img.shields.io/badge/Code-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/myriam-charfeddine/perfume-assistant)
 
https://github.com/user-attachments/assets/58f907b7-ea09-4260-a212-8c89ffd94a09
 
#### 🎯 Business Problem
Choosing a fragrance, or combining several (layering), is overwhelming: thousands of references, subjective tastes and expert-only knowledge. Generic chatbots **invent perfumes that don't exist** and ignore the user's preferences. A useful assistant must recommend **only from a real catalog** and adapt to each user.
 
#### 💡 Solution
A conversational assistant where specialized agents handle each type of request, grounded in a real perfume catalog and a knowledge base, and personalized by a user profile that evolves during the conversation.
 
#### 🏗️ Architecture
 
```mermaid
flowchart LR
    U[User<br/>Gradio Chat] --> R[LangGraph Router<br/>Intent Detection]
    R --> A1[Recommendation Agent]
    R --> A2[Layering Agent]
    R --> A3[Knowledge Agent]
    A1 --> C[(Qdrant<br/>Perfume Catalog<br/>Filtered Vector Search)]
    A2 --> C
    A3 --> K[(Qdrant<br/>Knowledge Base<br/>Semantic Search)]
    R --> P[User Profile<br/>Dynamic Updates]
```
 
**Key design decisions**
- **Intent-based routing (LangGraph):** each request goes to the agent specialized for it, with persona-driven answers.
- **Hybrid RAG:** semantic search for knowledge questions, **filter-augmented vector search** (e.g. by attributes) for catalog queries.
- **Dynamic user profile:** preferences are updated as the conversation goes, so recommendations get more personal.
- **Local and hosted LLMs:** built with Groq and Ollama.
 
#### 📈 Measured Results
 
| Metric | Result |
|---|---|
| Specialized agents | **3** (recommendation, layering, knowledge) |
| Retrieval modes | **2** (semantic KB search + filtered catalog search) |
| Personalization | Profile updated dynamically during the chat |
 
**Tools:** `Python` `LangGraph` `LangChain` `Groq` `Ollama` `Gradio` `Qdrant` `SentenceTransformers`
 
---

## 🎓 Education

| Degree | Institution | Period |
|---|---|---|
| **Engineer Degree in Data Science** | Faculty of Sciences of Tunis (FST) | Sep 2021 – Sep 2024 |
| **Integrated Preparatory Degree** | Faculty of Sciences of Tunis (FST) | Sep 2019 – Jun 2021 |

---

## 🏅 Certifications

| Certification | Issuer | Verification |
|---|---|---|
| **Oracle Cloud Infrastructure 2025 Certified Generative AI Professional** | Oracle | [✅ Verify online](https://catalog-education.oracle.com/ords/certview/sharebadge?id=9A0ED15F5DF7EDF0A432E8FCB7793FBB9120204F529227C516A8A5E09AF75179) |
| **Oracle Cloud Infrastructure 2025 Certified AI Foundations Associate** | Oracle | [✅ Verify online](https://catalog-education.oracle.com/ords/certview/sharebadge?id=55727A870611419824166774E915FB81A89C02062FAC813A27ACFD084BFF9563) |

<!-- Optional: show badge images next to the links
<img src="certificates/oci-generative-ai-badge.png" width="140" alt="OCI Generative AI Professional"/>
<img src="certificates/oci-ai-foundations-badge.png" width="140" alt="OCI AI Foundations Associate"/>
-->

---

## 📫 Let's Connect

I'm open to opportunities and collaborations in **Computer Vision** and **Generative AI**.

- 💼 [LinkedIn](https://www.linkedin.com/in/myriam-charfeddine-988876226)
- 📧 [myriam.charfeddine@gmail.com](mailto:myriam.charfeddine@gmail.com)

<div align="center">

</div>

<!--
═══════════════════════════════════════════════════════════
 HOW TO ADD YOUR MEDIA (delete this block when finished)
═══════════════════════════════════════════════════════════

 VIDEOS
 1. Easiest: edit the README on github.com, drag & drop your .mp4 (under 10 MB)
    into the editor. GitHub generates a link that renders as an inline player.
    Paste it on its own line under the project.
 2. Best for previews: convert a 10-20 s clip to a GIF and store it in /assets:
      ![Demo](assets/demo.gif)
 3. Long videos: upload to YouTube (unlisted) and use a clickable thumbnail:
      [![Watch the demo](assets/thumbnail.png)](https://youtu.be/XXXX)

 CERTIFICATES
 - Has an online link  -> use the link (verifiable = most credible).
 - PDF only            -> put the PDF in /certificates and link to it.

 SUGGESTED REPO STRUCTURE (repo name must equal your GitHub username)
   YOUR_USERNAME/
   ├── README.md
   ├── assets/        (gifs, screenshots, thumbnails)
   └── certificates/  (PDF proofs)
-->
