![header](https://capsule-render.vercel.app/api?type=waving&height=250&color=0:C8B6FF,50:B8C0FF,100:BBD0FF&text=Welcome%20to%20Mina%27s%20GitHub&fontSize=50&fontAlignY=43&textBg=false&fontColor=4B1D78)

**한국어** | [English](https://github.com/MinaSeoul/MinaSeoul/blob/main/README.en.md)

# 일상의 문제를 AI로 풉니다

장학금 찾기, 병원 안내문 이해, 식물 관리, 소비 습관, 수학 공부처럼 일상에서 어려움을 겪는 일을 돕는 AI 서비스를 만들어 왔습니다.<br>
AI가 답만 알려 주는 데 그치지 않고, 사용자가 그 이유를 이해하고 스스로 결정할 수 있게 하는 데 관심이 있습니다.

## 핵심 키워드
![HCAI](https://img.shields.io/badge/Human--Centered_AI-HCAI-C8B6FF?style=for-the-badge)
![XAI](https://img.shields.io/badge/Explainable_AI-XAI-D7C6FF?style=for-the-badge)
![Visual RAG](https://img.shields.io/badge/Multimodal_AI-Visual_RAG-B8C0FF?style=for-the-badge)
![Mobile and Web App Development](https://img.shields.io/badge/App_Development-Mobile_%26_Web-E7C6FF?style=for-the-badge)
![Evaluation](https://img.shields.io/badge/Data_Analysis-Evaluation-BBD0FF?style=for-the-badge)

---
## 🏆 수상

- **최우수상** · AI·빅데이터 기반 소상공인 매출 증대 프로젝트<br>
  서울AI재단 · 2026.10.29 | **팀장 (4인)**
  - 팀원들과 매출·정산·리뷰 데이터를 수집·분석해 문제를 정의하고 개선 전략 수립
  - 점주와의 소통을 맡아 개선안을 협의하고, 현장 방문부터 실행까지 일정 조율
- **우수상** · 2026 SMWU EDU EXPO 자기주도진로설계프로젝트 성과발표회<br>
  숙명여자대학교 인재개발팀·대학혁신단 주최 · 2026.11.25 | 4인 팀
  - [SaveMate](https://github.com/rosy-n/SaveMate-Finance-Analytics) 서비스를 기획하고 소비 리포트와 AI 분석 카드 개발

---
## 주요 프로젝트

### 🎓 [SSA](https://github.com/MinaSeoul/snow-scholarship-assistant) | 학생과 장학팀을 잇는 통합 장학 AI 플랫폼

**팀장 (4인)** · 2026.10 ~ 2026.12 · 2026 SNOWCHAT AI 서비스 경진대회 출품작

- **담당:** 장학 상담 챗봇 설계·개발, 지원서 소재 찾기 챗봇 구현, UI/UX
- **사용자 조사:** 재학생 47명의 설문 데이터를 EDA로 분석해 장학금 탐색의 어려움과 필요한 기능 도출
- **설계:** 자격 판정은 서버 코드가 하고, 챗봇은 판정 결과와 공고 원문 근거를 설명
- **결과:** 질문 분류와 Agent 3개 구조로 개선해, 개발에 쓰지 않은 질문 24개로 평가한 결과 '좋음' 답변 14건 → **17건**
- **비용:** 같은 질문 11개로 모델 구성을 비교해, 모두 답변하면서도 크레딧 사용량을 229.9 → **75.1**로 절감

### 🏥 [병원채비](https://github.com/MinaSeoul/hospital-chaebi) | 고령 환자를 위한 병원 안내문 분석·일정 관리 앱

**팀장 (5인)** · 2026.11 ~ 2026.12

- **담당:** Azure OpenAI 기반 안내문 해석 API, 모바일 UI/UX, 사용성 테스트
- **설계:** AI가 인용한 원문 근거를 서버가 다시 대조하고, 근거가 없는 값은 '확인 필요'로 표시
- **팀 결과:** 가상 안내문 30건에서 날짜·예약 시각 누락이 이미지 단독 입력 11건 → **0건**
- **사용성 테스트:** 참여자 10명(평균 만 56세) 전원이 일정 저장과 공유를 도움 없이 완료

### 🌱 [LeafLog](https://github.com/rosy-n/LeafLog-AI-Plant-Care) | 초보 식집사를 위한 AI 기반 반려식물 관리 앱

졸업 프로젝트 (3인) · 2026.03 ~ 2026.10

- **담당:** 사진 기반 병해충 상담(Visual RAG), 8가지 성격의 식물 캐릭터 대화
- **설계:** CLIP과 Qdrant로 이미지 3,215장에서 유사 사례를 찾고, 답변에 쓴 사례를 화면에 함께 표시
- **최적화:** RTX 3060 12GB 한 장에서 양자화한 Qwen 모델 하나로 상담과 대화를 모두 구동

### 💵 [SaveMate](https://github.com/rosy-n/SaveMate-Finance-Analytics) | 감정 기반 소비 성찰 앱

🏆 우수상 · 4인 팀 · 2025.08 ~ 2026.11

- **담당:** 서비스 기획, 소비 리포트 시각화, AI 분석 카드 개발
- **설계:** 계산은 서버 코드, 해석은 Gemini로 역할을 나눠, 정확한 수치를 근거로 후회하는 소비 패턴과 다음 달 실천 방법을 제안
- **검증:** 소비 성향이 다른 페르소나 4명의 합성 거래 1,012건으로 개인화 결과 비교

### 📐 [Solvio](https://github.com/MinaSeoul/genui-math) | 막힌 곳부터 풀어 주는 수학 도우미

개인 프로젝트 · 2026.03 ~ 2026.06

- **배경:** 고등학생 수학 과외 경험을 바탕으로, 풀이를 보여 주기 전에 막힌 지점부터 질문
- **구현:** Claude가 문제를 분류해 구조화된 데이터를 만들면, 앱이 단계별 수식·그래프·색칠 체험으로 표시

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
## 연구 경험

**숙명여자대학교 SM-HCAI Lab** · 학부연구생 · 2026.03 ~ 2026.07

- HCI 이론과 AI 에이전트 설계 학습, 체계적 문헌 고찰 수행
- LangChain·LangGraph 기반 AI 에이전트 스터디 진행

**졸업논문** · 2026.10<br>
노지은 · 정소윤 · 최미나, 「LeafLog: 초보 식집사를 위한 AI 기반 반려식물 관리 애플리케이션」, 숙명여자대학교 인공지능공학부

## 자격증

SQLD (2025.03) · ADsP (2025.08)

---
## Contact
[![Contact Me](https://img.shields.io/badge/Contact_Me-B8C0FF?style=for-the-badge&logo=gmail&logoColor=4B1D78)](mailto:choi.mina223@gmail.com)
