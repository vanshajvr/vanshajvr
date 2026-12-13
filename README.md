# Hi, I'm Vanshaj 👋
 
**Data & Product Analytics | SQL · Python · FastAPI**
 
I turn messy real-world data into answers people can act on, and I say how far those answers can be trusted. Final-year Instrumentation & Control Engineering student at NSUT (graduating 2027), looking for **data analyst and product analyst roles**. A summer internship at CSIR-NPL, India's national metrology institute, is where I picked up the habit of checking data carefully before trusting it.
 
---
 
## 📊 Selected work
 
### [Parakh](https://github.com/vanshajvr/parakh): practise investing with fake money · [live](https://parakh-bi78.vercel.app/) · [case study](https://github.com/vanshajvr/parakh/blob/main/docs/parakh-case-study.pdf)
*Product thinking + experiment discipline*
- Set out to predict which stocks would beat the NIFTY 50. Under rules fixed before testing, a one-line rule matched a 15-feature LightGBM model, and neither reliably beat a coin flip on held-back data
- Changed the product in response: a market replay game for beginners, plus stock signals that show their own track record (English and Hindi)
- SQL analysis of that record showed the "stronger edge" label did *worse* than "slight edge", so I dropped it
- Documented with a [PRD](https://github.com/vanshajvr/parakh/blob/main/docs/PRD.md), [decision log](https://github.com/vanshajvr/parakh/blob/main/docs/decisions.md) and [model card](https://github.com/vanshajvr/parakh/blob/main/docs/model-card.md); React, FastAPI, Postgres
 
### [aqi-sql](https://github.com/vanshajvr/aqi-sql): Delhi air quality, 2015–2026 · [live](https://aqi-sql.onrender.com/) · [findings](https://github.com/vanshajvr/aqi-sql/blob/main/FINDINGS.md)
*SQL analytics on messy data*
- 28 SQL queries over ~120,000 days of sensor data, joined to weather and NASA fire counts
- Found and handled sensor faults, wrong units and a gap of over two years in one source
- On 88% of December days PM2.5 was "Very Poor" or worse, yet December is only 8–18% above what its weather alone predicts
- Chose a "bad air tomorrow" alert rule on precision vs recall: it warned before 69% of pollution spells on years it wasn't tuned on, and I report where it later failed
 
### [TalentScout](https://github.com/vanshajvr/TalentScout): AI-assisted first-round hiring · [live](https://talentscout-n2bb.onrender.com)
*Applied AI with measurable output*
- Resume parsing → adaptive 17-question assessment → ranked, explainable shortlist
- LLMs read documents, write questions and grade short answers; fit scores and rankings are rule-based, and recruiters can override AI grades
- Built an evaluation harness for extraction accuracy, hallucinations and grader language bias (synthetic test set)
- Multi-tenant with role-based access; FastAPI, PostgreSQL, pytest, CI
 
### American Express Product Analytics Track: semi-finalist
- Analyzed clickstream and behavioral data on customer offer interactions with Python and pandas
- Cleaned and validated raw records, then answered 6 business questions on conversion rate, spend-based segmentation and engagement
 
### Engineering background
- **IRIS**: instrument-agnostic driver framework (PyVISA/SCPI, OPC-UA bridge, live PySide6 dashboard), built from my CSIR-NPL internship work → [iris-lab](https://github.com/vanshajvr/iris-lab)
- **MEMS**: FastAPI + SQLAlchemy backend for managing research experiments, datasets and analysis
 
---
 
## 🧰 Toolbox
 
**Analysis:** `SQL (PostgreSQL, SQLite)` `window functions & CTEs` `Python` `pandas` `NumPy` `Plotly`
**Building:** `FastAPI` `SQLAlchemy` `Pydantic` `pytest` `Docker` `GitHub Actions` `LLM APIs (Groq)`
**Instrumentation:** `PyVISA/SCPI` `OPC-UA`
 
## 🔭 Currently
 
- Building up product-analytics fundamentals: funnels, retention/cohorts, A/B testing
 
## 📫 Reach me
 
[LinkedIn](https://www.linkedin.com/in/vanshajverma60/) · [X/Twitter](https://x.com/vanshajverma60)
 
