![header](https://capsule-render.vercel.app/api?type=waving&height=250&color=0:C8B6FF,50:B8C0FF,100:BBD0FF&text=Welcome%20to%20Mina%27s%20GitHub&fontSize=50&fontAlignY=43&textBg=false&fontColor=4B1D78)

[한국어](https://github.com/MinaSeoul/MinaSeoul/blob/main/README.md) | **English**

# Solving Everyday Problems with AI

I build AI services that help with everyday challenges: finding scholarships, understanding hospital notices, caring for plants, reflecting on spending, and learning math.<br>
I want AI to go beyond giving answers, so that people can understand the reasoning and decide for themselves.

## At a Glance
![HCAI](https://img.shields.io/badge/Human--Centered_AI-HCAI-C8B6FF?style=for-the-badge)
![XAI](https://img.shields.io/badge/Explainable_AI-XAI-D7C6FF?style=for-the-badge)
![Visual RAG](https://img.shields.io/badge/Multimodal_AI-Visual_RAG-B8C0FF?style=for-the-badge)
![Mobile and Web App Development](https://img.shields.io/badge/App_Development-Mobile_%26_Web-E7C6FF?style=for-the-badge)
![Evaluation](https://img.shields.io/badge/Data_Analysis-Evaluation-BBD0FF?style=for-the-badge)

---
## 🏆 Awards

- **Top Excellence Award (최우수상)** · AI & Big Data Sales Growth Project for Small Businesses<br>
  Seoul AI Foundation · Oct 29, 2026 | **Team lead (4)**
  - Collected and analyzed sales, settlement, and review data with the team to define the key problems and plan improvements
  - Led communication with the store owner, from agreeing on changes to scheduling site visits and rollout
- **Excellence Award (우수상)** · 2026 SMWU EDU EXPO, Self-Directed Career Design Project Showcase (자기주도진로설계프로젝트 성과발표회)<br>
  Hosted by the Talent Development Team and University Innovation Office, Sookmyung Women's University · Nov 25, 2026 | Team of 4
  - Planned the [SaveMate](https://github.com/rosy-n/SaveMate-Finance-Analytics) service and built its spending report and AI insight cards

---
## Featured Projects

### 🎓 [SSA](https://github.com/MinaSeoul/snow-scholarship-assistant) | Scholarship AI Platform Connecting Students and the Scholarship Office

**Team lead (4)** · Oct 2026 – Dec 2026 · Entry for the 2026 SNOWCHAT AI Service Competition

- **Role:** Designed and built the scholarship Q&A chatbot, built the essay idea-finding chatbot, and worked on UI/UX
- **User research:** Ran EDA on survey data from 47 students to identify what makes finding scholarships hard and which features they need
- **Design:** Server code decides eligibility, and the chatbot explains the result with evidence from the original notice
- **Result:** Question routing across three agents raised "good" answers from 14 to **17** on 24 questions not used during development
- **Cost:** Compared model setups on the same 11 questions, cutting credit usage from 229.9 to **75.1** while still answering all of them

### 🏥 [병원채비 (Hospital Chaebi)](https://github.com/MinaSeoul/hospital-chaebi) | Hospital Notice Reader and Scheduler for Older Adults

**Team lead (5)** · Nov 2026 – Dec 2026

- **Role:** Notice interpretation API using Azure OpenAI, mobile UI/UX, and usability testing
- **Design:** The server checks the evidence cited by the AI against the original text and marks unsupported values as "needs checking"
- **Team result:** On 30 synthetic notices, missed dates and appointment times fell from 11 with image-only input to **0**
- **Usability test:** All 10 participants (average age 56) saved and shared a schedule without help

### 🌱 [LeafLog](https://github.com/rosy-n/LeafLog-AI-Plant-Care) | AI Companion Plant Care App for Beginner Plant Owners

Graduation project (team of 3) · Mar 2026 – Oct 2026

- **Role:** Photo-based pest and disease consultation (Visual RAG) and chat with plant characters in eight personalities
- **Design:** CLIP and Qdrant find similar cases among 3,215 images, and the cases used in the answer are shown on screen
- **Optimization:** Ran both consultation and chat with one quantized Qwen model on a single RTX 3060 12GB

### 💵 [SaveMate](https://github.com/rosy-n/SaveMate-Finance-Analytics) | Emotion-Based Spending Reflection App

🏆 Excellence Award · Team of 4 · Aug 2025 – Nov 2026

- **Role:** Service planning, spending report visualizations, and AI insight cards
- **Design:** Server code handles the calculations and Gemini the interpretation, using accurate figures to point out regretted spending patterns and suggest actions for the next month
- **Evaluation:** Compared personalized results using 1,012 synthetic transactions from four personas with different spending habits

### 📐 [Solvio](https://github.com/MinaSeoul/genui-math) | Math Tutor That Starts Where You're Stuck

Solo project · Mar 2026 – Jun 2026

- **Background:** Drawing on my experience tutoring high school math, it asks where a student is stuck before showing a solution
- **Implementation:** Claude classifies each problem and returns structured data, which the app turns into step-by-step math, graphs, and a coloring activity

---

## Tech Stack

### AI
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=for-the-badge&logo=claude&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-0078D4?style=for-the-badge)
![Qwen](https://img.shields.io/badge/Qwen-615CED?style=for-the-badge&logo=qwen&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)

### Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

### Frontend
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css&logoColor=white)

### Backend & Cloud
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)

### Tools
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---
## Research Experience

**SM-HCAI Lab, Sookmyung Women's University** · Undergraduate Researcher · Mar 2026 – Jul 2026

- Studied HCI theory and AI agent design, and conducted systematic literature reviews
- Took part in a study group on AI agents built with LangChain and LangGraph

**Undergraduate Thesis** · Oct 2026<br>
노지은 · 정소윤 · 최미나, "LeafLog: 초보 식집사를 위한 AI 기반 반려식물 관리 애플리케이션" (LeafLog: An AI-Based Companion Plant Care Application for Beginner Plant Owners), Division of AI Engineering, Sookmyung Women's University

## Certifications

SQLD (Mar 2025) · ADsP (Aug 2025)

---
## Contact Me
[![Contact Me](https://img.shields.io/badge/Contact_Me-B8C0FF?style=for-the-badge&logo=gmail&logoColor=4B1D78)](mailto:choi.mina223@gmail.com)
