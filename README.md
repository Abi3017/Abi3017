<div align="center">

<svg viewBox="0 0 1200 380" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice" width="100%">
  <defs>
    <linearGradient id="bgGradient" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" style="stop-color:#0f0c29;stop-opacity:1">
        <animate attributeName="stop-color" values="#0f0c29;#1a1140;#0f0c29" dur="8s" repeatCount="indefinite"/>
      </stop>
      <stop offset="50%" style="stop-color:#5b21b6;stop-opacity:0.8">
        <animate attributeName="stop-color" values="#5b21b6;#7c3aed;#5b21b6" dur="8s" repeatCount="indefinite"/>
      </stop>
      <stop offset="100%" style="stop-color:#1a1140;stop-opacity:1">
        <animate attributeName="stop-color" values="#1a1140;#0f0c29;#1a1140" dur="8s" repeatCount="indefinite"/>
      </stop>
    </linearGradient>
    <radialGradient id="particleGlow">
      <stop offset="0%" style="stop-color:#C4B5FD;stop-opacity:1"/>
      <stop offset="100%" style="stop-color:#8B5CF6;stop-opacity:0"/>
    </radialGradient>
    <filter id="textGlow">
      <feGaussianBlur stdDeviation="3" result="coloredBlur"/>
      <feMerge>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
    <filter id="strongGlow">
      <feGaussianBlur stdDeviation="4" result="coloredBlur"/>
      <feMerge>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
    <linearGradient id="textGradient" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" style="stop-color:#C4B5FD;stop-opacity:1"/>
      <stop offset="50%" style="stop-color:#DDD6FE;stop-opacity:1"/>
      <stop offset="100%" style="stop-color:#C4B5FD;stop-opacity:1">
        <animate attributeName="offset" values="100%;150%;100%" dur="4s" repeatCount="indefinite"/>
      </stop>
    </linearGradient>
  </defs>
  <rect width="1200" height="380" fill="url(#bgGradient)"/>
  <g id="particles" opacity="0.6">
    <circle cx="150" cy="80" r="3" fill="url(#particleGlow)">
      <animate attributeName="cx" values="150;180;150" dur="6s" repeatCount="indefinite"/>
      <animate attributeName="cy" values="80;120;80" dur="6s" repeatCount="indefinite"/>
      <animate attributeName="r" values="3;5;3" dur="6s" repeatCount="indefinite"/>
    </circle>
    <circle cx="1050" cy="300" r="2.5" fill="url(#particleGlow)">
      <animate attributeName="cx" values="1050;1020;1050" dur="7s" repeatCount="indefinite"/>
      <animate attributeName="cy" values="300;260;300" dur="7s" repeatCount="indefinite"/>
      <animate attributeName="r" values="2.5;4;2.5" dur="7s" repeatCount="indefinite"/>
    </circle>
    <circle cx="600" cy="50" r="2" fill="url(#particleGlow)">
      <animate attributeName="cx" values="600;630;600" dur="5s" repeatCount="indefinite"/>
      <animate attributeName="cy" values="50;100;50" dur="5s" repeatCount="indefinite"/>
      <animate attributeName="r" values="2;3.5;2" dur="5s" repeatCount="indefinite"/>
    </circle>
    <circle cx="300" cy="280" r="2.5" fill="url(#particleGlow)">
      <animate attributeName="cx" values="300;250;300" dur="8s" repeatCount="indefinite"/>
      <animate attributeName="cy" values="280;240;280" dur="8s" repeatCount="indefinite"/>
      <animate attributeName="r" values="2.5;4;2.5" dur="8s" repeatCount="indefinite"/>
    </circle>
    <circle cx="900" cy="100" r="2" fill="url(#particleGlow)">
      <animate attributeName="cx" values="900;950;900" dur="6.5s" repeatCount="indefinite"/>
      <animate attributeName="cy" values="100;150;100" dur="6.5s" repeatCount="indefinite"/>
      <animate attributeName="r" values="2;3;2" dur="6.5s" repeatCount="indefinite"/>
    </circle>
  </g>
  <g id="connections" stroke="url(#particleGlow)" stroke-width="0.5" opacity="0.3">
    <line x1="150" y1="80" x2="600" y2="50">
      <animate attributeName="stroke-opacity" values="0.1;0.3;0.1" dur="6s" repeatCount="indefinite"/>
    </line>
    <line x1="600" y1="50" x2="900" y2="100">
      <animate attributeName="stroke-opacity" values="0.1;0.3;0.1" dur="6s" repeatCount="indefinite"/>
    </line>
    <line x1="900" y1="100" x2="1050" y2="300">
      <animate attributeName="stroke-opacity" values="0.1;0.3;0.1" dur="6s" repeatCount="indefinite"/>
    </line>
  </g>
  <text x="600" y="130" font-family="'Courier New', monospace" font-size="68" font-weight="bold" text-anchor="middle" fill="url(#textGradient)" filter="url(#textGlow)" opacity="0">
    ABINAYA ELUMALAI
    <animate attributeName="opacity" values="0;1;1" dur="1.5s" fill="forwards"/>
  </text>
  <text x="600" y="185" font-family="'Courier New', monospace" font-size="16" text-anchor="middle" fill="#C4B5FD" filter="url(#strongGlow)" opacity="0" letter-spacing="1">
    AI Engineer • Full Stack Developer • ML Engineer • Data Analytics
    <animate attributeName="opacity" values="0;0.9;0.9" dur="2s" begin="0.3s" fill="forwards"/>
  </text>
  <line x1="200" y1="210" x2="200" y2="210" stroke="url(#textGradient)" stroke-width="3" opacity="0">
    <animate attributeName="x2" values="200;1000;1000" dur="1.5s" begin="0.8s" fill="forwards"/>
    <animate attributeName="opacity" values="0;1;0.6" dur="1.5s" begin="0.8s" fill="forwards"/>
  </line>
  <g id="dots" opacity="0" font-family="'Courier New', monospace" font-size="24" fill="#8B5CF6" filter="url(#textGlow)">
    <text x="1040" y="250" opacity="0">
      •
      <animate attributeName="opacity" values="0;1;0" dur="1.5s" repeatCount="indefinite"/>
    </text>
    <text x="1065" y="250" opacity="0">
      •
      <animate attributeName="opacity" values="0;1;0" dur="1.5s" begin="0.3s" repeatCount="indefinite"/>
    </text>
    <text x="1090" y="250" opacity="0">
      •
      <animate attributeName="opacity" values="0;1;0" dur="1.5s" begin="0.6s" repeatCount="indefinite"/>
    </text>
    <animate attributeName="opacity" values="0;1;1" dur="2.5s" begin="1s" fill="forwards"/>
  </g>
  <g stroke="#8B5CF6" stroke-width="2" fill="none" opacity="0">
    <line x1="20" y1="20" x2="60" y2="20"/>
    <line x1="20" y1="20" x2="20" y2="60"/>
    <line x1="1180" y1="20" x2="1140" y2="20"/>
    <line x1="1180" y1="20" x2="1180" y2="60"/>
    <line x1="20" y1="360" x2="60" y2="360"/>
    <line x1="20" y1="360" x2="20" y2="320"/>
    <line x1="1180" y1="360" x2="1140" y2="360"/>
    <line x1="1180" y1="360" x2="1180" y2="320"/>
    <animate attributeName="opacity" values="0;0.5;0.5" dur="2s" begin="1.2s" fill="forwards"/>
  </g>
</svg>

<br/>

<a href="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&duration=3000&pause=1000&color=C4B5FD&center=true&vCenter=true&width=900&lines=Turning+Raw+Data+Into+Actionable+Insights;Building+CareerAI+-+AI+Job+Automation+Platform;Machine+Learning+%7C+Generative+AI+%7C+Data+Analytics;Exploring+the+Intersection+of+AI+%26+Real-World+Impact" alt="Typing SVG"/>

<br/><br/>

<img src="https://img.shields.io/badge/📍_CHENNAI,_INDIA-0f0c29?style=for-the-badge&labelColor=5b21b6&color=0f0c29"/>
<img src="https://img.shields.io/badge/🎓_B.E._COMPUTER_SCIENCE_ENGINEERING-0f0c29?style=for-the-badge&labelColor=5b21b6&color=0f0c29"/>
<img src="https://img.shields.io/badge/💼_OPEN_TO_WORK-0f0c29?style=for-the-badge&labelColor=10B981&color=0f0c29"/>

<br/><br/>

<a href="https://linkedin.com/in/abinaya-elumalai-a0b3b81b5/"><img src="https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:abinayae380@gmail.com"><img src="https://img.shields.io/badge/GMAIL-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://github.com/Abi3017"><img src="https://img.shields.io/badge/PORTFOLIO-000000?style=for-the-badge&logo=vercel&logoColor=white"/></a>
<a href="https://github.com/Abi3017"><img src="https://img.shields.io/badge/RESUME-5b21b6?style=for-the-badge&logo=readdotcv&logoColor=white"/></a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=Abi3017&label=PROFILE+VIEWS&color=5b21b6&style=for-the-badge"/>
<img src="https://img.shields.io/github/followers/Abi3017?label=FOLLOWERS&style=for-the-badge&color=5b21b6&labelColor=0f0c29"/>
<img src="https://img.shields.io/github/stars/Abi3017?label=STARS&style=for-the-badge&color=5b21b6&labelColor=0f0c29"/>

</div>

---

## 🪐 Profile Summary

<table width="100%">
<tr>
<td width="60%" valign="top">

<img src="https://user-images.githubusercontent.com/74038190/212284158-e840e285-664b-44d7-b79b-e264b5e54825.gif" width="100%"/>

</td>
<td width="40%" valign="top">

```yaml
name: Abinaya Elumalai
role:
  - AI & Data Science Engineer
  - Full Stack Developer
  - Machine Learning Engineer
  - Data Analyst

education: B.E. Computer Science & Engineering
institution: Madha Engineering College, Chennai
cgpa: 8.12 / 10.0
location: Chennai, India
status: Open to Work

core_focus:
  - Generative AI & Large Language Models
  - Full-Stack AI Product Development
  - Data Analytics & ML Pipelines
  - Browser Automation & Web Scraping

philosophy:
  "Transform raw data into insights,
   build systems that scale,
   and create real-world impact."
```

</td>
</tr>
</table>

I'm a Computer Science Engineering graduate with deep expertise in **AI, Machine Learning, Data Analytics, and Full-Stack Development**. I design and ship AI-native software — from autonomous job-application agents with browser automation, to AI-powered financial platforms. I care about clean architecture, production-grade code, and systems that survive real-world chaos.

---

## ⚡ Current Focus

<table width="100%">
<tr>
<td width="25%" align="center" valign="top">

<h3>✨ Generative AI & LLMs</h3>
<p><sub>RAG • Prompt Engineering • LLM APIs</sub></p>

</td>
<td width="25%" align="center" valign="top">

<h3>📊 Data Analytics</h3>
<p><sub>Power BI • SQL • Python Analytics</sub></p>

</td>
<td width="25%" align="center" valign="top">

<h3>🧠 Machine Learning</h3>
<p><sub>Classification • NLP • Deep Learning</sub></p>

</td>
<td width="25%" align="center" valign="top">

<h3>🚀 Full Stack Products</h3>
<p><sub>FastAPI • React • Multi-User Systems</sub></p>

</td>
</tr>
</table>

---

## 🧠 AI & Data Expertise

<table width="100%">
<tr>
<td width="33%" valign="top">

### 🔬 Machine Learning
- Classification & Prediction Models
- Scikit-Learn & XGBoost Pipelines
- Feature Engineering & Selection
- Hyperparameter Optimization

</td>
<td width="33%" valign="top">

### 🧬 Deep Learning & NLP
- TensorFlow & PyTorch Architectures
- Neural Network Design
- Text Preprocessing & NLP
- Sentiment Analysis & Classification

</td>
<td width="33%" valign="top">

### ✨ Generative AI & LLMs
- OpenAI & Gemini API Integration
- LangChain Pipelines
- Retrieval-Augmented Generation (RAG)
- Prompt Engineering & Optimization

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 📊 Data Analytics & BI
- Power BI Dashboard Design
- SQL Query Optimization
- Statistical Analysis
- Business Intelligence & Reporting

</td>
<td width="33%" valign="top">

### 🗄️ Data Engineering & Databases
- Database Design & Normalization
- Vector Database Management
- Data Pipeline Architecture
- ETL & Data Transformation

</td>
<td width="33%" valign="top">

### 🤖 Automation & Web Scraping
- Playwright & Selenium
- Multi-Platform Web Automation
- Browser Session Management
- Intelligent Data Extraction

</td>
</tr>
</table>

---

## 🛠️ Tech Stack

<div align="center">

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white)

**AI & ML Frameworks**

![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)

**Data Processing & Visualization**

![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Seaborn](https://img.shields.io/badge/Seaborn-1C3C3C?style=flat-square)

**Databases & Backends**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-13AA52?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**Frontend & Full Stack**

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Automation & Web Tools**

![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

</div>

---

## 🌟 Featured Project — CareerAI

<div align="center">

### 🤖 AI-Powered Multi-Platform Job Search & Auto-Apply System

**STATUS**: Active Development | **TYPE**: Full Stack AI SaaS Platform

</div>

CareerAI is a production-grade, multi-user platform that unifies resume intelligence with autonomous job-application automation. It parses and analyzes resumes against ATS systems, recommends matching roles using an AI matching engine, and applies to jobs autonomously through a custom-built, per-user browser automation layer with concurrent execution.

**System Architecture**

```
┌──────────────────────────────────────────────────────────────────┐
│                   REACT + TYPESCRIPT FRONTEND                    │
│         Job Search • Resume Analysis • Application Tracker        │
└────────────────────────────┬─────────────────────────────────────┘
                              │ REST API
┌────────────────────────────▼─────────────────────────────────────┐
│                       FASTAPI BACKEND                            │
│   Resume Parsing • Job Aggregation • AI Matching • Apply Logic   │
└────┬──────────────────┬──────────────────────┬──────────────────┘
     │                  │                       │
┌────▼────────┐  ┌──────▼─────────┐  ┌────────▼─────────┐
│  LLM ENGINE  │  │  AUTOMATION     │  │  DATA LAYER      │
│  OpenAI      │  │  Playwright     │  │  SQLAlchemy      │
│  Gemini      │  │  ThreadPool     │  │  PostgreSQL      │
│  LangChain   │  │  Multi-Platform │  │  SQLite (dev)    │
└──────────────┘  └────────────────┘  └──────────────────┘
```

**Core Features**

| Feature | Description |
|---------|-------------|
| **Multi-Platform Aggregation** | LinkedIn, Indeed, Naukri job scraping with intelligent deduplication |
| **AI Resume Analysis** | Gemini-powered resume parsing & skill extraction |
| **ATS Compatibility Scoring** | Two-stage verification with complexity classification |
| **Resume Optimization** | AI-driven suggestions for ATS alignment |
| **Personalized Job Matching** | Vector-based semantic matching of jobs to skills |
| **Autonomous Applications** | Browser automation with multi-platform ATS support |
| **Application Tracking** | Real-time status monitoring & analytics dashboard |
| **Multi-User Architecture** | Per-user browser profiles & concurrent execution |

**Technology Stack**

![Python](https://img.shields.io/badge/Python_Backend-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React_Frontend-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)

<div align="center">

[⭐ View on GitHub](https://github.com/Abi3017/carrier-ai)

</div>

---

## 💼 Other Projects

### 💰 Money Lix — AI-Powered Personal Finance Platform

An intelligent financial dashboard for freelancers and creators. Tracks income, expenses, and investments across multiple businesses with AI-driven financial insights and investment recommendations. Features secure JWT authentication, cloud-based data management, and interactive Power BI dashboards.

**Key Features**: Multi-business tracking • AI-powered insights • Investment recommendations • Real-time dashboards • JWT authentication

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

---

### 📰 Fake News Detection — NLP-Based Classification

An end-to-end NLP pipeline that classifies news articles as real or fake using advanced text preprocessing, feature extraction, and multi-metric model evaluation. Implements TF-IDF vectorization and Bag of Words with Scikit-Learn classifiers.

**Key Features**: Text preprocessing • TF-IDF vectorization • Multi-metric evaluation (Accuracy, Precision, Recall, F1) • Feature engineering

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-1C3C3C?style=flat-square)

---

## 📊 GitHub Statistics

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Abi3017&show_icons=true&theme=radical&hide_border=true&bg_color=0f0c29&title_color=C4B5FD&icon_color=8B5CF6&text_color=ffffff&count_private=true)

![Streak Stats](https://github-readme-streak-stats.herokuapp.com/?user=Abi3017&theme=radical&hide_border=true&background=0f0c29&stroke=C4B5FD&ring=8B5CF6&fire=C4B5FD&currStreakLabel=C4B5FD)

</div>

<div align="center">

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Abi3017&layout=compact&theme=radical&hide_border=true&bg_color=0f0c29&title_color=C4B5FD&text_color=ffffff)

</div>

---

## 📈 Contribution Activity

<div align="center">

![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=Abi3017&theme=react-dark&bg_color=0f0c29&color=C4B5FD&line=8B5CF6&point=ffffff&area=true&hide_border=true)

</div>

---

## 🧭 Experience & Timeline

```
2022 ●─────────────────────────────────────────────────────────
     │ B.E. Computer Science & Engineering — Begins
     │ Madha Engineering College, Chennai
     │
2024 ●─────────────────────────────────────────────────────────
     │ Academic Projects & Coursework
     │ NLP Fake News Classifier, VR Navigation System,
     │ Cloud File Storage Platform
     │
2025 ●─────────────────────────────────────────────────────────
     │ CareerAI Development — Principal Architect
     │ Designed & shipped full-stack multi-user AI SaaS platform
     │ FastAPI backend, React frontend, Playwright automation
     │
2026 ●─────────────────────────────────────────────────────────
     │ Final-Year B.E. Student — CSE (CGPA: 8.12)
     │ Graduating July 2026 • Actively interviewing
     ▼
```

---

## 🏆 Achievements

<table width="100%">
<tr><td width="10%" align="center">🎓</td><td><b>B.E. Computer Science & Engineering</b> — Madha Engineering College, Chennai (CGPA: 8.12)</td></tr>
<tr><td align="center">🏗️</td><td><b>CareerAI</b> — Built production-grade AI SaaS with LLM matching, multi-platform scraping, and browser automation</td></tr>
<tr><td align="center">💰</td><td><b>Money Lix</b> — AI-driven personal finance platform with real-time dashboards and ML insights</td></tr>
<tr><td align="center">📰</td><td><b>Fake News Detection</b> — NLP classifier with multi-metric evaluation and feature engineering</td></tr>
<tr><td align="center">📚</td><td><b>6+ Certifications</b> — IBM, Google, Microsoft, Forage in Data Analytics, SQL, Power BI, and AI</td></tr>
</table>

---

## 🎓 Certifications

<div align="center">

![IBM Data Analysis](https://img.shields.io/badge/Data_Analysis_with_Python-IBM_2025-5b21b6?style=for-the-badge&logo=ibm&logoColor=white)
![IBM SQL](https://img.shields.io/badge/SQL_&_Relational_Databases_101-IBM_2025-5b21b6?style=for-the-badge&logo=ibm&logoColor=white)

![Forage](https://img.shields.io/badge/Data_Analytics_Job_Simulation-Forage_2025-5b21b6?style=for-the-badge&logo=forage&logoColor=white)
![One Roadmap](https://img.shields.io/badge/Data_Analyst_Certification-One_Roadmap_2025-5b21b6?style=for-the-badge)

![Google Gemini](https://img.shields.io/badge/Gemini_Academy-Google_2025-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Microsoft Power BI](https://img.shields.io/badge/Power_BI_Analytics-Microsoft_2025-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

</div>

---

## 💭 Developer Philosophy

<div align="center">

> **"Transform raw data into insights, build systems that scale, and create real-world impact."**

I engineer for reliability, maintainability, and impact. Root-cause debugging over patches, clean architecture over clever shortcuts, and production-grade code that survives the real world.

</div>

---

## 📬 Let's Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect_with_me-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/abinaya-elumalai-a0b3b81b5/)
[![Email](https://img.shields.io/badge/Gmail-Say_Hello-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abinayae380@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-View_Profile-000000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Abi3017)

<br/>

<img src="https://img.shields.io/badge/💬_OPEN_TO-Collaboration_&_Opportunities-5b21b6?style=for-the-badge&labelColor=0f0c29"/>

</div>

---

<div align="center">

*Last updated: July 2026 • Graduating: July 2026*

</div>
