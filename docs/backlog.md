\# 🐞 Bug Hunter Bot – Backlog



\## 🧩 Epic 1: Project Setup \& Architecture

\- \[ ] 1.1 Define project goals and scope

\- \[x] 1.2 Finalize open-source tech stack

\- \[x] 1.3 Create architecture diagram

\- \[ ] 1.4 Set up repo structure (FastAPI + Streamlit)

\- \[ ] 1.5 Configure Poetry, Docker, and GitHub Actions



\## 🧠 Epic 2: Static Analysis Engine

\- \[ ] 2.1 Integrate Bandit for Python security scanning

\- \[ ] 2.2 Integrate Semgrep with custom rules

\- \[ ] 2.3 Build AST parser for inline bug mapping

\- \[ ] 2.4 Normalize scan results into unified schema



\## 🤖 Epic 3: LLM Integration

\- \[ ] 3.1 Set up Ollama with local models (CodeLlama, StarCoder)

\- \[ ] 3.2 Design bug detection prompt templates

\- \[ ] 3.3 Build LangChain agent to analyze code contextually

\- \[ ] 3.4 Parse LLM output into actionable suggestions



\## 🔌 Epic 4: GitHub Integration

\- \[ ] 4.1 Set up webhook listener for PR events

\- \[ ] 4.2 Fetch PR diff and file contents via GitHub API

\- \[ ] 4.3 Post inline comments with bug suggestions

\- \[ ] 4.4 Store scan metadata in PostgreSQL



\## 📊 Epic 5: Streamlit Dashboard

\- \[ ] 5.1 Build Scan Viewer with severity filters

\- \[ ] 5.2 Add LLM Reasoning Panel with feedback buttons

\- \[ ] 5.3 Create Manual Scan page (upload code, run scan)

\- \[ ] 5.4 Display scan history and GitHub links



\## 🧪 Epic 6: Testing \& CI

\- \[ ] 6.1 Write unit tests for scan runners

\- \[ ] 6.2 Mock GitHub API for integration tests

\- \[ ] 6.3 Add coverage reporting and CI pipeline



\## 🏁 Milestones

\- MVP Backend: Epics 1–4 → Target: Aug 25

\- MVP Dashboard: Epics 5–6 → Target: Aug 30

\- First PR Scan: End-to-end flow → Target: Sep 2

\- OSS Launch Prep: Docs, polish → Target: Sep 5

