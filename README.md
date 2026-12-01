# Nicolás Vargas

**AI engineer working on LLM agents, automation and the infrastructure that keeps them running.**
Computer Engineering at UPTP (Paraguay), exchange student at NTUST in Taipei until July 2027.

I have shipped Python to production since 2021. Right now I build two kinds of agent systems: ones that serve real small businesses over WhatsApp, and ones I stress-test until they break so I can measure why. My capstone research measures how an LLM agent that drives Ghidra through MCP falls apart under code obfuscation, and how to bring it back.

[LinkedIn](https://www.linkedin.com/in/nicol%C3%A1s-vargas-41bb67253/) · [Blog](https://medium.com/@navo2104) · navo2104@gmail.com

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nicolasvargaszz/nicolasvargaszz/output/pacman-contribution-graph-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nicolasvargaszz/nicolasvargaszz/output/pacman-contribution-graph.svg">
  <img alt="Pac-Man eating my GitHub contribution graph" src="https://raw.githubusercontent.com/nicolasvargaszz/nicolasvargaszz/output/pacman-contribution-graph.svg">
</picture>

## Featured work

### [Agentic malware analysis vs. obfuscation](https://github.com/nicolasvargaszz/agentic-malware-analysis-vs-obfuscation)
Capstone research at NTUST. An LLM orchestrator with subagents analyzes binaries through Ghidra (headless or over MCP, behind an allow-list proxy) and has to cite evidence for every capability it claims. Across 2,858 measured runs, control-flow flattening drops a 7B model's F1 from 0.89 to 0.00. Our deobfuscation layer brings the same model back to 0.49, and a 14B or 32B model to 0.65. Once the layer is in, the 32B model stops beating the 14B one.

`LLM agents` `MCP` `Ghidra` `Ollama` `LLM evaluation` `Python`

<a href="https://github.com/nicolasvargaszz/agentic-malware-analysis-vs-obfuscation"><img src="https://raw.githubusercontent.com/nicolasvargaszz/agentic-malware-analysis-vs-obfuscation/main/docs/figures/f1_by_level_en.png" alt="F1 by obfuscation level" width="640"></a>

### [Autobots](https://github.com/nicolasvargaszz/autobots)
WhatsApp lead-qualification agent for small businesses in Paraguay. A FastAPI + Redis service debounces fragmented messages, deduplicates webhook retries and forwards one payload to n8n, where an LLM (Azure OpenAI or Gemini, switchable by config) classifies intent, writes conversation memory to a Notion CRM and hands hot leads to a human over Telegram. Built for paying clients: a dead-letter queue with exponential backoff, out-of-band alerts that still fire when n8n is down, per-client latency metrics, a fail-closed admin API, and CI with lint and tests.

`FastAPI` `Redis` `n8n` `Docker` `DigitalOcean` `agentic workflows`

<a href="https://nicolasvargaszz.github.io/autobots/"><img src="https://raw.githubusercontent.com/nicolasvargaszz/autobots/main/docs/images/landing.jpg" alt="Autobots landing page" width="640"></a>

### [Uendi RAG](https://github.com/nicolasvargaszz/itti_academy)
RAG proposal for the customer-service chatbot of a Paraguayan digital bank (itti academy GenAI program). It scrapes 561 help-center articles, indexes 597 chunks in ChromaDB with local sentence-transformers embeddings, and answers with Llama 3.1 on Groq, citing the source article.

`RAG` `ChromaDB` `vector search` `Llama 3.1` `web scraping`

### [Gym Coach IA](https://github.com/nicolasvargaszz/Embedded-systems)
TinyML gym coach for the NTUST Embedded Systems course. YOLOv8n-pose runs on a Grove Vision AI V2 camera, joint angles are turned into rep counts, and an Edge Impulse classifier recognizes the exercise.

`TinyML` `edge AI` `pose estimation` `Edge Impulse`

### Earlier ML work
- **Demand forecasting** for a Paraguayan textile company: sales and stock forecasts per product with Prophet, following CRISP-DM (client data, repository private).
- [Leukemia classifier](https://github.com/nicolasvargaszz/acute-lymphoblastic-leukemia-classifier): Flask app that classifies acute lymphoblastic leukemia cell images into 4 subtypes.
- [Spotify churn predictor](https://github.com/nicolasvargaszz/DataScience_finalproject): Dockerized pipeline that pulls my own Spotify data and predicts which songs leave my rotation.

## Experience

- **Data Analyst, People Analytics** (2021 to present). Automated recurring HR reports in Python and reconciled payroll and social-security data across systems.
- **Data Scientist Intern** at CLT @ Banco Continental (3 months). ML models and analysis for one of Paraguay's largest private banks.
- **Independent Data Science & ML thesis tutor** (Apr 2023 to Dec 2025). Mentored 15 university students through their ML theses, debugging their data pipelines and models.
- **Data Analyst** at NEXTER S.A. (Nov 2022 to Jun 2023). Reporting and analysis with Python and BI tools.

## Stack

**AI and LLMs:** LLM agents, MCP, RAG, ChromaDB, sentence-transformers, Ollama, Azure OpenAI, Gemini, prompt engineering, LLM evaluation
**ML:** PyTorch, TensorFlow, scikit-learn, OpenCV, Prophet, TinyML
**Backend and infra:** Python, FastAPI, Redis, n8n, Docker, DigitalOcean, Azure, GitHub Actions, Linux
**Data:** SQL Server, MySQL, SQLite, Pandas, Power BI
**Also:** C/C++, JavaScript, TypeScript

## Certifications

- NVIDIA Deep Learning Institute: Building LLM Applications With Prompt Engineering (2026)
- GenAI Development Program, itti (Grupo ueno), 2026: LLMs, RAG with vector databases, spec-driven development, observability
- Data Science Course, Penguin Academy, 2024
- Statistics for Data Science & Data Visualization, MicroStrategy, 2022
- Programming Bootcamp, Penguin Academy, 2022

**Languages:** Spanish and Guaraní (native), English (advanced), German (intermediate), Mandarin (basic)

Open to AI engineering internships in Taiwan now, and to remote roles from July 2027.
