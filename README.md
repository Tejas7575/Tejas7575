<div align="center">

<img src="assets/banner.svg" alt="Tejas G — Applied ML, Full-Stack AI, and Interactive 3D Simulation Developer" width="100%" />

<br />

<p>
  <a href="mailto:tejasguru53@gmail.com"><img src="https://img.shields.io/badge/Email-tejasguru53%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/tejas-g-93a254272/"><img src="https://img.shields.io/badge/LinkedIn-Tejas%20G-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://sound-classification-jtn7xja6zv8ow6ervgksk2.streamlit.app/"><img src="https://img.shields.io/badge/Live%20Demo-Sound%20Intelligence-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Live Demo" /></a>
  <a href="https://instagram.com/tejaz.g"><img src="https://img.shields.io/badge/Instagram-Connect-E4405F?style=flat-square&logo=instagram&logoColor=white" alt="Instagram" /></a>
</p>

<p>
  <a href="#about-me">About</a> &nbsp;&#183;&nbsp;
  <a href="#featured-projects">Projects</a> &nbsp;&#183;&nbsp;
  <a href="#time--activity-breakdown">Time Breakdown</a> &nbsp;&#183;&nbsp;
  <a href="#technical-stack">Tech Stack</a> &nbsp;&#183;&nbsp;
  <a href="#connect">Connect</a>
</p>

</div>

---

## About Me

I'm **Tejas G**, a Computer Science & Engineering undergraduate specializing in **Artificial Intelligence & Machine Learning** at **Maharaja Institute of Technology Thandavapura (MIT Thandavapura)**, affiliated with **Visvesvaraya Technological University (VTU)**.

I enjoy taking ideas from raw concepts and experiments all the way to **tested, runnable, and visually intuitive software**—whether that means deploying leak-free deep learning audio models on lightweight CPU runtimes, engineering anti-hallucination full-stack AI web apps, or visualizing computer networks and physics in interactive 3D.

- **Focus Areas:** Applied ML & Deep Learning (Audio/SED, Explainable AI, Rare-Failure Detection), Full-Stack AI Systems (`FastAPI` + `Next.js` + `Streamlit`), and Interactive 3D Network Simulations (`SimPy`, `Scapy`, `Three.js`)
- **Engineering Habits:** Leak-free evaluation protocols, reproducible pipelines, automated `pytest` / `unittest` verification, Dockerized services, and clean documentation
- **Core Foundations:** Data Structures & Algorithms, Object-Oriented Programming, DBMS, Operating Systems, Computer Networks, and POSIX/UNIX System Programming
- **Open To:** Software & AI/ML internships, collaborative engineering projects, and open-source contributions

---

## Featured Projects

### Published Repositories & Live Deployments

| Project | Highlights & Verified Metrics | Stack | Time / Status |
| :--- | :--- | :--- | :--- |
| **[Environmental Sound Intelligence](https://github.com/Tejas7575/Sound-Classification)**<br/>[![Live App](https://img.shields.io/badge/Live-Streamlit%20App-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://sound-classification-jtn7xja6zv8ow6ervgksk2.streamlit.app/) | **51-class** noise-robust multi-label Sound Event Detection (50 ESC-50 classes + speaker-disjoint `human_talking`). Features overlapping `>5s` full-audio scanning, calibrated unknown rejection (`77.08%`, cutting FAR from `60.42%` to `22.92%`), Grad-CAM/saliency XAI, and a 7-page dashboard.<br/>**Untouched Fold 5:** YAMNet-SED **84.31%** Acc / **83.75%** Macro F1 (`4.37 ms` ONNX CPU) · MobileNetV2 fallback **74.26%** (`0.59 ms`) · PANNs CNN14 ceiling **90.20%** | `Python` `ONNX Runtime` `DirectML` `Streamlit` `NumPy/SciPy` `TensorFlow` `PyTorch` | **16.46 hrs**<br/>14 days · 10 commits |
| **[ResumeAI — Analyzer & Job Matcher](https://github.com/Tejas7575/AI-Resume)**<br/>![Public](https://img.shields.io/badge/Repo-Public-10B981?style=flat-square) | Full-stack evidence-based resume analyzer & matcher with deterministic weighted scoring (`Skills 35%`, `Experience 20%`, `Keywords 15%`, `Projects 10%`, `Education 10%`, `ATS 10%`), semantic alias matching, anti-hallucination rewriter, optional **Groq** (`llama-3.3-70b-versatile`) structured parsing with local fallback, history persistence, and TXT/PDF export. | `FastAPI` `Next.js 15` `React 19` `TypeScript` `PostgreSQL` `SQLite` `ReportLab` `Docker` | **Public Repo**<br/>Sep 2026* |
| **[SimPy NetSim 3D (`CN2`)](https://github.com/Tejas7575/CN2)**<br/>![Public](https://img.shields.io/badge/Repo-Public-10B981?style=flat-square) | Interactive 3D discrete-event WAN simulator comparing **FIFO**, **Strict Priority (PQ)**, and **Weighted Fair Queueing (WFQ)** across a 4-router (`R1`–`R4`) topology with exact GPS virtual-clock finish tags, live scheduler hot-swapping, bursty Markov traffic, animated queue trays, tail-drop bursts, Chart.js live graphs, report, and 25 Viva Q&As.<br/>**Overload (189%):** WFQ reaches **1.000** weighted fairness vs PQ starving `LOW` (`98.79%` drop). | `Python` `SimPy` `FastAPI` `WebSockets` `Three.js` `Chart.js` `pytest` | **0.69 hrs**<br/>1 session · 42 files |
| **[ML-Projects](https://github.com/Tejas7575/ML-Projects)**<br/>![MIT](https://img.shields.io/badge/License-MIT-3B82F6?style=flat-square) | Curated collection of **6 Google Colab / Jupyter notebooks** spanning supervised learning, clustering, neural networks, and agentic AI research workflows. | `Python` `Jupyter` `Google Colab` | **Public Repo**<br/>Sep 2026* · 7 commits |
| **[AI-Powered Resume Screener](https://github.com/Tejas7575/Al-Powered-Resume-Screener)**<br/>![Prototype](https://img.shields.io/badge/Stage-Prototype-6366F1?style=flat-square) | Early Google AI Studio resume-screening web app prototype ([App Link](https://ai.studio/apps/d37b781e-e4c5-4762-9a70-ac91d5d6f994)) that laid the groundwork for the full-stack `ResumeAI` platform. | `Google AI Studio` `Prompt Engineering` | **Public Repo**<br/>Feb 2026* |

### Additional Engineering & Academic Builds (Local / Lab)

| Project | Summary & Results | Stack | Tracked Time |
| :--- | :--- | :--- | :--- |
| **Explainable Predictive Maintenance**<br/>*VTU Team Mini Project* | Rare-failure detection on the synthetic **UCI AI4I 2020** dataset (10,000 cycles, 3.39% failures) with strict feature-leakage prevention (6 sensor inputs only), stratified 70/15/15 split, **SHAP TreeExplainer** waterfall & global importance views, unit tests, and a Streamlit control dashboard.<br/>**Test Set (RF Weighted):** **98.07%** Acc · **0.8485** Macro F1 · **0.7879** PR-AUC · **0.9717** ROC-AUC | `Python` `scikit-learn` `SHAP` `Streamlit` `Joblib` `pytest` | **1.56 hrs**<br/>2 days · 3 sessions |
| **Scapy 3D Network Lab**<br/>*Computer Networks Lab* | Interactive 3D ARP & TCP three-way handshake simulator driven by authentic **Scapy 2.8** packet construction (`Ether/ARP`, `Ether/IP/TCP`), real checksums, L2 switch CAM table learning, RFC TCP state machines, live protocol/hex/code inspector, Wireshark `.pcap` export, and analytical plots. | `Python` `Scapy` `FastAPI` `WebSockets` `Three.js` `pytest` | **0.45 hrs**<br/>1 session · 38 files |
| **3D Universe Explainer**<br/>*Procedural WebGL & TTS* | Frame-coded **60 FPS** 3D documentary across **8 cosmic chapters** (*Big Bang* → *Observable Universe*, 4,500 frames) rendered with Three.js, paired with studio-mastered synthesized narration (Windows TTS + NumPy/SciPy EQ & reverb) and in-browser `.webm` export. | `JavaScript` `Three.js` `HTML/CSS` `Python` `SciPy` `TTS` | **0.63 hrs**<br/>2 days · 3 sessions |
| **UNIX System Programming Suite**<br/>*OS / Systems Lab* | 6 POSIX/UNIX C programs compiled with `gcc -Wall` on Ubuntu WSL 2: environment inspection (`environ`/`getenv`), directory traversal (`getcwd`/`chdir`), process sync (`fork`/`wait`), IPC pipes (`pipe`), `SIGINT` signal handling, and daemon processes (`setsid`/`umask`). | `C` `POSIX API` `GCC` `Ubuntu WSL 2` | **0.21 hrs**<br/>1 session |

<details>
<summary><b>Expand Detailed Benchmark Tables & Notebook Index</b></summary>
<br />

**1. Environmental Sound Intelligence — Untouched Fold 5 (`408` core clips + `48` unseen negatives)**

| Architecture | Model Size | Clean Acc | Macro F1 | 2-Sound Micro-F1 | MS-SNSD 10 dB | Unknown Rejection | Avg CPU Latency |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| MobileNetV2-SED *(Fallback)* | 3.76 MB ONNX | 74.26% | 72.71% | 49.07% | 61.52% | 56.25% | **0.59 ms** |
| **YAMNet-SED *(Primary)*** | **13.35 MB ONNX** | **84.31%** | **83.75%** | **60.52%** | **74.26%** | **77.08%** | **4.37 ms** |
| PANNs CNN14 *(Benchmark)* | 318.66 MB | **90.20%** | **89.88%** | **71.49%** | **83.58%** | **91.67%** | 79.27 ms |

**2. Explainable Predictive Maintenance — Held-Out Test Set (`1,500` cycles, `51` failures)**

| Model | Accuracy | Failure Recall | Macro F1 | PR-AUC | ROC-AUC | False Alarms (FP) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression *(Unweighted)* | 96.80% | 13.73% | 0.6047 | 0.4331 | 0.9160 | 4 |
| Logistic Regression *(Weighted)* | 82.33% | **90.20%** | 0.5787 | 0.3937 | 0.9217 | 260 |
| Decision Tree *(Weighted)* | 95.00% | 86.27% | 0.7567 | 0.7297 | 0.9244 | 68 |
| **Random Forest *(Weighted)*** | **98.07%** | 68.63% | **0.8485** | **0.7879** | **0.9717** | **13** |

**3. SimPy NetSim 3D — `Overload_189pct` Bottleneck Stress Test**

| Scheduler | `HIGH` Avg Wait | `HIGH` Drop | `LOW` Drop | Jain's Fairness | Weighted Fairness |
| :--- | :---: | :---: | :---: | :---: | :---: |
| FIFO | 184.08 ms | 47.35% | 44.11% | **0.9885** | 0.8697 |
| Strict Priority (PQ) | **7.12 ms** | **0.00%** | 98.79% | 0.5726 | 0.6473 |
| **WFQ** | 66.49 ms | 28.43% | 67.85% | 0.8769 | **1.0000** |

**4. `ML-Projects` Notebook Index**
- `Agentic_AI_Research_analyst.ipynb` — Agentic AI research workflow
- `Neural_network_Model.ipynb` — Neural network modeling notebook
- `Logistic_Regression_on_Telco_Dataset.ipynb` — Telco churn classification
- `Linear_Regression_on_Bostonhousing.ipynb` — Regression & housing price modeling
- `Decision_tree_using_the_Iris_Databse_.ipynb` — Decision tree classification on Iris
- `KMeans_cluster_analysis.ipynb` — Unsupervised K-Means clustering analysis

</details>

---

## Time & Activity Breakdown

Below is a transparent summary of my **tracked Antigravity build sessions** between **November 5 and December 20, 2026** (measured from timestamped session logs with idle breaks capped):

<div align="center">
  <img src="assets/time-breakdown.svg" alt="Tracked Build Time by Project (Nov-Dec 2026)" width="100%" />
</div>

<br />

<details>
<summary><b>View Session Log Table &amp; Tracking Methodology</b></summary>
<br />

| Project | Date Range | Active Days | Sessions | Prompts | Tracked (30-min cap) | Strict (15-min cap) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Environmental Sound Intelligence | Nov 5 – Dec 16, 2026 | 14 | 22 | 67 | **16.46 hrs** | 12.39 hrs |
| Explainable Predictive Maintenance | Nov 5 – Nov 6, 2026 | 2 | 3 | 13 | **1.56 hrs** | 1.30 hrs |
| SimPy NetSim 3D (`CN2`) | Dec 20, 2026 | 1 | 1 | 6 | **0.69 hrs** | 0.69 hrs |
| 3D Universe Explainer | Dec 16 & Dec 20, 2026 | 2 | 3 | 1 | **0.63 hrs** | 0.19 hrs |
| Scapy 3D Network Lab | Dec 20, 2026 | 1 | 1 | 5 | **0.45 hrs** | 0.45 hrs |
| UNIX System Programming Suite | Nov 28, 2026 | 1 | 1 | 1 | **0.21 hrs** | 0.21 hrs |
| **Sum across tracked projects** | **Nov 5 – Dec 20, 2026** | **15 unique** | **31** | **93** | **20.00 hrs** | **15.23 hrs** |

- **Methodology:** Active time sums consecutive timestamp gaps within each project's deduplicated conversation timeline, discarding gaps longer than `30 minutes` (or `15 minutes` for the strict column) so overnight breaks and idle pauses are excluded.
- **Note (*):** Earlier public repositories (`ResumeAI`, `ML-Projects`, and `AI-Powered Resume Screener`) were built in Feb–Sep 2026 outside tracked sessions and are therefore not included in the hour totals above.

</details>

---

## Technical Stack

**Languages**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**AI, Machine Learning & Explainability**  
![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP%20%2F%20Grad--CAM-6D28D9?style=flat-square)
![Groq](https://img.shields.io/badge/Groq%20LLM%20API-F55036?style=flat-square)

**Web, Backend, Data & 3D Visualization**  
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js%2015-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React%2019-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**Simulation, Systems, DevOps & Testing**  
![SimPy](https://img.shields.io/badge/SimPy-0F766E?style=flat-square)
![Scapy](https://img.shields.io/badge/Scapy-1D4ED8?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Ubuntu%20WSL%202-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

---

## Connect

Always happy to talk about **applied AI/ML, audio intelligence, full-stack systems, and interactive simulations**.

<p align="left">
  <a href="mailto:tejasguru53@gmail.com"><img src="https://img.shields.io/badge/Email-tejasguru53%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/tejas-g-93a254272/"><img src="https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://instagram.com/tejaz.g"><img src="https://img.shields.io/badge/Instagram-Profile-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
</p>

---

<div align="center">
  <sub><em>"Keep learning. Keep building. Keep improving."</em></sub>
</div>
