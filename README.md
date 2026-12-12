# Hi, I'm Muzammil Nawaz Khan 👋

### AI Engineer · LLMs, RAG, agents, computer vision and voice AI

AI systems that ship, and keep working after launch.

📍 Islamabad, Pakistan · 🌍 Open to remote work and relocation · 🎓 B.E. Computer Engineering, NUST

[![Portfolio](https://img.shields.io/badge/Portfolio-muzammil--nawaz--khan.vercel.app-000000?style=for-the-badge&logo=vercel)](https://muzammil-nawaz-khan.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mnk539-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/mnk539)
[![Email](https://img.shields.io/badge/Email-mnk.7muzammil86%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mnk.7muzammil86@gmail.com)
[![Blog](https://img.shields.io/badge/Blog-Writing-FF5722?style=for-the-badge&logo=rss&logoColor=white)](https://muzammil-nawaz-khan.vercel.app/blog)
[![Resume](https://img.shields.io/badge/Résumé-PDF-4CAF50?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://muzammil-nawaz-khan.vercel.app/resumes/Muzammil-Nawaz-Khan-AI-Engineer.pdf)

---

## 🧠 About me

AI engineer with 1+ year of production experience building machine learning, LLM and RAG systems in Python. I delivered a claims-classification system at 95% accuracy across 42,900+ cases, cut a claim denial rate from 3.2% to 2.4%, and cut inference costs 35% through prompt caching. My computer vision background is in 3D MRI brain tumor segmentation (SegFormer3D, 85%+ Dice), which won 1st Place at COMPPEC 2025.

| 95% | 3.2% → 2.4% | −35% | −40% |
| :---: | :---: | :---: | :---: |
| claims classification accuracy across 42,900+ cases | claim denial rate; resubmission wait from 2 weeks to 3 days | inference cost through prompt caching | front-desk handling time with a voice AI agent |

- 🔭 Right now I'm building tools that make AI agents safe to run: [VAK](https://github.com/muzammil5539/Verifiable-Agent-Kernel-VAK-) and [Agent Control Centre](https://muzammil5539.github.io/agent-control-centre/).
- 💬 Ask me about Python, PyTorch, LangGraph, RAG, MCP, Rust or medical image segmentation.
- 📫 Reach me at [mnk.7muzammil86@gmail.com](mailto:mnk.7muzammil86@gmail.com) or on [LinkedIn](https://www.linkedin.com/in/mnk539).

---

## 🚀 What I'm building now

### 🛡️ Verifiable Agent Kernel (VAK) · `v0.4.0`

An open-source reference monitor for AI agents. VAK checks every tool call an agent proposes against policy (default deny), writes the decision to an RFC 9162 Merkle audit log before the call runs, and returns an Ed25519-signed receipt that anyone can verify with the public key alone. It ships as a Rust crate, a `vak` command line tool with an MCP server, and a Python SDK.

[![GitHub](https://img.shields.io/badge/GitHub-Verifiable--Agent--Kernel-181717?logo=github)](https://github.com/muzammil5539/Verifiable-Agent-Kernel-VAK-)
[![Release](https://img.shields.io/github/v/release/muzammil5539/Verifiable-Agent-Kernel-VAK-?label=release)](https://github.com/muzammil5539/Verifiable-Agent-Kernel-VAK-/releases/tag/v0.4.0)
[![crates.io vak](https://img.shields.io/crates/v/vak?label=crates.io%20vak)](https://crates.io/crates/vak)
[![crates.io vak-cli](https://img.shields.io/crates/v/vak-cli?label=crates.io%20vak-cli)](https://crates.io/crates/vak-cli)
[![PyPI](https://img.shields.io/pypi/v/verifiable-agent-kernel?label=PyPI)](https://pypi.org/project/verifiable-agent-kernel/)
[![Docs](https://img.shields.io/badge/Docs-vak--docs.vercel.app-000000?logo=vercel)](https://vak-docs.vercel.app/)

`Rust` `Python` `MCP` `Policy as code` `Merkle audit log` `Ed25519`

Companion repo: [vak-agent-skills](https://github.com/muzammil5539/vak-agent-skills), instruction-only agent skills for default-deny policy authoring and review, agent threat modelling, audit-log reading and fail-closed hook hardening.

### 🎛️ Agent Control Centre

A native desktop app (Rust + egui) for Linux and Windows that keeps every AI coding agent on your machine in one small window. Answer approval requests with the exact command or file in front of you, see what each agent costs, and get an alert when an agent needs you. Free to use, with a one-time Pro upgrade for Slack, Discord and phone alerts and audit log export.

[![Website](https://img.shields.io/badge/Website-muzammil5539.github.io-222222?logo=githubpages)](https://muzammil5539.github.io/agent-control-centre/)
[![GitHub](https://img.shields.io/badge/GitHub-agent--control--centre-181717?logo=github)](https://github.com/muzammil5539/agent-control-centre)
[![Download](https://img.shields.io/github/v/release/muzammil5539/agent-control-centre?label=download)](https://github.com/muzammil5539/agent-control-centre/releases/latest)

`Rust` `egui` `Linux` `Windows`

---

## ⭐ Featured projects

Full write-ups with diagrams are on my **[portfolio](https://muzammil-nawaz-khan.vercel.app/)**.

### 🤖 GenAI & agents

| Project | What it does | Result | Links |
| :--- | :--- | :--- | :--- |
| **Voice AI Front Desk Agent** | Real-time phone agent on LiveKit, ElevenLabs, OpenAI and Silero VAD, with SIP trunking and transfer to human staff. An n8n workflow acts as an MCP server for conversation state, prompts and routing. | −40% front-desk handling time | [Case study](https://muzammil-nawaz-khan.vercel.app/projects/voice-ai-front-desk) |
| **Document Summarizer** | Upload a PDF, DOCX, TXT, Markdown, HTML file or URL and get a structured summary streamed live, with automatic strategy routing (Stuff, Map-Reduce, Refine, Recursive), PII scanning and LLM-as-judge faithfulness scoring. | ~50% lower latency · 99% factual consistency | [Code](https://github.com/muzammil5539/Agentic-AI-and-RAG-Projects/tree/main/projects/beginner/document-summarizer) · [Case study](https://muzammil-nawaz-khan.vercel.app/projects/document-summarizer) |
| **Conversational AI Agent** | ReAct-style agent with tool calling, a live thinking panel and real-time streaming. LangGraph state graph with SQLite-backed memory, a Next.js chat frontend and a FastAPI + WebSocket backend. | 6 tools · live reasoning traces | [Code](https://github.com/muzammil5539/Agentic-AI-and-RAG-Projects/tree/main/projects/beginner/conversational-ai-agent) · [Case study](https://muzammil-nawaz-khan.vercel.app/projects/conversational-ai-agent) |
| **RAG Custom Engine** | A RAG pipeline built from scratch with no LangChain and no vector database: custom HNSW vector store, Okapi BM25, Reciprocal Rank Fusion, a 3-stage Self-RAG gate and contextual compression, in pure Python. | ~20% precision gain over dense baselines | [Code](https://github.com/muzammil5539/Agentic-AI-and-RAG-Projects/tree/main/projects/beginner/rag-custom-engine) · [Case study](https://muzammil-nawaz-khan.vercel.app/projects/rag-custom-engine) |
| **RAG LangChain Chroma** | RAG app with hybrid search (HNSW + BM25), a dual-layer memory system and a single-page UI for grounded, cited answers over your own documents. | Hybrid search + dual-layer memory | [Code](https://github.com/muzammil5539/Agentic-AI-and-RAG-Projects/tree/main/projects/beginner/rag-langchain-chroma) · [Case study](https://muzammil-nawaz-khan.vercel.app/projects/rag-langchain-chroma) |

### 📈 Machine learning

| Project | What it does | Result | Links |
| :--- | :--- | :--- | :--- |
| **Healthcare Claims Classification** | Production CatBoost, XGBoost and AutoGluon models with daily feedback-loop retraining, plus a denial-prediction and First-Time Pass Rate module. | 95% accuracy · denial rate 3.2% → 2.4% | [Case study](https://muzammil-nawaz-khan.vercel.app/projects/claims-classification) |
| **Freight Rates Predictor** | End-to-end scikit-learn pipeline on spatial, load, market-index and temporal features. | Training-to-prediction pipeline | [Code](https://github.com/muzammil5539/Machine-Learning-Engineer-Assessment-Ena-Spotter) · [Case study](https://muzammil-nawaz-khan.vercel.app/projects/freight-rates-predictor) |
| **Steel Defect Detection** | Classifies a steel surface photo into one of six NEU-DET defect types. The model ships as one ONNX file through an S3-compatible bucket and is served by a small FastAPI container. | ONNX model + FastAPI service | [Code](https://github.com/muzammil5539/defect-detection-system) |

### 👁️ Computer vision & medical imaging

| Project | What it does | Result | Links |
| :--- | :--- | :--- | :--- |
| **Neurofusion: 3D Brain Tumor Segmentation** | Final year project: segments brain tumor regions from multi-modal MRI (T1-CE, T2, FLAIR) on BraTS20. Benchmarked 3D U-Net against SegFormer3D, with GradCAM for explainability and FastAPI for serving. | 85%+ Dice · 1st Place COMPPEC 2025 | [Case study](https://muzammil-nawaz-khan.vercel.app/projects/neurofusion-brain-tumor-segmentation) |
| **Luggage Threat Detection** | ANN classifier for potential threats in luggage images. | ANN threat classifier | [Case study](https://muzammil-nawaz-khan.vercel.app/projects/luggage-threat-detection) |
| **License Plate Recognition** | Plate localization with edge detection and a plate isolation step. | Edge-based plate localization | [Case study](https://muzammil-nawaz-khan.vercel.app/projects/license-plate-recognition) |
| **Braille Digits Recognition** | Dot-pattern recognition with noise filtering and contour analysis. | Dot-pattern digit recognition | [Case study](https://muzammil-nawaz-khan.vercel.app/projects/braille-digits-recognition) |
| **Skin Image Segmentation** | Skin lesion segmentation with Connected Component Labeling and post-processing. | Scored with IoU | [Case study](https://muzammil-nawaz-khan.vercel.app/projects/skin-image-segmentation) |
| **Retinal Image Segmentation** | Vessel segmentation with multi-level thresholding and morphology. | Vessel segmentation by thresholding | [Case study](https://muzammil-nawaz-khan.vercel.app/projects/retinal-image-segmentation) |
| **Cat Dog Classification** | CNN models with and without pooling and dropout, comparing regularization. | CNN regularization comparison | [Case study](https://muzammil-nawaz-khan.vercel.app/projects/cat-dog-classification) |

### 🧰 Backend, data & tools

| Project | What it does | Result | Links |
| :--- | :--- | :--- | :--- |
| **ELD Trip Planner** | Plans truck trips against FMCSA hours-of-service rules and draws daily ELD log sheets. Django/DRF API with a React, Leaflet, Nominatim and OSRM frontend. | Live demo | [Live](https://eld-trip-planner-sepia.vercel.app/) · [Code](https://github.com/muzammil5539/eld-trip-planner) · [Case study](https://muzammil-nawaz-khan.vercel.app/projects/eld-trip-planner) |
| **Weather-Aware Truck Routing** | Compares three road routes and picks the safest, scored on the forecast the truck will meet at each checkpoint and on what it carries. React + Django, no API keys, with backup providers for routing, geocoding and forecasts. | 148 tests passing | [Code](https://github.com/muzammil5539/weather-aware-truck-routing) |
| **Fuel Route Optimizer** | Geocoded ~8,150 fuel stations, OSRM routing, an 8-mile corridor filter and a Dijkstra cheapest-fuel plan within a 500-mile range. | Regression-tested | [Code](https://github.com/muzammil5539/django_application) · [Case study](https://muzammil-nawaz-khan.vercel.app/projects/fuel-route-optimizer) |
| **Qadri Traders** | E-commerce website for Qadri Traders, deployed on Vercel. | Live storefront | [Live](https://qadri-traders.vercel.app/) · [Case study](https://muzammil-nawaz-khan.vercel.app/projects/qadri-traders) |
| **Data Pipeline & Integrity System** | Python pipelines that ingest Hikvision NVR logs and clean noisy camera data for HR attendance analytics. | Clean attendance data from NVR logs | [Case study](https://muzammil-nawaz-khan.vercel.app/projects/camera-data-pipeline) |
| **Job Board Search** | Searches Lever, Ashby, Greenhouse, WorkingNomads and RemoteOK from one command, with filterable HTML results, heuristic ATS resume scoring and an answer sheet for application forms. | One command, five boards | [Code](https://github.com/muzammil5539/job-board-search) |
| **Collaborative Docs** | Lightweight collaborative document editor with autosave, .txt/.md/.docx import and viewer/editor sharing. Next.js + Prisma + TipTap. | Rich-text editing with sharing | [Code](https://github.com/muzammil5539/ajaia-collab-docs) |
| **yt-dlp UI** | Local yt-dlp web app with a download queue, scheduler and ffmpeg converter. | Queue + scheduler | [Code](https://github.com/muzammil5539/ytdlp-ui-app) |

---

## 💼 Experience

**Data Trainer** · SME Solutions, Inc. via Deel · Remote · *Aug 2026 – present*
- Create and review detailed prompts and responses used to train AI models across varied topics.
- Evaluate and rank model responses, and test models for inaccuracies and bias in their target domains.

**Junior AI Engineer** · CareCloud (MTBC) · Islamabad · *Jul 2025 – Aug 2026*
- **Claims classification:** production system (CatBoost, XGBoost, AutoGluon) at 95% accuracy across 42,900+ cases, with daily feedback-loop retraining.
- **Denial prediction:** Python resubmission system with a rule-based First-Time Pass Rate module (provider, payer, CPT, ICD), cutting the denial rate from 3.2% to 2.4% and resubmission wait from 2 weeks to 3 days.
- **Orchestration:** n8n workflow acting as a Model Context Protocol (MCP) server for conversation state, prompts and call routing, cutting inference costs 35% through prompt caching.
- **Voice AI front desk:** real-time agent on LiveKit, ElevenLabs, OpenAI and Silero VAD with SIP trunking and human transfer, reducing front-desk handling time by 40%.
- **Data tooling:** Python pipelines ingesting Hikvision NVR logs for HR analytics, plus a FastAPI EDI Viewer for inspecting raw healthcare claim data.

**Software / AI Engineer** · Suidhaga · Remote · *Mar 2022 – Nov 2025*
- Grew from frontend UI to Django backend to full-stack features over 3+ years for an e-commerce business.
- Built ARIMA-family models to forecast product prices from business data.

**Freelance AI Engineer** · Independent · Remote · *Sep 2022 – present*
- Client AI projects, including model training and applied AI application builds.

**AI/ML Research Intern** · Risetech · Rawalpindi/Islamabad · *Jul 2024 – Aug 2024*
- Segmented brain tumor regions from multi-modal MRI on BraTS20; benchmarked 3D U-Net against SegFormer3D (85%+ Dice), with GradCAM for explainability and FastAPI for serving.
- The work became the Neurofusion final year project: 1st Place at COMPPEC 2025 and a Departmental Silver Medal.

---

## 🛠️ Skills

| Area | Tools |
| :--- | :--- |
| **Machine learning** | PyTorch, TensorFlow, Keras, scikit-learn, CatBoost, XGBoost, AutoGluon, Hugging Face |
| **GenAI & agents** | OpenAI API, Anthropic API, RAG, LangChain, LangGraph, CrewAI, AutoGen, MCP, n8n, ChromaDB, FAISS, BM25 |
| **Vision & voice** | OpenCV, SegFormer3D, 3D U-Net, YOLO, GradCAM, LiveKit, ElevenLabs, Silero VAD |
| **Backend & infra** | Python, Rust, C++, SQL, FastAPI, Django / DRF, Next.js, React, Docker, Kubernetes, CI/CD |

---

## 🎓 Education & honours

**B.E. Computer Engineering** · National University of Sciences and Technology ([NUST](https://nust.edu.pk)) · Islamabad · *2021 – 2025* · CGPA 3.25
- Final year project: Neurofusion, 3D brain tumor segmentation on multi-modal MRI (SegFormer3D, BraTS20).
- 🏆 1st Place, COMPPEC 2025 · 🥈 Departmental Silver Medal

---

## 📜 Certifications

- IBM AI Engineering Professional Certificate · IBM (Coursera)
- IBM Generative AI Engineering Professional Certificate · IBM (Coursera)
- IBM Deep Learning with PyTorch, Keras and TensorFlow · IBM (Coursera)
- IBM RAG and Agentic AI · IBM (Coursera)
- Generative AI Engineering with LLMs · IBM (Coursera)
- Building GenAI Applications and Agents · Coursera
- Large Language Model Operations (LLMOps) · Duke University (Coursera)
- RAG for Generative AI Applications · Coursera
- Modern Data Strategy for Enterprise Generative AI · Fractal (Coursera)
- Informed Clinical Decision Making using Deep Learning · University of Glasgow (Coursera)
- Complete Modern C++ (C++11/14/17) · Packt

Certificate PDFs are on my [portfolio](https://muzammil-nawaz-khan.vercel.app/).

---

## ✍️ Writing

- [Platonic Representations, Proven? A Practical Reading of the JEPA Paper](https://muzammil-nawaz-khan.vercel.app/blog/platonic-representation-jepa) · Nov 2026
- [The Paradigm Shift in AI Evaluation: Moving from Knowledge Retrieval to Agentic Execution](https://muzammil-nawaz-khan.vercel.app/blog/ai-evaluation-paradigm-shift) · Jun 2026
- [The Anatomy of LLMs: From Dense Attention to Sparse Mixture of Experts](https://muzammil-nawaz-khan.vercel.app/blog/anatomy-of-llms) · Jun 2026
- [The Convergence of Evolutionary Algorithms and Large Language Models](https://muzammil-nawaz-khan.vercel.app/blog/evolutionary-algorithms-llms) · Jun 2026
- [The Linguistic Paradigm Shift: Decoupling Memory from Time in Deep Learning](https://muzammil-nawaz-khan.vercel.app/blog/linguistic-paradigm-shift) · Aug 2025

[All posts](https://muzammil-nawaz-khan.vercel.app/blog) · [RSS](https://muzammil-nawaz-khan.vercel.app/feed.xml)

---

## 📊 GitHub stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=muzammil5539&show_icons=true&theme=radical&hide_border=true&count_private=true" alt="Muzammil's GitHub stats" />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=muzammil5539&theme=radical&hide_border=true" alt="Muzammil's GitHub streak" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=muzammil5539&layout=compact&theme=radical&hide_border=true" alt="Top languages" />
</p>

---

## 📫 Let's connect

I'm open to AI engineering roles, remote work and relocation, and collaboration on open-source AI tooling.

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-000000?style=for-the-badge&logo=vercel)](https://muzammil-nawaz-khan.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/mnk539)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mnk.7muzammil86@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github)](https://github.com/muzammil5539)
