# Hi, I'm Vanshaj 👋

**R&D / Instrumentation Software Engineering | Python · PyVISA/SCPI · OPC-UA**

I design and build software for instrumentation and test systems — driver abstractions, protocol layers, and automation frameworks that make lab hardware programmable, testable, and hardware-agnostic. Currently in my final year, aiming for R&D / software engineering roles in test & measurement.

---

### 🔧 What I've built

**IRIS — Instrument-agnostic Real-time Interface Suite**
- Generalized driver-abstraction framework for lab instruments, modeled loosely on the IVI class-driver pattern, so acquisition software isn't hardwired to a single device
- Modular architecture: core driver interface, SCPI protocol layer over PyVISA, an auto-discovery instrument registry (via `*IDN?`), and a PySide6 + pyqtgraph live dashboard with hot-swappable drivers
- Real capacitance-bridge driver alongside simulated and replay drivers, so the suite can be tested and demoed without physical hardware
- Full pytest suite covering protocol, drivers, and registry behavior
- In progress: an OPC-UA bridge (via `asyncua`) to expose live measurement data as a second output alongside CSV logging

**MEMS – Metrology Experiment Management System**
- FastAPI + SQLAlchemy backend for managing research projects, experiments, datasets, and analysis
- Relational schema: Projects → Experiments → Datasets → Analysis

---

### 🧰 Toolbox

`Python` `PyVISA` `SCPI` `OPC-UA (asyncua)` `PySide6` `pyqtgraph` `pytest` `FastAPI` `SQLAlchemy` `Pydantic` `Pandas/NumPy` `Modular/Driver Architecture`

---

### 📫 Reach me

[LinkedIn](https://linkedin.com/in/vanshaj-verma-538b39197) · [X/Twitter](https://twitter.com/vanshajverma60)
