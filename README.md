# Nicolás Vargas

**AI engineer working on LLM agents, automation and the infrastructure that keeps them running.**
Computer Engineering at UPTP (Paraguay), exchange student at NTUST in Taipei until July 2027.

I have shipped Python to production since 2021. I build LLM agents for real businesses and stress-test them until I can measure why they break.

[LinkedIn](https://www.linkedin.com/in/nicol%C3%A1s-vargas-41bb67253/) · [Blog](https://medium.com/@navo2104) · navo2104@gmail.com

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nicolasvargaszz/nicolasvargaszz/output/pacman-contribution-graph-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nicolasvargaszz/nicolasvargaszz/output/pacman-contribution-graph.svg">
  <img alt="Pac-Man eating my GitHub contribution graph" src="https://raw.githubusercontent.com/nicolasvargaszz/nicolasvargaszz/output/pacman-contribution-graph.svg">
</picture>

## Featured work

### [Agentic malware analysis vs. obfuscation](https://github.com/nicolasvargaszz/agentic-malware-analysis-vs-obfuscation)
NTUST capstone. An LLM orchestrator with subagents drives Ghidra (headless or via MCP) and must cite evidence. Across 2,858 runs, control-flow flattening drops a 7B model's F1 from 0.89 to 0.00; our deobfuscation layer restores 0.49, or 0.65 with 14B/32B models.

`LLM agents` `MCP` `Ghidra` `Ollama` `LLM evaluation` `Python`

<a href="https://github.com/nicolasvargaszz/agentic-malware-analysis-vs-obfuscation"><img src="https://raw.githubusercontent.com/nicolasvargaszz/agentic-malware-analysis-vs-obfuscation/main/docs/figures/f1_by_level_en.png" alt="F1 by obfuscation level" width="640"></a>

### [Autobots](https://github.com/nicolasvargaszz/autobots)
WhatsApp lead-qualification agent for Paraguayan small businesses: a FastAPI + Redis buffer feeds n8n, where an LLM classifies intent, updates a Notion CRM and hands hot leads to a human. Production-grade: dead-letter queue, per-client latency metrics.

`FastAPI` `Redis` `n8n` `Docker` `DigitalOcean` `agentic workflows`

### [Uendi RAG](https://github.com/nicolasvargaszz/itti_academy)
RAG chatbot for a Paraguayan digital bank's help center: 561 scraped articles, 597 ChromaDB chunks, Llama 3.1 answers with sources.

`RAG` `ChromaDB` `vector search` `Llama 3.1` `web scraping`

### [Gym Coach IA](https://github.com/nicolasvargaszz/Embedded-systems)
TinyML gym coach: pose estimation on a Grove Vision AI V2 camera counts reps, and an Edge Impulse classifier recognizes the exercise.

`TinyML` `edge AI` `pose estimation` `Edge Impulse`

## Experience

- **HR Data & Automation Assistant** (freelance, Oct 2021 to present). Automated HR reporting in Python; took AI automations to production.
- **Data Scientist Intern** at CLT @ Banco Continental (3 months). ML models and analysis for one of Paraguay's largest private banks.
- **Independent Data Science & ML thesis tutor** (Apr 2023 to present). Mentored 15 university students through ML theses.
- **Data Analyst** at NEXTER S.A. (Nov 2022 to Jun 2023). Reporting and analysis with Python and BI tools.

**Stack:** Python, LLM agents, MCP, RAG, FastAPI, Redis, n8n, Docker, PyTorch, scikit-learn, OpenCV, ChromaDB, Azure, SQL

**Certification:** NVIDIA Deep Learning Institute: Building Agentic AI Applications with LLMs (2026)

Open to AI engineering internships in Taiwan now and remote roles from July 2027.
