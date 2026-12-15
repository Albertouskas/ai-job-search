# Search Queries for Job Scraper

<!-- Tailored from the supplied CV and setup answers. -->

## Installed portal CLIs (primary for `/scrape`)

- `linkedin-search` - enabled, country-agnostic job search.
- `freehire-search` - enabled, country-agnostic job search.
- No Spanish-specific portal CLI was selected. Danish portal demos remain disabled.

The queries below are WebSearch fallbacks for portals without a CLI, company career pages, or when a CLI fails. No target companies have been specified.

## Language Scope

Search in English and Spanish. German is listed at A2 (basic), so German-language queries are exploratory only; do not treat German as a professional working language. Apply `04-job-evaluation.md`'s Language Gate to every posting's actual language requirements.

## Search Geography

Primary location: Madrid, Spain. Hybrid work is preferred. The commute radius and willingness to consider locations outside the Madrid area have not been specified; confirm before treating distant on-site roles as acceptable.

## Query Categories

Queries are organized by function and priority. Apply Madrid as the location filter where supported.

### Priority 1: Applied Data Science and Forecasting

Strongest match for the candidate's applied mathematics, statistical modeling, and forecasting interests.

**English**
```text
site:linkedin.com/jobs "Data Scientist" forecasting Madrid
site:linkedin.com/jobs "Applied Scientist" "time series" Madrid
site:linkedin.com/jobs "Data Scientist" "statistical modeling" Madrid
site:linkedin.com/jobs forecasting "machine learning" Madrid Spain
```

**Spanish**
```text
site:linkedin.com/jobs "científico de datos" predicción Madrid
site:linkedin.com/jobs "científico de datos" "series temporales" Madrid
site:linkedin.com/jobs "modelado estadístico" aprendizaje automático Madrid
site:linkedin.com/jobs "modelización matemática" predicción Madrid
```

**German (exploratory; A2)**
```text
site:linkedin.com/jobs "Data Scientist" Prognose Madrid
site:linkedin.com/jobs "Zeitreihenprognose" Madrid
site:linkedin.com/jobs "statistische Modellierung" Madrid
```

### Priority 2: Machine Learning Engineering and Industrial ML

Matches model development, evaluation, deployment workflows, and applied data pipelines.

**English**
```text
site:linkedin.com/jobs "Machine Learning Engineer" Madrid
site:linkedin.com/jobs "Machine Learning Engineer" forecasting Madrid
site:linkedin.com/jobs "applied machine learning" production Madrid
site:linkedin.com/jobs "ML Engineer" model deployment Madrid
```

**Spanish**
```text
site:linkedin.com/jobs "ingeniero de machine learning" Madrid
site:linkedin.com/jobs "ingeniero de aprendizaje automático" Madrid
site:linkedin.com/jobs "aprendizaje automático" producción Madrid
site:linkedin.com/jobs "modelos predictivos" Python Madrid
```

**German (exploratory; A2)**
```text
site:linkedin.com/jobs "Machine Learning Engineer" Madrid
site:linkedin.com/jobs "maschinelles Lernen" Produktion Madrid
site:linkedin.com/jobs "Modellentwicklung" Prognose Madrid
```

### Priority 3: Optimization, Applied Mathematics, and Quantitative Roles

Adjacent discovery area based on the candidate's stated interest in optimization and Monte Carlo methods, with a slight preference for fintech. These are exploratory titles, not confirmed target titles.

**English**
```text
site:linkedin.com/jobs "Operations Research" optimization Madrid
site:linkedin.com/jobs "Optimization Scientist" Madrid
site:linkedin.com/jobs "Quantitative Analyst" fintech Madrid Python
site:linkedin.com/jobs "Quantitative Researcher" Monte Carlo Madrid
```

**Spanish**
```text
site:linkedin.com/jobs optimización "matemática aplicada" Madrid
site:linkedin.com/jobs "investigación operativa" optimización Madrid
site:linkedin.com/jobs "analista cuantitativo" fintech Madrid
site:linkedin.com/jobs simulación Monte Carlo Madrid
```

**German (exploratory; A2)**
```text
site:linkedin.com/jobs Optimierung "angewandte Mathematik" Madrid
site:linkedin.com/jobs "Quantitative Analyst" Fintech Madrid
site:linkedin.com/jobs Monte-Carlo-Simulation Madrid
```

### Priority 4: Broader Predictive and Geospatial Analytics

Wider net for roles using transferable modeling, mobility, and geospatial experience. Deprioritize roles where LLM or agent development dominates.

**English**
```text
site:linkedin.com/jobs "Predictive Analytics" Madrid Python
site:linkedin.com/jobs geospatial "Data Scientist" Madrid
site:linkedin.com/jobs mobility forecasting "machine learning" Madrid
site:linkedin.com/jobs "Applied Scientist" optimization Madrid
```

**Spanish**
```text
site:linkedin.com/jobs "analítica predictiva" Madrid Python
site:linkedin.com/jobs geoespacial "científico de datos" Madrid
site:linkedin.com/jobs movilidad predicción "aprendizaje automático" Madrid
site:linkedin.com/jobs "ciencia de datos" optimización Madrid
```

**German (exploratory; A2)**
```text
site:linkedin.com/jobs "Predictive Analytics" Madrid
site:linkedin.com/jobs Geodaten "Data Scientist" Madrid
site:linkedin.com/jobs Mobilität Prognose "Machine Learning" Madrid
```

## Location Filter

- **Ideal:** Madrid and Madrid-area roles; hybrid is preferred.
- **Outside Madrid:** Do not assume acceptable commute, relocation, or remote-work arrangements. Confirm with the candidate.
- **Travel:** Tolerance not specified; flag frequent travel for discussion.

## Language Filter

Languages from the supplied CV: Spanish (native), English (C1), German (A2, basic). A2 German is not professional working proficiency. Apply `04-job-evaluation.md`'s Language Gate: a required language not listed is a fail; a requirement plausibly above the declared level is flagged for the candidate's judgment.

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not passed. If a posting date cannot be determined, include it but flag it as "date unknown".
