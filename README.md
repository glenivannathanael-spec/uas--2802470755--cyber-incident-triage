# uas--2802470755--cyber-incident-triage

# State-Linked Cyber Incident Triage

**Name:** [your full name]  
**NIM:** 2802470755  
**Class:** [your class]  
**Course:** Enterprise Analytics (ISYS6933003), final exam take-home project

## Case summary

Publicly reported cyber incidents grew roughly tenfold between 2020 and 2023-2024, while analyst capacity stays fixed and the formal attribution of the perpetrator often arrives a year or more after the incident. This project acts as a business analyst for the Head of Threat Intelligence at a national CSIRT. It describes how incidents and attribution changed over time, builds a model that predicts from detection-time information whether an incident is state-linked, and turns the prediction into a triage recommendation: which incidents to investigate first when only K can be examined.

## Dataset

- **Name:** Global Dataset of Cyber Incidents, version 1.3 (European Repository of Cyber Incidents, EuRepoC)
- **Source:** https://zenodo.org/records/14965395 (DOI 10.5281/zenodo.14965395)
- **License:** Creative Commons Attribution Non-Commercial 4.0 (CC BY-NC 4.0)
- **Files used:** global, receiver and attribution datasets, joined on `incident_id`. The dyadic dataset is only profiled, because it repeats an incident once per country dyad.
- **Size:** 3,414 incidents in the raw global file, 3,322 after cleaning, 2,192 with a known state or non-state initiator (used for modeling). The raw files are small enough to be included in `data/raw/`.

## Key questions

1. **Descriptive:** How did incident volume, targeted sectors/countries and the share of state-linked incidents change over time, and how long does attribution take?
2. **Predictive:** Using only information available at detection (target sector, target country/region, incident type, who first disclosed the incident, and year), how accurately can we predict whether the perpetrator is state-linked, and which features drive the prediction?
3. **Prescriptive:** If analysts can investigate only K incidents per period, which incidents should be prioritized, and how many more state-linked incidents are caught than with random selection?

## Results at a glance

- Reported incidents rose from 71 in 2020 to 723 in 2023, while the state-linked share of incidents with a known initiator fell from 91% to 26%.
- State-linked incidents take much longer to be attributed than non-state incidents (55% need at least one year, against 10%).
- The selected model (Random Forest, chosen on the 2022 validation year) reaches a ROC AUC of 0.847 on 2023-2024. The gain over a logistic regression baseline (0.842) is small, because most of the signal sits in a few simple features: who first disclosed the incident and the incident type.
- With capacity for 20% of incidents, model-based ranking catches 66 of 100 state-linked incidents in 2023 and 41 of 80 in 2024, roughly three times as many as random selection.

## Dashboard

- **File:** [`dashboard/dashboard.html`](dashboard/dashboard.html). It is a single self-contained file that works offline and needs no login. Download the repository (or just this file) and open it in any browser.
- **Online version (GitHub Pages):** https://glenivannathanael-spec.github.io/uas-2802470755-cyber-incident-triage/dashboard/dashboard.html
- **Contents:** KPI cards, charts for incidents per year, state-linked share by incident type and years until attribution, filters (years and incident type), a model comparison, and a recommendation view where the test year and the investigation capacity can be changed.

![Dashboard overview](dashboard/screenshots/screenshot_1_overview.png)


## How to run the notebook

**Locally**

1. Install Python 3.10 or newer.
2. `pip install -r requirements.txt` and `pip install notebook`.
3. Start Jupyter from the repository root, open `notebook/2802470755_analysis.ipynb`, and choose **Kernel > Restart & Run All**.

The notebook uses relative paths (`../data/raw`, `../data/processed`), so it must be opened from the `notebook/` folder as it is in this repository. The random seed is fixed (42). Running it rewrites the files in `data/processed/`.

**In Google Colab**

1. Copy the whole repository folder to Google Drive as `My Drive/uas-cyber-incident-triage` (same structure).
2. Open `notebook/2802470755_analysis.ipynb` in Colab and choose **Runtime > Restart session and run all**. Allow Drive access when asked.

## Use of AI tools

I used **Claude** (Anthropic) as an assistant during this project. [Edit this section so that it is true for you.]

- **What I used it for:** planning the five project steps, suggesting methods (time-based split, baseline and stronger models, top-K simulation), writing and debugging notebook code, building the HTML dashboard, and editing the language of text.
- **Example prompts:**
  1. "baca file guide ini dan bantu aku mengerjakan dengan step by step"
  2. "ini file dataset gw: [Zenodo link] coba diakses"
  3. "rapihin ulang dashboard gw mengikuti color palette dan design dari foto yg gw kasih"
- **What I changed:** [describe, for example: ran every notebook cell myself and checked the numbers against my own outputs, changed the file-loading cell, went back to the original key questions, chose the dashboard design, rewrote the explanations in my own words].
- **Other tools:** [for example Gemini in Colab or GitHub Copilot, or write "none"].

I can explain every cell of the notebook and every number in the report.

## Limitations

- Only incidents with a known state or non-state initiator can be labelled, so the model applies to incidents that are eventually attributed.
- The share of state-linked incidents changed from about 52% in the training years to about 27% in 2023-2024, so the model is better read as a ranking score than as an exact probability.
- The simulation assumes equal investigation effort per incident and counts impact in incidents examined, not in money, because the dataset has no cost or loss data.
- Reporting coverage improved over time, so part of the rise in incidents may reflect better reporting rather than more attacks.

Data: EuRepoC Global Dataset of Cyber Incidents v1.3, CC BY-NC 4.0. This repository is for coursework and non-commercial use.
