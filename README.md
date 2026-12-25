<div align="center">

# 👋 Hi, I'm Fizza Hussain

### AI & Data Science · LLM Systems · Software Engineering

<img src="https://img.shields.io/badge/PRIMARY-AI_%2F_DATA_SCIENCE-6D28D9?style=for-the-badge" alt="AI and Data Science"/>
<img src="https://img.shields.io/badge/BUILDING-RAG_%2F_LLM_SYSTEMS-0F766E?style=for-the-badge" alt="RAG and LLM systems"/>
<img src="https://img.shields.io/badge/DEPTH-SOFTWARE_%2F_SYSTEMS-1D4ED8?style=for-the-badge" alt="Software and systems"/>

<br><br>

<a href="https://git.io/typing-svg">
  <img
    src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&duration=2600&pause=800&color=7C3AED&center=true&vCenter=true&width=950&lines=Researching+when+LLM+forgetting+is+actually+forgetting;Building+hybrid+RAG+with+reviewed+evidence+and+cited+answers;Engineering+MyDay+AI+around+calendar+sync+and+real+workflows;Moving+from+data+warehouses+and+ML+to+systems+and+x86"
    alt="Animated introduction"
  />
</a>

<br>

**I am a BS Data Science student at FAST-NUCES Islamabad who likes understanding the whole system around an intelligent feature: data, evaluation, retrieval, models, storage, APIs, product flows, and the lower-level engineering underneath.**

<br>

<a href="https://www.linkedin.com/in/fizza-hussain-97a171279">
  <img src="https://img.shields.io/badge/LinkedIn-Fizza_Hussain-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:fizzashah0300@gmail.com">
  <img src="https://img.shields.io/badge/Email-Let's_Talk-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>
<a href="https://github.com/fizzahussain/Portfolio-Website">
  <img src="https://img.shields.io/badge/Portfolio-STORY_MODE-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/>
</a>

</div>

---

# 🔬 Current Signal: Research, AI Systems & Data

<table>
<tr>
<td width="50%" valign="top">

## 🧪 LLM Unlearning Research
**Distinguishing genuine forgetting from reversible suppression**

Research project evaluating **24 Llama-3.2-1B-Instruct unlearning checkpoints** across relearning, quantization, paraphrasing, and mixed-prompt conditions.

The study asks a difficult question: when a model appears to have forgotten information, is the knowledge truly gone, or merely suppressed and recoverable?

**Highlights**

- TOFU benchmark + OpenUnlearning checkpoints
- GradDiff · NPO · SimNPO · RMU
- LoRA relearning attacks
- Spearman correlation + AUROC
- multi-seed recovery analysis
- reproducibility and general-utility validation
- **380 runs · 11.5 GPU-hours**

[**Explore the research →**](https://github.com/fizzahussain/LLM-Unlearning-Research)

</td>
<td width="50%" valign="top">

## 🧠 INDEX Document Assistant
**Local-first document intelligence**

An end-to-end RAG system spanning ingestion, OCR, speech-to-text, embeddings, vector retrieval, local LLM inference, citations, memory, authentication, streaming, and Dockerized services.

**Pipeline**

`PDF / DOCX / CSV / HTML / JSON`
→ `PyMuPDF + Tesseract`
→ `context-aware chunks`
→ `nomic-embed-text`
→ `PostgreSQL + pgvector + HNSW`
→ `Ollama llama3.2`
→ `grounded answer + citations`

Also includes local voice input through **faster-whisper + VAD**.

[**Explore INDEX →**](https://github.com/fizzahussain/INDEX-Document-Assistant-)

</td>
</tr>
<tr>
<td width="50%" valign="top">

## 🎮 PUBG Behavioral Analysis
**3.1M+ player records, behavior beyond kill count**

Exploratory analysis of PUBG performance using movement, combat, healing, boosts, match format, and rule-based player archetypes.

A cleaned analytical dataset of **1.7M+ rows** showed survival-oriented behavior strongly associated with higher final placement.

`Python` · `pandas` · `NumPy` · `Matplotlib` · `EDA` · `Feature Engineering`

[**Repository →**](https://github.com/fizzahussain/PUBG-Player-Performance-Behavioral-Analysis) · [**Live demo →**](https://pubg-player-performance-behavioral.vercel.app/)

</td>
<td width="50%" valign="top">

## 🏠 Islamabad House Price Prediction
**Linear regression from scratch**

A multivariable regression model trained on **1,074 Islamabad property listings** using NumPy and manually implemented gradient descent.

The project handles unit conversion, cleaning, normalization, model training, loss optimization, RMSE, and R² without using an ML training API.

**Test R²: 0.6952**

`Python` · `NumPy` · `pandas` · `Matplotlib` · `Gradient Descent`

[**Repository →**](https://github.com/fizzahussain/Islamabad-House-Price-Prediction) · [**Live demo →**](https://islamabad-house-price-prediction.vercel.app/)

</td>
</tr>
</table>

---

# 🚧 Newer Work & Active Builds

<table>
<tr>
<td width="50%" valign="top">

## 🗓️ MyDay AI
**A personal scheduling workspace for work, university, tutoring, interviews, and life**

An active product build using **Next.js, Neon PostgreSQL, Clerk, and Google Calendar OAuth**. The current implementation includes authenticated event CRUD, ownership filtering, overlap checks, encrypted Google tokens, two-way calendar workflows, recurring-event handling, responsive day/week/month views, and installable PWA support.

`Next.js` · `Neon PostgreSQL` · `Clerk` · `Google Calendar API` · `OAuth` · `AES-256-GCM` · `PWA`

**Status:** private, actively being developed

</td>
<td width="50%" valign="top">

## 🏬 Retail Data Warehouse
**Near-real-time + periodic retail analytics**

A MySQL data-warehouse implementation built around **397,884 cleaned retail lines** from a 541,909-row source workbook. It combines live online ingestion with hourly periodic batches, a two-relation **MESHJOIN**, durable replay/recovery logic, audit history, deterministic verification, and **20 OLAP queries**.

`Python` · `MySQL` · `MESHJOIN` · `ETL` · `OLAP` · `threads` · `audit / recovery`

**Status:** private repository

</td>
</tr>
</table>


---

# 🧩 RAG / Retrieval Engineering

## 📚 GSME Muse
**Source-grounded FAQ, manufacturing-document, and schedule assistant**

The active development branches now go well beyond parsing and chunking. The system combines reviewed document evidence with **PostgreSQL + Qdrant**, dense semantic retrieval, **BM25**, rank fusion, **Cohere reranking**, cited answers, persistent chat/document state, exact schedule search, source-review workflows, hosted chat, and operator tooling.

The ingestion side still treats source fidelity as a first-class problem: PDF/Office/CSV/image parsing, OCR, structural chunking, page provenance, review states, formula/chart warnings, version identity, and explicit publication gates.

Current development also includes bounded follow-up context, company-access foundations, meeting-request workflows, and Google Calendar integration work.

`Python` · `FastAPI` · `PostgreSQL` · `Qdrant` · `Cohere` · `BM25` · `hybrid retrieval` · `reranking` · `Tesseract OCR` · `Docling` · `Docker`

[**Explore FAQs-RAG-GSME →**](https://github.com/fizzahussain/FAQs-RAG-GSME)

<sub>Profile description reflects the active development branches as well as main; some release/deployment items are still under verification.</sub>

---

# 📊 Data Science / AI Projects

| Project | What I explored | Links |
|---|---|---|
| **LLM-Unlearning-Research** | machine unlearning, recovery attacks, evaluation, reproducibility | [Repo](https://github.com/fizzahussain/LLM-Unlearning-Research) |
| **GSME Muse** | hybrid retrieval, reviewed evidence, Qdrant, reranking, cited answers | [Repo](https://github.com/fizzahussain/FAQs-RAG-GSME) |
| **PUBG Player Performance** | 3.1M-row EDA, feature engineering, behavioral archetypes | [Repo](https://github.com/fizzahussain/PUBG-Player-Performance-Behavioral-Analysis) · [Demo](https://pubg-player-performance-behavioral.vercel.app/) |
| **Islamabad House Price Prediction** | regression from scratch, gradient descent, evaluation | [Repo](https://github.com/fizzahussain/Islamabad-House-Price-Prediction) · [Demo](https://islamabad-house-price-prediction.vercel.app/) |
| **INDEX Document Assistant** | RAG, OCR, STT, vector search, local LLMs | [Repo](https://github.com/fizzahussain/INDEX-Document-Assistant-) |
| **UNO 3-Player AI** | Minimax, alpha-beta pruning, Expectimax, chance nodes | [Repo](https://github.com/fizzahussain/UNO-3Player-AIvsHuman) · [Demo](https://uno-3-player-a-ivs-human.vercel.app/) |
| **MoviesData Manager** | AVL trees, graphs, BFS, recommendation logic | [Repo](https://github.com/fizzahussain/MoviesData-MANAGER) · [Demo](https://movies-data-manager.vercel.app/) |
| **Revival Lab** | forensic RAG, ChromaDB, evidence-oriented retrieval | [Repo](https://github.com/fizzahussain/Revival-Lab) |
| **MoodMeal** | AI-assisted meal planning, recommendations, analytics | [Repo](https://github.com/fizzahussain/MoodMeal) |
| **Personal Finance** | transaction analytics, budgets, reports, multi-user backend | [Repo](https://github.com/fizzahussain/Personal-Finance-Management-System) |
| **MyDay AI** | calendar-first scheduling product, Google OAuth/sync, recurring events, PWA | **Private / active build** |
| **Retail Data Warehouse** | near-real-time + periodic ETL, MESHJOIN, OLAP, recovery | **Private** |

> **Demo note:** deployed demos are adapted web versions created for demonstration and deployment purposes and may differ from the original project implementation. The repository README is the source for full methodology, architecture, limitations, and implementation details.

---

# ⚙️ Software, Algorithms & Systems

I use software engineering as the layer that lets me build AI and data work properly, not just prototype it.

<table>
<tr>
<td width="33%" valign="top">

### 🌐 Product / Backend

- **MyDay AI** — private active build: Next.js + Neon + Clerk + Google Calendar sync
- [MoodMeal](https://github.com/fizzahussain/MoodMeal)
- [RideFlow](https://github.com/fizzahussain/RideFlow)
- [Personal Finance](https://github.com/fizzahussain/Personal-Finance-Management-System)
- [Portfolio Website](https://github.com/fizzahussain/Portfolio-Website)
- [CamCorder Website](https://github.com/fizzahussain/CamCorder_website)

</td>
<td width="33%" valign="top">

### 🧠 Algorithms / Search

- [MoviesData Manager](https://github.com/fizzahussain/MoviesData-MANAGER)
- [UNO 3-Player AI](https://github.com/fizzahussain/UNO-3Player-AIvsHuman)
- [Rush Hour C++](https://github.com/fizzahussain/RushHour-game)
- [Word Shooter](https://github.com/fizzahussain/Wordshooter-game)

</td>
<td width="33%" valign="top">

### ⚙️ Systems / Low-Level

- [Parallel CSV Pipeline](https://github.com/fizzahussain/Parallel-CSV-Data-Processing-Pipeline)
- [Rush Hour C++](https://github.com/fizzahussain/RushHour-game)
- [Rush Hour Assembly](https://github.com/fizzahussain/RUSHHOUR_Assembly)

</td>
</tr>
</table>

---

# 🧰 Toolbox

### AI / ML / Data
`Python` · `pandas` · `NumPy` · `Matplotlib` · `SciPy` · `scikit-learn` · `RAG` · `Ollama` · `OpenAI` · `Gemini` · `Cohere` · `LangChain` · `ChromaDB` · `Qdrant` · `pgvector` · `HNSW` · `BM25` · `reranking` · `Tesseract OCR` · `Docling` · `faster-whisper` · `LoRA` · `Transformers` · `PEFT`

### Backend / Product
`FastAPI` · `Next.js` · `Node.js` · `Express` · `React` · `Gradio` · `Streamlit` · `EJS` · `REST APIs` · `SSE` · `JWT` · `Clerk` · `Google OAuth` · `PWA`

### Data / Persistence
`PostgreSQL` · `Neon` · `MySQL` · `SQLite` · `Qdrant` · `SQLAlchemy` · `Alembic` · `vector search` · `ETL` · `MESHJOIN` · `OLAP` · `views` · `triggers` · `stored procedures`

### Systems
`C++` · `POSIX IPC` · `pthreads` · `shared memory` · `FIFOs` · `semaphores` · `signals` · `OpenGL` · `SDL2` · `x86 Assembly` · `MASM`

### Engineering
`Docker` · `Docker Compose` · `Git` · `GitHub Actions` · `Linux` · `pytest` · `Jupyter` · `Kaggle` · `Vercel`

---

# 📊 GitHub Pulse

<div align="center">

<img src="assets/github-pulse.svg" width="100%" alt="Fizza Hussain live GitHub pulse"/>

<br><br>

<img src="assets/github-activity-line.svg" width="100%" alt="Fizza Hussain GitHub activity line graph"/>

<br><br>

### Contributions, but make it my favorite childhood game

<img
  src="assets/github-contribution-grid-snake-dark.svg"
  width="100%"
  alt="Fizza Hussain contribution snake animation"
/>

</div>

---

# 🌱 What I'm Growing Into

My main direction is **AI / Data Science**, especially:

- machine learning and model evaluation
- LLM systems and machine unlearning
- information retrieval and RAG evaluation
- data analysis and visualization
- recommendation systems
- data warehousing, ETL, and analytics
- calendar-aware intelligent products and workflow automation
- reliable and explainable intelligent products

I want to keep the engineering depth underneath that work too: backend architecture, databases, deployment, algorithms, concurrency, testing, and systems thinking.

---

# 🎓 Current Academic Focus

**BS Data Science · FAST-NUCES Islamabad · Expected Graduation 2028**

Current coursework includes:

`Design & Analysis of Algorithms` · `Advanced Statistics` · `Data Analysis & Visualization` · `Data Warehousing & Business Intelligence` · `Technical & Business Writing`

---

# 🤝 Let's Build Something Interesting

<div align="center">

I'm interested in **AI / Data Science, ML/LLM engineering, research, retrieval systems, data-intensive software, and intelligent product roles**.

<br>

<a href="https://www.linkedin.com/in/fizza-hussain-97a171279">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:fizzashah0300@gmail.com">
  <img src="https://img.shields.io/badge/Email-fizzashah0300%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>
<a href="https://github.com/fizzahussain?tab=repositories">
  <img src="https://img.shields.io/badge/GitHub-Explore_my_work-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub repositories"/>
</a>

<br><br>

### **Ask good questions · build the full system · test what you think you know**

</div>
