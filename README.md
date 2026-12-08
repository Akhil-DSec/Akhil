# Cybersecurity Industry Portfolio

Four independent, enterprise-style cybersecurity applications built with Python, Streamlit, FastAPI, SQLite, and Splunk — all with real code, real tests, and real (synthetic) data. No production systems, no real incidents, no invented metrics.

**Verified totals across the four apps:** 214 pytest tests passing, 0 failing. **56 SPL queries** across the four Splunk packages. All four Streamlit apps return HTTP 200 in smoke tests.

## Dashboard & Architecture

Real screenshots captured from each app running live, plus the architecture diagram for each app.

### Demo video

Watch the 90-second narrated walkthrough — SOC Sentinel & FinShield running live:

https://github.com/user-attachments/assets/57bfc690-4112-4dda-85d4-71df7d651cbd

### SOC Sentinel

![SOC Sentinel dashboard](https://raw.githubusercontent.com/Akhil-DSec/soc-sentinel/main/docs/screenshots/dashboard.png)
![SOC Sentinel architecture](https://raw.githubusercontent.com/Akhil-DSec/soc-sentinel/main/docs/architecture.png)

### FinShield

![FinShield dashboard](https://raw.githubusercontent.com/Akhil-DSec/finshield/main/docs/screenshots/dashboard.png)
![FinShield architecture](https://raw.githubusercontent.com/Akhil-DSec/finshield/main/docs/architecture.png)

### HealthShield

![HealthShield dashboard](https://raw.githubusercontent.com/Akhil-DSec/healthshield/main/docs/screenshots/dashboard.png)
![HealthShield architecture](https://raw.githubusercontent.com/Akhil-DSec/healthshield/main/docs/architecture.png)

### EnterpriseGuard

![EnterpriseGuard dashboard](https://raw.githubusercontent.com/Akhil-DSec/enterpriseguard/main/docs/screenshots/dashboard.png)
![EnterpriseGuard architecture](https://raw.githubusercontent.com/Akhil-DSec/enterpriseguard/main/docs/architecture.png)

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
│   │                         # limitations, ownership
│   ├── architecture.png
│   └── screenshots/          # real charts from actual runs
├── README.md
├── DEVELOPMENT_LOG.md      # build log: what was built, tested, and fixed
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

**Verification status:** no Splunk instance was installed or run while building these apps. No SPL query, dashboard, or alert has been executed against real Splunk. Each app's `docs/SPLUNK_SETUP.md` lists exactly what remains to test in a Splunk Enterprise trial (60 days, 500 MB/day, no credit card). Nothing here is presented as a verified live Splunk integration.

## Known Limitations & Production Considerations

- **Deterministic burst datasets.** The synthetic datasets use fixed, burst-style scenarios so rule thresholds can be verified deterministically and regressions caught in CI. That design does not cover low-and-slow evasion: a production deployment would need rolling baselines, stateful entity risk scoring, or UEBA to detect gradual, distributed, or below-threshold activity.
- **Splunk validated statically, not live.** The Splunk `.conf` files, SPL queries, dashboards, and HEC clients are validated for schema and syntax, and the HEC clients are tested for safe fallback behaviour (connection refused → stays in SIMULATED mode, no crash). No SPL query, dashboard, or alert has been executed against a live Splunk instance. Each app's `docs/SPLUNK_SETUP.md` documents the trial setup and what remains to test against a live Splunk Enterprise instance (e.g. a Docker trial deployment).

## QA, Rule Tuning, and Edge-Case Resolution

Testing surfaced real defects in detection logic, data generation, and test setup. Each one was caught by a test, fixed in code, and re-verified. The tables below record the defect, the root cause, the fix, and how the fix was verified.

### SOC Sentinel

| Failure | Cause | Fix | How it was verified |
|---|---|---|---|
| Port-scan rule never fired on the attack dataset | Scan events were spread over 25 minutes, but the rule window was 5 minutes | Regrouped scan events to 5 per minute in the generator so the burst fits the window it is supposed to test | All 12 rules fire on the attack dataset (13 alerts, 6 incidents); rule has trigger, non-trigger, and boundary tests |
| Beaconing rule falsely matched the port scan | Beaconing matched any repeated outbound flow, including scan traffic | Restricted beaconing to `allow` events of ≤10 KB | Port-scan events no longer raise beaconing alerts; beaconing still fires on its own scenario |
| Unrelated alerts merged into one incident | Correlation grouped alerts by shared host, so everything on `srv-web-01` became one incident | Host removed from the alert-matching comparison — alerts now group only on a shared `src_ip` or user (host remains only as a last-resort key when both are absent) | Attack dataset now correlates into 6 distinct incidents instead of one merged incident |
| Incidents created with empty `alert_ids` | Alerts without a database id had no identifier to link | Added a positional `_idx` fallback so every alert links into its incident | Incident records carry the correct alert ids in CLI output and API responses |

### FinShield

| Failure | Cause | Fix | How it was verified |
|---|---|---|---|
| First pytest run: 1 test failed | The test wrongly asserted the fraud scenario had ≥4 logins — it has 3 | Corrected the test expectation; the detection code was untouched (the test was wrong, not the code) | 56 tests pass on re-run |
| Tests failed with `ModuleNotFoundError: No module named 'src'` when run from the parent folder | Tests relied on the working directory being the project folder | Added `tests/conftest.py` that puts the project root on `sys.path`, so tests pass from any directory | 56 tests pass from both the project folder and the parent folder |
| Smoke-test cleanup killed a neighbouring app's server | Stopping a Streamlit server with `pkill -f "streamlit run app.py"` matched a second app's server running at the same time | Smoke tests now use `timeout` so each server stops itself, and each app runs on its own port | All four smoke tests return HTTP 200 with no cross-talk |

### HealthShield

| Failure | Cause | Fix | How it was verified |
|---|---|---|---|
| `IndexError` while generating data | Pharmacist users had no patient unit assigned | Non-clinical departments are mapped to a real unit in the generator | Data generation runs clean; 53 tests pass |
| Normal week raised 15 false HS-01 (out-of-unit access) alerts | A pharmacist doing legitimate cross-unit medication review tripped the rule | HS-01 now applies only to physicians and nurses, whose access is unit-bound | Normal week: 409 events, 0 alerts; rule still fires 12 times on the snooping scenario |
| HS-02 (bulk access) never fired on the incident scenario | 14 patients over 2 hours is 8 per 60 minutes — below the threshold of 10 | The snooping burst was tightened to 4-minute spacing so the scenario actually exceeds the threshold it is meant to test | Incident scenario: 20 alerts, including HS-02 firing as designed |

### EnterpriseGuard

| Failure | Cause | Fix | How it was verified |
|---|---|---|---|
| Vendor stuck at "Approved" and never reached "Onboarded" | `onboarding_status()` treated "Approved" as a terminal state | Fixed the workflow so "Approved" leads to "Onboarded" | 49 tests pass, including the onboarding transition tests |
| First pytest run: 6 failures | Test expectations were written against guessed seed data instead of the actual seeded figures | Corrected the expectations against the real seeded data (40 assets, 15 vendors, 20 risks, 50 controls) | 49 tests pass on re-run |

### CI (GitHub Actions) — the first runs

When CI was switched on, two of the four app repos failed on the first run, the same way:

| Failure | Cause | Fix | How it was verified |
|---|---|---|---|
| SOC Sentinel 55/56, HealthShield 52/53 on GitHub Actions | `test_cli_exit_codes` called `.venv/bin/python` directly — that path exists on the build machine but not on GitHub's runners, so it crashed with "file not found" | Changed both tests to use `sys.executable` — the Python actually running the tests, wherever that is | Re-ran locally (56 and 53 pass), pushed, and both re-runs passed on GitHub Actions (47s and 48s). All four app repos green. |

### What the failures taught

- **Tests catch real bugs, not just typos.** The EnterpriseGuard onboarding bug and the HealthShield pharmacist false positives were logic errors that only showed up when the full dataset ran.
- **A failing test is not always a code bug.** Two of the failures above were wrong test expectations — fixing the test, not the code, was the right call, and it is documented as such rather than hidden.
- **Thresholds need scenarios that actually cross them.** Twice, a rule did not fire because the test data never reached the threshold. The fix was to make the scenario genuinely exceed it, not to lower the threshold to fit the data.
- **Failure paths are tested too.** Every app's Splunk HEC client was tested with a dummy token and no Splunk running: connection refused, mode stays SIMULATED, no crash. A failed dependency must degrade safely, not take the app down.

GitHub: https://github.com/Akhil-DSec
