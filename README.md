# Abhinav Lenkala

**Software engineering · Applied machine learning · Data engineering**
Northeastern University · Artificial Intelligence and Business · Software Engineering Foundations (SWEF), Fall 2026

[![LinkedIn](https://img.shields.io/badge/LinkedIn-abhinav--lenkala-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhinav-lenkala/)

I build end-to-end systems that turn raw data into measurable, reproducible results: the pipeline that
collects the data, the model, the automation that keeps it running, and the page that shows whether it
worked. I care most about evaluation: out-of-sample tests, honest error bars, and reporting the ideas
that failed.

---

## Featured projects

### [TaBet](https://github.com/26lenkalaa/TaBet): Premier League forecasting vs the betting market
*Machine learning · full stack* · [Live site](https://ta-bet-ml-model-edition.vercel.app)

| **0.008** | **~50%** | **20** | **every 30 min** |
| :---: | :---: | :---: | :---: |
| log-loss gap to closing market odds (2024–26) | smaller gap than a results-only baseline | pre-registered experiments | automated forecast logging |

- Two-stage model: Dixon-Coles team strength, then a Poisson regression on opponent-adjusted xG and the
  starting XI. The market odds are only the benchmark, never an input.
- Pre-registered experiments with fixed decision rules and a data ledger that stops any test season
  being reused. Every result is published with its 95% interval, including the ideas that
  failed.
- A GitHub Actions logger saves forecasts 24 hours before kickoff, and again with confirmed lineups just
  before kickoff, into append-only logs. That makes the live evaluation free of hindsight.
- **My part:** the Premier League model and experiments, the logging and data pipelines (FPL, API-Football,
  Supabase), the Express API and the site's match, research and notebook pages. Teammates built the NFL
  and NBA sections.

`Python` `pandas` `NumPy` `SciPy` `pytest` `GitHub Actions` `PostgreSQL / Supabase` `Node.js / Express` `JavaScript` `Vercel`

### [CVC Spectrum Analysis](https://github.com/26lenkalaa/Critical-Vesicle-Concentration-Analysis-Through-ML-Model): automated lab-data pipeline
*Scientific computing · data engineering*

- Finds the critical vesicle/micelle concentration in plate-reader absorbance spectra by detecting the
  breakpoint in a ratiometric dye signal. It began as a script I wrote in a university research lab in
  high school to replace manual peak-picking, and I later rebuilt it after testing its assumptions
  against real data.
- A configurable pipeline: declarative YAML plate maps, replicate and control handling, and R²-based
  breakpoint detection that matches the lab's method. It writes reports and plots automatically.
- Tested a supervised alternative (logistic regression, leave-one-out CV, ~80% on 20 labelled wells)
  against the confirmed breakpoints, and documented why it doesn't replace the R² method yet.

`Python` `NumPy` `SciPy` `pandas` `scikit-learn` `matplotlib` `YAML`

### [WaterTracker](https://github.com/26lenkalaa/WaterTracker): local-first iMessage assistant for macOS
*Systems · application development*

| **317 ms → 37 ms** | **284** |
| :---: | :---: |
| CLI command latency after lazy-loading the SDK (−88%) | unit tests, checked by mutation testing |

- Texts reminders through Messages and reads the replies from the local `chat.db` with SQLite. It parses
  free-text answers like "drank 500ml and a bottle at the gym", with an optional LLM parser and a
  deterministic fallback.
- Runs as a macOS LaunchAgent that restarts itself, with a `doctor` command that diagnoses the two
  macOS permissions it needs. Standard library only, no server and no account.

`Python` `SQLite` `macOS LaunchAgents` `AppleScript` `unittest`

---

## Technical skills

| Area | Tools |
| --- | --- |
| **Languages** | Python, JavaScript, SQL, HTML/CSS |
| **ML & statistics** | pandas, NumPy, SciPy, scikit-learn; Poisson/GLM models, backtesting, bootstrap confidence intervals |
| **Data & backend** | PostgreSQL, Supabase, Node.js, Express, REST APIs |
| **Infrastructure & testing** | GitHub Actions, Vercel, Git, pytest, unittest |
