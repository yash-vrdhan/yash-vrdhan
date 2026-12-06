<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0e75b6,100:7c3aed&height=190&section=header&text=Yash%20Singh&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=AI%20Engineer%20%C2%B7%20Agentic%20AI%20%C2%B7%20RAG%20%C2%B7%20Knowledge%20Graphs&descAlignY=58&descSize=18" width="100%" alt="Yash Singh banner" />

<p align="center">
  <a href="https://readme-typing-svg.demolab.com">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=7C3AED&center=true&vCenter=true&width=700&lines=Building+enterprise+GenAI+%26+multi-agent+systems;Agentic+RAG+%C2%B7+Knowledge+Graphs+%C2%B7+LLM+Evaluation;Shipping+AI+services+on+Azure+AKS+%26+Google+Cloud+Run;Vector+search+engines+from+scratch+in+C%2B%2B+%2F+WASM" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://linkedin.com/in/yash-singh14"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:yashs3326@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://twitter.com/yash_Vrdhn"><img src="https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white" alt="Twitter" /></a>
  <img src="https://komarev.com/ghpvc/?username=yash-vrdhan&label=Profile%20views&color=7c3aed&style=for-the-badge" alt="Profile views" />
</p>

---

## 👨‍💻 About me

```python
class YashSingh:
    role     = "AI Software Engineer @ Cognida.ai (Hyderabad)"
    focus    = ["Agentic workflows", "Multi-agent orchestration", "RAG & multimodal retrieval", "Knowledge graphs"]
    stack    = ["Python", "FastAPI", "LangGraph", "AutoGen", "Google ADK", "Azure AI", "Kubernetes"]
    building = ["A.G.E.N.T.", "Lattice", "GhostChat", "Aetheria"]
    mindset  = "Reliable, explainable, grounded AI that survives production"
```

- 🏢 ~2 years building enterprise Generative AI, from intern to AI Software Engineer at **Cognida.ai**
- 🧠 Day to day: agentic RAG, temporal knowledge graphs, LLM evaluation, AI service deployment
- 🔭 Side projects: a from-scratch vector search engine, an encrypted P2P terminal chat, and a 3D focus workspace
- 💬 Ask me about **LangGraph, AutoGen, Google ADK, Azure AI Search / OpenAI / Foundry, Microsoft Graph, FastAPI, AKS**
- 📫 **yashs3326@gmail.com**

---

## 💼 What I've shipped at work

| Area | Impact |
| --- | --- |
| 🕸️ **Temporal Knowledge Graph** | Designed an incremental system that turns heterogeneous unstructured data into semantic graphs, with continuous updates and knowledge-based reasoning |
| ⚡ **Assist V3 RAG platform** | Added agentic retrieval and multimodal (image and audio) I/O. Chat time-to-first-token dropped from **~14s to 5–6s** |
| 🏛️ **Enterprise knowledge management** | Built a client platform on Azure AI Search, Azure OpenAI, Azure AI Foundry and Microsoft Graph, with LangGraph-orchestrated grounded retrieval |
| ☸️ **AI service deployment** | Maintain Kubernetes manifests and deployment pipelines on **AKS**, with structured logging and latency and error monitoring |
| 🤖 **Multi-agent code generation** *(internship)* | Built developer and tester agents on **Microsoft AutoGen** to automate code generation and validation |
| 🎤 **AI interview platform** *(internship)* | LLM-driven generation, evaluation and scoring of context-aware interview questions |

---

## 🚀 Featured projects

### 🏛️ [A.G.E.N.T.](https://github.com/PranayBhatnagar/A.G.E.N.T.): Autonomous Government Evaluation & Notification Tool
> Multi-agent governance and compliance platform for auditing government procurement invoices.

- Google ADK orchestration: **Sequential** workflow with a **Parallel** validation and research stage (**30–40% faster**)
- Extraction, validation, research, scoring and report-writing agents, each exposing its reasoning for a full evidence trail
- Two-step validation: **6 deterministic GST checks** plus **GFR policy RAG** on ChromaDB. Final verdict is APPROVE, REJECT or REVIEW_REQUIRED
- Stack: `Python` `Google ADK` `Gemini` `ChromaDB` `FastAPI` `PostgreSQL` `Streamlit` `Cloud Run`

### 🔎 [Lattice](https://github.com/yash-vrdhan/lattice): Vector search engine in C++17 → WebAssembly
> Semantic search over private documents in the browser, with no server and no API key. [**Live demo**](https://yash-vrdhan.github.io/lattice/)

- Exact (Flat) index as ground truth plus an **HNSW** index, behind swappable Collection, Storage and SearchEngine layers
- On SIFT 100k (k=10): **HNSW hits 0.998 recall@10 at 14.9× the Flat QPS**, and 0.923 recall at **51×**
- The WASM build is ~**93 KB gzipped**, with benchmarks and ablations documented in the repo
- Stack: `C++17` `CMake` `WebAssembly` `HNSW` `Catch2` `GitHub Actions`

### 👻 [GhostChat](https://github.com/yash-vrdhan/ghostchat): LAN-first end-to-end encrypted P2P terminal messenger
> Distributed systems meets applied cryptography, in a Textual TUI.

- **Curve25519 / XSalsa20-Poly1305** encrypted DMs, **Ed25519**-signed messages, and **TOFU** key pinning
- UDP LAN peer discovery, persistent TCP sessions, length-prefixed framing with a DoS guard, and an **epidemic gossip protocol** for group channels
- Stack: `Python` `PyNaCl` `Textual` `asyncio` `Poetry`

### 🌲 [Aetheria](https://github.com/yash-vrdhan/Aetheria_workspace): 3D virtual forest workspace · [**Live demo**](https://yash-vrdhan.github.io/Aetheria_workspace/)
> A focus sanctuary with 3D realms, weather, ambient soundscapes, Pomodoro, Kanban, notes and an AI copilot.

- Stack: `React 19` `Vite` `three.js` `React Three Fiber` `GSAP` `Web Audio`

### 🧰 [apicrafter](https://github.com/yash-vrdhan/apicrafter): Postman-style API client for the terminal
> Collections, environments with `{{VARIABLES}}`, request history and replay, assertions and an interactive mode. `pip install apicrafter-cli`

- Stack: `Python` `httpx` `Rich`

<details>
<summary><b>📦 Earlier projects</b></summary>

- [**Poshan / Tripti**](https://github.com/yash-vrdhan/Poshan-food_prediction): Python ML model for hostel meal demand prediction to cut food waste
- [**Way2Heal**](https://github.com/yash-vrdhan/HealthCareSite): MERN healthcare site with REST APIs
- [**EcoGuard**](https://github.com/Janvee-S/EcoGuard) and [dashboard](https://github.com/yash-vrdhan/EcoGuardDashboard): hackathon project

</details>

---

## 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,fastapi,cpp,azure,kubernetes,docker,gcp,postgres,mongodb,redis,react,vite,githubactions,git,linux&perline=8" alt="Tech stack icons" />
</p>

| | |
| --- | --- |
| **Generative & agentic AI** | Multi-agent systems · Agentic RAG · Tool/function calling · Multimodal AI · Knowledge graphs · LLM evaluation · Guardrails |
| **Frameworks** | LangGraph · Microsoft AutoGen · LangChain · Google ADK · Agno · Transformers |
| **Azure & Microsoft** | Azure OpenAI · Azure AI Search · Azure AI Foundry · Microsoft Graph · AKS |
| **Retrieval & data** | ChromaDB · Embeddings · Hybrid retrieval · PostgreSQL · MongoDB · Redis · CouchDB |
| **Backend & infra** | FastAPI · REST · WebSockets · Docker · Kubernetes · Cloud Run · CI/CD · LLMOps |

---

## 📊 GitHub stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=yash-vrdhan&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=yash-vrdhan&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com/?user=yash-vrdhan&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</p>

---

## 🎓 Education, certifications & achievements

- 🎓 **B.E. Computer Science Engineering**, Chandigarh University (2021–2025), CGPA **8.54**
- 📜 IBM Full Stack Software Developer (2023) · NPTEL "Social Network" ELITE certificate, IIT Madras (2024)
- 🏆 Winner, **Impact-a-Thon 2024** (24-hour hackathon, IIIT Delhi, 50+ teams)
- 🏆 Top 12 of 200+ teams, **DevCreate Hackathon** (Google Developer Group Jalandhar)
- 📄 First author of the Scopus-indexed paper *"Research on Ethical Hacking"* (cited by 10+ academics) · presented at ComNet 2022

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,100:0e75b6&height=100&section=footer" width="100%" alt="footer" />
