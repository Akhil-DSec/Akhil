# Cybersecurity Industry Portfolio

Four independent, enterprise-style cybersecurity applications built with Python, Streamlit, FastAPI, SQLite, and Splunk — all with real code, real tests, and real (synthetic) data. No production systems, no real incidents, no invented metrics.

**Verified totals across the four apps:** 214 pytest tests passing, 0 failing. **56 SPL queries** across the four Splunk packages. All four Streamlit apps return HTTP 200 in smoke tests.

## The four applications

| App | What it does | Tests | SPL queries | Live on GitHub |
|---|---|---|---|---|
| **SOC Sentinel** | SOC monitoring & incident response: log ingestion, 12 MITRE ATT&CK-mapped detection rules, alert triage, correlation into incidents, investigation workflow to closure | 56 | 22 | https://github.com/Akhil-DSec/soc-sentinel |
| **FinShield** | Financial cybersecurity & fraud monitoring: synthetic banking transactions, 6 rule-based detections + IsolationForest ML anomaly detection, 0–100 risk scoring, fraud case management | 56 | 12 | https://github.com/Akhil-DSec/finshield |
| **HealthShield** | Healthcare cybersecurity & HIPAA compliance: synthetic EHR access monitoring, 7 detection rules, 30 HIPAA Security Rule controls mapped with 45 CFR 164 citations | 53 | 12 | https://github.com/Akhil-DSec/healthshield |
| **EnterpriseGuard** | Business security & third-party risk management: asset inventory, data classification, vendor risk scoring, BIA with RTO/RPO, risk register, remediation tracking, executive dashboard | 49 | 10 | https://github.com/Akhil-DSec/enterpriseguard |

## SOC Sentinel — Security Operations and Incident Response

Streamlit SOC console + FastAPI read-only API + CLI, over synthetic auth, firewall, endpoint, DNS, and web logs (deterministic, seed 42).

- 12 detection rules, each mapped to MITRE ATT&CK: failed-login threshold, brute force, suspicious IP, odd-hour auth, impossible travel, beaconing, port scan, DNS tunnelling, privilege escalation, lateral movement, exfiltration, known-bad hash.
- **Verified results:** attack scenario — 86 events, 13 alerts (3 Critical, 8 High, 2 Medium) correlated into 6 incidents; normal day — 180 events, 0 alerts; mixed day — 233 events, 5 alerts. All 12 rules fired on the attack dataset.
- Investigation workflow with enforced transitions (New → Triaged → Investigating → Contained → Resolved → Closed), dispositions (True Positive / False Positive / Benign / Escalate), evidence notes, correlated timelines, incident reports, shift handoff generator.
- **Splunk:** index `sec_soc`, 5 sourcetypes, 22 SPL queries, 9-panel dashboard, 5 saved-search alerts, 2 worked incident investigations. HEC client (stdlib only) stays SIMULATED until a live connection test succeeds.

## FinShield — Financial Cybersecurity and Fraud Monitoring

Streamlit dashboard + FastAPI + CLI, over synthetic banking transactions (10 invented accounts, test card numbers only).

- 6 rule-based detections: large amount vs baseline, velocity, card testing, large wire to new beneficiary, unusual login location, account takeover (password reset → foreign login → high-value transaction within 60 minutes).
- IsolationForest ML anomaly detector (100 trees, 4 features) contributing at most 30 of 100 risk points — labelled a lab demo, no accuracy claimed. Combined risk score 0–100 with severity bands.
- **Verified results:** fraud scenario — 57 transactions, 11 alerts (3 Critical, 4 High, 4 Medium), 5 cases, max risk 70, $39,946.99 flagged; normal week — 500 transactions, 0 alerts. Fraud case management with investigation notes and Approve / Flag / Escalate / Close review workflow.
- **Splunk:** index `fin_sec`, 3 sourcetypes, 12 SPL queries, dashboard, 3 alerts. HEC client SIMULATED until a live test succeeds. No fraud prevention or production banking integration is claimed.

## HealthShield — Healthcare Cybersecurity and HIPAA Compliance

Streamlit app + FastAPI + CLI, over synthetic EHR access logs (25 staff, 60 fake patients, 5 clinical units).

- 7 detection rules: out-of-unit access, bulk record access, after-hours access, terminated-employee access, privileged anomalies, failed-login burst, bulk PHI export.
- **Verified results:** incident scenario — 84 events, 20 alerts (5 Critical, 14 High, 1 Medium), 5 incidents, including a snooping case (12 out-of-unit accesses) and a terminated employee still accessing records; normal week — 409 events, 0 alerts.
- 30 HIPAA Security Rule controls mapped with 45 CFR 164 citations (12 Administrative, 6 Physical, 12 Technical — access control, audit controls, integrity, authentication, transmission security): 18 Implemented, 11 Partial, 1 Not Implemented, with remediation recommendations for all 12 gaps, access-review attestation, and encryption assessment.
- **Splunk:** index `health_sec`, 3 sourcetypes, 12 SPL queries, 9-panel dashboard, 3 alerts. HEC client SIMULATED until a live test succeeds. No HIPAA certification or compliance is claimed.

## EnterpriseGuard — Business Security and Third-Party Risk Management

Streamlit app + FastAPI, for a fictional conglomerate ("Acme Holdings" — all companies, vendors, and numbers synthetic).

- 40-asset inventory with data classification (Restricted 9, Confidential 16, Internal 13, Public 2); 15-vendor inventory with onboarding assessments, questionnaires, and risk scoring (3 critical vendors); third-party access reviews.
- Risk register of 20 risks, 1–5 likelihood × impact scoring (High 6, Medium 12, Low 2; top risk phishing, score 16); 50 controls tracked against NIST CSF 2.0 / ISO 27001:2022 (Implemented 30, Partial 12, Gap 8) — readiness/gap only, never certification.
- Business impact analysis over 6 business functions with RTO/RPO/MTD validated (RPO ≤ RTO ≤ MTD for all), continuity risk tracking, 12 policies with approval workflow, 10 remediation items (9 open, 1 completed, 0 overdue as of 2026-12-07).
- **Splunk:** index `ent_sec`, 3 sourcetypes, 10 SPL queries, dashboard, 2 alerts. HEC client SIMULATED until a live test succeeds.

## Repository layout

```
Cybersecurity-Industry-Portfolio/
├── README.md                 # this file
├── soc-sentinel/             # SOC monitoring & incident response
├── finshield/                # financial fraud monitoring
├── healthshield/             # healthcare security & HIPAA
└── enterpriseguard/          # business security & third-party risk
```

Each app is independent and self-contained:

```
<app>/
├── app.py                    # Streamlit dashboard
├── cli.py / api.py           # CLI reports / FastAPI read-only API
├── src/                      # detection, triage, risk, Splunk HEC client
├── spl/                      # indexes.conf, sourcetypes.conf, SPL queries, dashboards, alerts
├── data/                     # deterministic synthetic datasets (normal / attack / mixed)
├── scripts/                  # seed data, diagram generation
├── tests/                    # pytest suite
├── docs/                     # architecture, installation, technical docs, test results,
│   │                         # limitations, interview prep (30 Q&A), resume bullets, LinkedIn
│   ├── architecture.png
│   └── screenshots/          # real charts from actual runs
├── README.md
├── requirements.txt
└── LICENSE
```

## Running an app

Each app has full installation instructions in its own `docs/INSTALLATION.md`. The short version (Windows, per app):

```powershell
cd <app>
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python scripts\seed_data.py
streamlit run app.py
```

Run the tests:

```bash
python -m pytest tests/ -q
```

## Splunk

Splunk is the central monitoring technology across all four apps, and every app ships a `spl/` package: index and sourcetype definitions, SPL queries, a dashboard, and saved-search alerts, plus a real HEC client that defaults to SIMULATED and reports REAL only after a successful in-session connection test.

**Honest status:** no Splunk instance was installed or run while building these apps. No SPL query, dashboard, or alert has been executed against real Splunk. Each app's `docs/SPLUNK_SETUP.md` lists exactly what remains to test in a Splunk Enterprise trial (60 days, 500 MB/day, no credit card). Nothing here is presented as a verified live Splunk integration.

## What this portfolio is — and is not

- **It is:** four working lab applications with real code, real tests, and real synthetic data, built to demonstrate SOC workflow, detection engineering, fraud monitoring, healthcare security, and third-party risk management to recruiters.
- **It is not:** production experience, client work, a certification, a compliance attestation, or a measured detection-accuracy claim. Every number in this file is traceable to a test report in the linked repo. No real system was scanned, no live traffic captured, no real incident detected.

## The wider portfolio

These four apps sit alongside ten earlier repos under the same GitHub profile — AI threat detection, cloud misconfiguration scanning, SIEM log analysis, vulnerability tracking, network intrusion detection, Splunk SIEM integration, SecureGRC, SOC/XDR investigation lab, finance & healthcare GRC, and a finance/healthcare SOC lab:

**14 repos total, 776 pytest tests passing.** Full resume and LinkedIn pack: see the master resume and LinkedIn files in the workspace, or each app's `docs/RESUME.md` and `docs/LINKEDIN.md`.

GitHub: https://github.com/Akhil-DSec
