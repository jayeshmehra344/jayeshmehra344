<div align="center">

<!-- Header Wave -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1E3A8A,100:0284C7&height=200&section=header&text=Jayesh%20Mehra&fontSize=52&fontColor=F8FAFC&animation=fadeIn&fontAlignY=38&desc=Machine%20Learning%20%E2%80%A2%20Backend%20Systems%20%E2%80%A2%20Cloud%20Engineering&descAlignY=60&descSize=16" width="100%"/>

<!-- Animated Typing Subheader -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=720&lines=Final-Year+B.Tech+CSE+%40+SRMIST+(9.47+CGPA);4%C3%97+AWS+Certified+%7C+ServiceNow+CSA;Ex-Frontend+Developer+Intern+%40+BrainMint;Building+Explainable+AI+%26+Production+Cloud+Systems" alt="Typing SVG" />
</a>

<br/>

<!-- Socials -->
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/jayeshmehra344)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/jaym344/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jayeshmehra345@gmail.com)

</div>

---

## `~/whoami`

```json
{
  "name": "Jayesh Mehra",
  "location": "Chennai, India",
  "education": {
    "degree": "B.Tech in Computer Science & Engineering",
    "institution": "SRM Institute of Science and Technology (2023–2027)",
    "cgpa": "9.47 / 10.00"
  },
  "experience": "Frontend Developer Intern @ BrainMint (Jan 2025 – Jun 2025)",
  "focus_areas": [
    "Graph Neural Networks & Explainable AI",
    "Full-Stack & Backend Systems (FastAPI, Flask, React, Next.js)",
    "Cloud Infrastructure & CI/CD (AWS, Docker, Nginx, GitHub Actions)"
  ],
  "status": "Open to 6-month SWE / AI-ML Internships (2027)"
}
```

---

## `~/featured-projects`

### 1. [Graphault](https://github.com/jayeshmehra344/Graphault) — Explainable GNN-Based Source Code Vulnerability Detection
An end-to-end machine learning & DevSecOps pipeline that flags vulnerability risk in Python functions and highlights the exact AST nodes driving each prediction.

```text
Python Source ──▶ AST / Code Property Graph ──▶ GCNConv + GlobalAttention (PyTorch Geometric)
                                                          │
GitHub Action PR Bot ◀── AWS EC2 (Nginx + Docker) ◀── FastAPI (/predict, /explain) + Gradient Saliency
```

* **Data Engineering at Scale:** Aggregated **156,000+ labeled functions** across CVEfixes, BugsInPy, and GitHub Issues; built an AST-normalization + **MinHash/LSH deduplication** pipeline removing ~40% near-duplicates to prevent train/test leakage.
* **Modeling & Explainability:** Trained a PyTorch Geometric GCN with attention-based graph pooling (`GlobalAttention`, 0.30 PR-AUC outperforming mean-pooling) and a gradient-based saliency layer surfacing influential AST nodes.
* **Production Deployment:** Containerized with **Docker**, served via **FastAPI** behind **Nginx** (rate limiting + `fail2ban`) on **AWS EC2**, React/Vite frontend on **AWS S3**, and automated PR risk comments via **GitHub Actions**.

---

### 2. [AFS Training Academy](https://github.com/jayeshmehra344/afsacademy) — Production Full-Stack Web Application
* Shipped a live full-stack web application (**React + Flask**) to a real client with modular backend routing and structured REST API handling.
* Engineered a YAML-based **GitHub Actions CI/CD** pipeline to automate testing and deployment on `main`-branch updates.

---

### 3. Ensemble Learning for Crop Recommendation *(IEEE Xplore Submitted)*
* Built a multi-class ML pipeline (22 crops) benchmarking **Random Forest, XGBoost, and Gradient Boosting**, with the tuned ensemble achieving the highest weighted F1-score.
* Engineered a domain-informed composite feature (**total NPK index**) confirmed as the #1 predictor across all three classifiers.

---

## `~/experience-and-certifications`

| Category | Details |
| :--- | :--- |
| **Internship** | **Frontend Developer Intern @ BrainMint** *(Jan 2025 – Jun 2025)* — Built 3 production React modules cutting unnecessary re-renders, streamlined REST API data-fetching to remove duplicate network calls, and shipped in a 4-person agile Git workflow. |
| **AWS Certifications (4×)** | `Machine Learning – Associate` · `Data Engineer – Associate` · `AI Practitioner` · `Cloud Practitioner` |
| **Platform Certification** | `ServiceNow Certified System Administrator (CSA)` |

---

## `~/tech-stack`

<div align="center">

#### Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

#### Machine Learning & AI
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![PyTorch Geometric](https://img.shields.io/badge/PyTorch_Geometric-3C2179?style=for-the-badge&logo=pyg&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)

#### Web, Backend & Databases
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)

#### Cloud & DevOps
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

---

## `~/github-activity`

<div align="center">

<img src="https://github-readme-activity-graph.vercel.app/graph?username=jayeshmehra344&theme=tokyo-night&hide_border=true&area=true" width="95%" alt="Contribution Graph" />

<br/><br/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=jayeshmehra344&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />

</div>

<!-- Footer Wave -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284C7,50:1E3A8A,100:0F172A&height=110&section=footer" width="100%"/>
