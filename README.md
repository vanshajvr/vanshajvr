# Hi, I'm Vanshaj 👋

**Data & Product Analytics · Applied AI | Python · SQL · FastAPI**

I turn messy real-world data into things people can actually use: dashboards, alerts, and small AI-powered tools. Final-year Instrumentation & Control Engineering student at NSUT (graduating 2027), looking for **data analyst, product analyst, and applied-AI roles**. A summer internship at CSIR-NPL, India's national metrology institute, is where I picked up the habit of checking data carefully before trusting it.

---

## 📊 Selected work

### [aqi-sql](https://github.com/vanshajvr/aqi-sql): Delhi air quality analysis · [live](https://aqi-sql.onrender.com/)
- SQL-first analysis of CPCB data: 2015–2020 station history (37 stations, ~36,000 daily readings) plus a live "right now" view from CPCB's API
- Joins weather and NASA fire-detection data; includes a rule-based next-day "bad air tomorrow" alert
- FastAPI backend, Plotly and MapLibre dashboard, CI/CD, deployed on Render
- Next: extending the analysis beyond Delhi to more states

### [TalentScout](https://github.com/vanshajvr/TalentScout): AI hiring assistant · [live](https://talentscout-n2bb.onrender.com)
- Resume parsing → LLM-generated technical and behavioral interview → recruiter dashboard
- Deterministic state machine controls the flow; the LLM only extracts fields and generates questions, behind a provider-agnostic interface (Groq in production, Ollama locally)
- Multi-tenant with org isolation and role-based access; FastAPI, SQLAlchemy, PostgreSQL (Neon), pytest suite in progress

### American Express Product Analytics Track: semi-finalist
- Analyzed clickstream and behavioral data on customer offer interactions with Python and pandas
- Cleaned and validated raw records, then answered 6 business questions on conversion rate, spend-based segmentation, and engagement

### Engineering background
- **IRIS**: instrument-agnostic driver framework (PyVISA/SCPI, OPC-UA bridge, live PySide6 dashboard), built from my CSIR-NPL internship work → [iris-lab](https://github.com/vanshajvr/iris-lab)
- **MEMS**: FastAPI + SQLAlchemy backend for managing research experiments, datasets, and analysis

---

## 🧰 Toolbox

`Python` `SQL (PostgreSQL)` `pandas` `NumPy` `Plotly` `FastAPI` `SQLAlchemy` `Pydantic` `pytest` `LLM APIs (Groq)` `Docker` `PyVISA/SCPI` `OPC-UA`

## 🔭 Currently

- Building up product-analytics fundamentals: funnels, retention/cohorts, A/B testing
- Growing aqi-sql into a multi-state analysis

## 📫 Reach me

[LinkedIn](https://www.linkedin.com/in/vanshaj-verma-538b39197) · [X/Twitter](https://x.com/vanshajverma60)
