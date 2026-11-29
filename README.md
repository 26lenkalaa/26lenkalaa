# Abhinav Lenkala

**Software engineering · Applied machine learning · Data engineering**<br>
Northeastern University · Artificial Intelligence and Business · Class of 2030

[![LinkedIn](https://img.shields.io/badge/LinkedIn-abhinav--lenkala-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhinav-lenkala/)

I build end-to-end systems that turn raw data into measurable, reproducible results: the pipeline that
collects the data, the model, the automation that keeps it running, and the page that shows whether it
worked. My focus is rigorous evaluation, reproducibility and measurable performance.

---

## Featured projects

### [TaBet](https://github.com/26lenkalaa/TaBet): Premier League forecasting vs the betting market
*Machine learning · full stack* · [Live site](https://ta-bet-ml-model-edition.vercel.app)

| **~50%** | **0.008** | **20** | **4,000+** | **247** |
| :---: | :---: | :---: | :---: | :---: |
| smaller gap to market odds than a results-only baseline | remaining log-loss gap to closing odds (2024–26) | pre-registered experiments | Premier League matches modelled (2015–) | automated tests |

<a href="https://ta-bet-ml-model-edition.vercel.app/matches.html"><img src="assets/tabet-matches.png" alt="TaBet match explorer: forecast probabilities next to the market for an upcoming match" width="640"></a>

- Two-stage model: Dixon-Coles team strength, then a Poisson regression on opponent-adjusted xG and the
  starting XI. The market odds are only the benchmark, never an input.
- Pre-registered experiments with fixed decision rules, and a data ledger that tracks and restricts
  reuse of held-out evaluation seasons. Every result is published with its 95% interval, including the ideas that
  failed.
- A GitHub Actions logger checks every 30 minutes and saves forecasts 24 hours before kickoff, and again
  with confirmed lineups just before kickoff, into append-only logs. That supports prospective
  evaluation without retrospective forecast revisions.
- **My part:** the Premier League model and experiments, the logging and data pipelines (FPL, API-Football,
  Supabase), the Express API and the site's match, research and notebook pages. Teammates built the NFL
  and NBA sections.

`Python` `pandas` `NumPy` `SciPy` `pytest` `GitHub Actions` `PostgreSQL / Supabase` `Node.js / Express` `JavaScript` `Vercel`

### [CVC Spectrum Analysis](https://github.com/26lenkalaa/Critical-Vesicle-Concentration-Analysis-Through-ML-Model): absorbance-spectrum analysis
*Scientific computing · data engineering*

<img src="assets/cvc-series.png" alt="Pipeline output: absorbance ratio across a dilution series, with the detected transition marked (high confidence)" width="640">

- Detects critical vesicle/micelle transition points in plate-reader absorbance spectra. It
  auto-selects the dye's wavelength pair, subtracts the baseline, computes per-well ratios, and finds
  the breakpoint where a linear fit's R² drops, with a confidence level for each series.
- Configurable from the command line: YAML plate maps group the wells into series, replicates and
  controls (replicate CV is reported), and an auto-segmentation fallback handles files with no plate map.
  Each file gets a Markdown/JSON report and a plot.
- Began as a script I wrote in a university research lab in high school to replace manual
  peak-picking. I later rebuilt it after testing its assumptions against real data. A supervised
  alternative (logistic regression, leave-one-out CV) was built and evaluated, then kept as an
  experiment because the available labelled data can't support it yet.

`Python` `pandas` `NumPy` `SciPy` `scikit-learn` `matplotlib` `YAML`

### [WaterTracker](https://github.com/26lenkalaa/WaterTracker): local-first iMessage assistant for macOS
*Systems · application development*

| **317 ms → 37 ms** | **284** |
| :---: | :---: |
| CLI command latency after lazy-loading the SDK (−88%) | unit tests, with mutation testing used to check their effectiveness |

<img src="assets/watertracker-imessage.png" alt="A WaterTracker reminder in iMessage and its follow-up when there was no reply" width="560">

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
