---
title: "MatterTrace — Final Solution Design Report"
author: "Mathew Quintero"
course: "CEN 4010 — Principles of Software Engineering"
date: "December 2026"
---

<div class="cover" markdown="1">

<p class="cover-course">CEN 4010 — Principles of Software Engineering</p>
<p class="cover-kind">Final Project · Solution Design Report</p>

# MatterTrace

<p class="cover-subtitle">Source-Traceable Document Intake &amp; Matter Association Assistant</p>

<table class="cover-table">
<tr><td>Author</td><td>Mathew Quintero</td></tr>
<tr><td>Date</td><td>December 2026</td></tr>
<tr><td>GitHub repository</td><td><a href="https://github.com/mathewquinte2025/Matter-Trace">https://github.com/mathewquinte2025/Matter-Trace</a></td></tr>
<tr><td>Running prototype</td><td>Local application with step-by-step run instructions (Section 2). There is no hosted deployment.</td></tr>
</table>

<p class="cover-note">Local classroom prototype built with synthetic data only. Not production-ready legal software.</p>

</div>

<div class="toc" markdown="1">

## Contents

<ol class="toc-list">
<li><span class="toc-t">1. Link to GitHub Repository</span><span class="pg" data-h="1. Link to GitHub Repository"></span></li>
<li><span class="toc-t">2. Link to Running Prototype or Live Demonstration</span><span class="pg" data-h="2. Link to Running Prototype or Live Demonstration"></span></li>
<li><span class="toc-t">3. Problem Scenario</span><span class="pg" data-h="3. Problem Scenario"></span></li>
<li><span class="toc-t">4. Solution Architecture</span><span class="pg" data-h="4. Solution Architecture"></span></li>
<li class="toc-sub"><span class="toc-t">Figure 1. Architecture · Figure 2. End-to-end workflow</span><span class="pg" data-h="Figure 1."></span></li>
<li><span class="toc-t">5. Requirement Analysis</span><span class="pg" data-h="5. Requirement Analysis"></span></li>
<li><span class="toc-t">6. Solution Design</span><span class="pg" data-h="6. Solution Design"></span></li>
<li><span class="toc-t">7. Implementation Process</span><span class="pg" data-h="7. Implementation Process"></span></li>
<li><span class="toc-t">8. Validation Evidence</span><span class="pg" data-h="8. Validation Evidence"></span></li>
<li><span class="toc-t">9. How Does the System Work?</span><span class="pg" data-h="9. How Does the System Work?"></span></li>
<li class="toc-gap"><span class="toc-t">10. Limitations and Future Improvements</span><span class="pg" data-h="10. Limitations and Future Improvements"></span></li>
<li><span class="toc-t">11. Generative AI Usage Disclosure</span><span class="pg" data-h="11. Generative AI Usage Disclosure"></span></li>
<li><span class="toc-t">12. Conclusion</span><span class="pg" data-h="12. Conclusion"></span></li>
<li><span class="toc-t">13. References</span><span class="pg" data-h="13. References"></span></li>
<li><span class="toc-t">Appendix A. Automated Test Inventory</span><span class="pg" data-h="Appendix A. Automated Test Inventory"></span></li>
</ol>

<p class="toc-note">Sections 1–9 follow the order required by the final project instructions. Sections 10–13 and Appendix A are supporting material.</p>

<div class="brief" markdown="1">

**MatterTrace in brief**

- **Problem.** A personal-injury law office must decide which matter each incoming document belongs to and whether it duplicates or conflicts with a record already on file.
- **Solution.** A local web application that registers each PDF or TXT document and suggests candidate matters with the exact source passages behind them. It also warns about duplicates and conflicts and sends everything to an authorized person for a recorded decision.
- **How it matches.** Matching is deterministic and rule-based. The AI service is a replaceable interface with a **stub** implementation, and no real AI provider is connected.
- **Evidence.** All **52 automated tests pass**. The author also ran three manual tests in the browser.
- **Boundaries.** It is a classroom prototype that uses synthetic data, runs locally and has no OCR, no encryption at rest and no real AI.

</div>

</div>

## 1. Link to GitHub Repository

**Repository:** <https://github.com/mathewquinte2025/Matter-Trace>

The repository contains everything needed to install, run and test the prototype.

| Item | Location in the repository | Purpose |
|---|---|---|
| README | `README.md` | Purpose, features, architecture, setup, run and test instructions, demo accounts, sample documents |
| License | `LICENSE` | MIT License |
| Contributing guide | `CONTRIBUTING.md` | How to report issues and propose changes, and the project rules every change must keep |
| User interface | `app.py` | Streamlit pages: Login, Upload, Review queue, Audit log |
| Service modules | `mattertrace/` | Intake, extraction, matching, AI interface (stub), duplicate checks, pipeline, review, authorization, audit, database, seed data |
| Configuration | `requirements.txt`, `pytest.ini`, `mattertrace/config.py` | Pinned dependency versions, test settings, and settings that environment variables can override |
| Automated tests | `tests/` | 52 pytest tests in five files, plus shared fixtures in `conftest.py` |
| Sample documents | `sample_docs/` | Nine synthetic PDF and TXT files, each demonstrating one scenario |
| This report | `MatterTrace_Final_Solution_Design_Report.md` and `.pdf` | Final solution design report |

The local database and stored uploads (`data/`) are created when the app first runs, and `.gitignore` keeps them out of the repository.

## 2. Link to Running Prototype or Live Demonstration

**There is no hosted deployment or public demonstration link.** MatterTrace is a local application. A grader runs it from the GitHub repository using the steps below.

**Verification.** These commands match the repository's `README.md`. On 6 December 2026 they were run on a fresh clone of the GitHub repository. The dependencies installed, pytest reported **52 passed**, the demo-data reset completed, and the Streamlit server started and answered its health check with "ok".

**Requirements.** Python 3.11 or later (tested with 3.13.7 on Windows 11) and Git. No cloud account, API key or database server is needed.

### 2.1 Set up, run and test (Windows PowerShell)

```powershell
# 1. Get the code and install the pinned dependencies
git clone https://github.com/mathewquinte2025/Matter-Trace.git
cd Matter-Trace
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

# 2. Run the automated tests (expected result: 52 passed)
.\.venv\Scripts\python.exe -m pytest -v

# 3. Start the prototype, then open http://localhost:8501
.\.venv\Scripts\python.exe -m streamlit run app.py

# Optional: reset the demo data to a clean state (stop the app first)
.\.venv\Scripts\python.exe -m mattertrace.seed --reset
```

The commands call the virtual environment's Python directly, so activating the environment is not needed. On the first run, the app creates `data/mattertrace.db` and `data/originals/` and loads the synthetic users, matters and existing records.

**Windows path length.** Clone into a short folder path, such as `C:\Users\<name>\Matter-Trace`. Some Streamlit package files are deeply nested, and during verification the install failed in a very long folder path because of Windows' 260-character path limit. It succeeded in a short path.

### 2.2 Demo accounts

All accounts use the password **`demo123`**. These credentials exist only for the synthetic demonstration data.

| Username | Role | Matters | Can do |
|---|---|---|---|
| `pat` | Paralegal | MT-1001, MT-1002, MT-1004 | Upload, review |
| `riley` | Paralegal | MT-1003 | Upload, review |
| `avery` | Supervising attorney | All | Upload, review, resolve escalations, view the full audit log |
| `casey` | Intake clerk | All | Upload only |

Section 9.4 gives a step-by-step walkthrough of the main workflow using the sample documents. Section 7.5 lists optional settings.

## 3. Problem Scenario

### 3.1 Operating context

The scenario is the course-provided **Injure Law Office**, a personal-injury practice. Its paralegals and attorneys handle client communication, incident evidence, medical records and bills, insurance correspondence and court documents.

Documents arrive through client uploads, email, mail, provider portals, insurers and courts. For each new document, a staff member has to:

- identify the document and its source
- decide which matter it belongs to
- check whether it duplicates, replaces or conflicts with a record already on file

Inconsistent file names, incomplete metadata, similar client names and poor scans make this harder.

### 3.2 Problem trigger and impact

**Trigger.** A new document arrives that must be associated with an existing matter and checked against relevant records.

**Impact.** The scenario describes three consequences:

- information filed under the wrong matter
- duplicate or superseded versions used by mistake
- missing source details that make later review difficult

How often this happens, and what it costs a real office, has **not** been independently established.

### 3.3 Stakeholders

| Stakeholder | Goal | Role in the prototype |
|---|---|---|
| Litigation paralegal (primary user) | Route documents to the right matter, catch duplicates, keep each document's source | Demo users `pat` and `riley` upload and review documents for their own matters |
| Supervising attorney | Keep authority over consequential decisions and handle escalations | Demo user `avery` reviews all matters, resolves escalations and reads the full audit log |
| Intake staff | Register incoming documents | Demo user `casey` can upload but cannot review. This role was added during implementation to test role limits. |
| Office records custodian / manager | Make sure documents are stored correctly and seen only by authorized staff | Not a separate role. Matter access is set in the seed data. |
| Client (indirect) | Benefits from accurate handling | No direct access |

### 3.4 Evidence of need

The users and workflow come from the course scenario. **No interviews or other evidence from practicing paralegals or attorneys were collected**, as both earlier assignments also stated. Answering several questions would still need a real discovery conversation:

- how staff identify the correct matter today
- how often errors and duplicates occur
- what evidence would make staff trust a suggestion

## 4. Solution Architecture

MatterTrace supports one bounded workflow:

**incoming document → registration → text extraction → candidate matter suggestion → duplicate/conflict check → human review → recorded decision and audit history**

Assignment 2 defined 11 logical components and allowed them to run as modules in a single application. The prototype follows that design. It is one local Streamlit application on top of plain Python service modules, with a SQLite database and a folder of stored original files.

### 4.1 Architecture

<figure class="diagram">
<svg viewBox="0 0 700 500" xmlns="http://www.w3.org/2000/svg" font-family="Segoe UI, Calibri, Arial, sans-serif" role="img" aria-label="MatterTrace architecture: browser users, Streamlit presentation layer, Python service layer, SQLite and originals storage">
<defs><marker id="a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1D3B3A"/></marker></defs>
<rect x="170" y="6" width="360" height="52" rx="8" fill="#F6ECD9" stroke="#B9822B"/>
<text x="350" y="27" text-anchor="middle" font-size="13.5" font-weight="700" fill="#1E2B2A">Users in a web browser (localhost:8501)</text>
<text x="350" y="46" text-anchor="middle" font-size="11.5" fill="#3D4B49">Paralegal · Supervising attorney · Intake clerk</text>
<line x1="350" y1="58" x2="350" y2="80" stroke="#1D3B3A" stroke-width="1.6" marker-end="url(#a1)"/>
<rect x="10" y="82" width="680" height="78" rx="10" fill="#EEF3F1" stroke="#9FB8B2"/>
<text x="24" y="102" font-size="11" font-weight="700" fill="#9A6A1E" letter-spacing="0.5">PRESENTATION LAYER</text>
<text x="24" y="122" font-size="14" font-weight="700" fill="#1D3B3A">app.py — Streamlit user interface</text>
<rect x="24" y="130" width="70" height="22" rx="11" fill="#FFFFFF" stroke="#9FB8B2"/><text x="59" y="145" text-anchor="middle" font-size="11.5" fill="#1E2B2A">Login</text>
<rect x="102" y="130" width="74" height="22" rx="11" fill="#FFFFFF" stroke="#9FB8B2"/><text x="139" y="145" text-anchor="middle" font-size="11.5" fill="#1E2B2A">Upload</text>
<rect x="184" y="130" width="106" height="22" rx="11" fill="#FFFFFF" stroke="#9FB8B2"/><text x="237" y="145" text-anchor="middle" font-size="11.5" fill="#1E2B2A">Review queue</text>
<rect x="298" y="130" width="168" height="22" rx="11" fill="#FFFFFF" stroke="#9FB8B2"/><text x="382" y="145" text-anchor="middle" font-size="11.5" fill="#1E2B2A">Audit log (attorney only)</text>
<text x="676" y="145" text-anchor="end" font-size="11" font-style="italic" fill="#55666A">shows only actions the user may take</text>
<line x1="350" y1="160" x2="350" y2="184" stroke="#1D3B3A" stroke-width="1.6" marker-end="url(#a1)"/>
<text x="360" y="177" font-size="11" font-style="italic" fill="#55666A">every call passes the authenticated session</text>
<rect x="10" y="186" width="680" height="196" rx="10" fill="#FFFFFF" stroke="#1D3B3A" stroke-width="1.5"/>
<text x="24" y="206" font-size="11" font-weight="700" fill="#9A6A1E" letter-spacing="0.5">SERVICE LAYER — mattertrace/ (plain Python modules)</text>
<text x="676" y="206" text-anchor="end" font-size="11" font-style="italic" fill="#55666A">permissions and status rules enforced here</text>
<g font-size="11" fill="#1E2B2A" text-anchor="middle">
<rect x="24" y="218" width="155" height="70" rx="7" fill="#EEF3F1" stroke="#9FB8B2"/><text x="101.5" y="236" font-family="Consolas, monospace" font-size="11" fill="#55666A">auth.py</text><text x="101.5" y="256" font-size="12.5" font-weight="700">Access control</text><text x="101.5" y="274">roles + matter scope</text>
<rect x="189" y="218" width="155" height="70" rx="7" fill="#EEF3F1" stroke="#9FB8B2"/><text x="266.5" y="236" font-family="Consolas, monospace" font-size="11" fill="#55666A">intake.py</text><text x="266.5" y="256" font-size="12.5" font-weight="700">Intake</text><text x="266.5" y="274">validates, stores original</text>
<rect x="354" y="218" width="155" height="70" rx="7" fill="#EEF3F1" stroke="#9FB8B2"/><text x="431.5" y="236" font-family="Consolas, monospace" font-size="11" fill="#55666A">extraction.py</text><text x="431.5" y="256" font-size="12.5" font-weight="700">Text extraction</text><text x="431.5" y="274">per page / paragraph</text>
<rect x="519" y="218" width="155" height="70" rx="7" fill="#EEF3F1" stroke="#9FB8B2"/><text x="596.5" y="236" font-family="Consolas, monospace" font-size="11" fill="#55666A">pipeline.py</text><text x="596.5" y="256" font-size="12.5" font-weight="700">Pipeline</text><text x="596.5" y="274">orchestration, status, retry</text>
<rect x="24" y="298" width="122" height="70" rx="7" fill="#EEF3F1" stroke="#9FB8B2"/><text x="85" y="316" font-family="Consolas, monospace" font-size="11" fill="#55666A">matching.py</text><text x="85" y="336" font-size="12.5" font-weight="700">Matcher (rules)</text><text x="85" y="354">5 weighted signals</text>
<rect x="156" y="298" width="122" height="70" rx="7" fill="#FFFFFF" stroke="#B9822B" stroke-dasharray="5 3" stroke-width="1.4"/><text x="217" y="316" font-family="Consolas, monospace" font-size="11" fill="#55666A">ai_service.py</text><text x="217" y="336" font-size="12.5" font-weight="700">AI interface</text><text x="217" y="354" fill="#9A6A1E">stub, no provider</text>
<rect x="288" y="298" width="122" height="70" rx="7" fill="#EEF3F1" stroke="#9FB8B2"/><text x="349" y="316" font-family="Consolas, monospace" font-size="11" fill="#55666A">duplicates.py</text><text x="349" y="336" font-size="12.5" font-weight="700">Duplicate check</text><text x="349" y="354">warnings only</text>
<rect x="420" y="298" width="122" height="70" rx="7" fill="#EEF3F1" stroke="#9FB8B2"/><text x="481" y="316" font-family="Consolas, monospace" font-size="11" fill="#55666A">review.py</text><text x="481" y="336" font-size="12.5" font-weight="700">Review</text><text x="481" y="354">decisions + rules</text>
<rect x="552" y="298" width="122" height="70" rx="7" fill="#EEF3F1" stroke="#9FB8B2"/><text x="613" y="316" font-family="Consolas, monospace" font-size="11" fill="#55666A">audit.py</text><text x="613" y="336" font-size="12.5" font-weight="700">Audit</text><text x="613" y="354">append-only events</text>
</g>
<line x1="350" y1="382" x2="350" y2="406" stroke="#1D3B3A" stroke-width="1.6" marker-end="url(#a1)"/>
<text x="360" y="399" font-size="11" font-style="italic" fill="#55666A">db.py · sqlite3 and local files</text>
<rect x="10" y="408" width="410" height="86" rx="10" fill="#1D3B3A"/>
<text x="26" y="432" font-size="11" font-weight="700" fill="#E0C48F" letter-spacing="0.5">STORAGE</text>
<text x="26" y="452" font-size="13.5" font-weight="700" fill="#FFFFFF">data/mattertrace.db — SQLite database</text>
<text x="26" y="470" font-size="11" fill="#CFE3DD">documents · candidates · warnings · decisions · audit</text>
<text x="26" y="486" font-size="11" fill="#CFE3DD">Triggers: append-only history, no document deletion</text>
<rect x="430" y="408" width="260" height="86" rx="10" fill="#2E5753"/>
<text x="446" y="452" font-size="13.5" font-weight="700" fill="#FFFFFF">data/originals/</text>
<text x="446" y="470" font-size="11" fill="#CFE3DD">original files, written once</text>
<text x="446" y="486" font-size="11" fill="#CFE3DD">named by stable DOC- ID</text>
</svg>
<figcaption><strong>Figure 1. MatterTrace architecture.</strong> One local application in three layers. The AI interface (dashed) has only a stub implementation. No cloud services or external APIs are used.</figcaption>
</figure>

- **Presentation layer.** `app.py` shows the pages and only calls service functions. Hiding a button is never the security control.
- **Service layer.** Every function receives the authenticated session and re-checks the user's role, matter access and the allowed status change before it acts.
- **Storage layer.** SQLite triggers make the audit and decision history append-only, block document deletion and prevent changes to identity fields, even if the application code tried to.

### 4.2 End-to-end workflow

<figure class="diagram">
<svg viewBox="0 0 700 618" xmlns="http://www.w3.org/2000/svg" font-family="Segoe UI, Calibri, Arial, sans-serif" role="img" aria-label="MatterTrace workflow from upload to recorded human decision, with exception branches">
<defs>
<marker id="b1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1D3B3A"/></marker>
<marker id="b2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#A64B2F"/></marker>
</defs>
<g font-size="11.5" fill="#1E2B2A">
<rect x="20" y="8" width="330" height="54" rx="8" fill="#EEF3F1" stroke="#9FB8B2"/><text x="34" y="30" font-size="13.5" font-weight="700" fill="#1D3B3A">1  Upload</text><text x="34" y="49">PDF/TXT up to 10 MB + source type</text>
<rect x="20" y="86" width="330" height="54" rx="8" fill="#EEF3F1" stroke="#9FB8B2"/><text x="34" y="108" font-size="13.5" font-weight="700" fill="#1D3B3A">2  Register</text><text x="34" y="127">DOC- ID + SHA-256; original stored once</text>
<rect x="20" y="164" width="330" height="54" rx="8" fill="#EEF3F1" stroke="#9FB8B2"/><text x="34" y="186" font-size="13.5" font-weight="700" fill="#1D3B3A">3  Extract text</text><text x="34" y="205">One segment per PDF page or TXT paragraph</text>
<rect x="20" y="242" width="330" height="54" rx="8" fill="#EEF3F1" stroke="#9FB8B2"/><text x="34" y="264" font-size="13.5" font-weight="700" fill="#1D3B3A">4  Suggest matters</text><text x="34" y="283">Rules score permitted matters; AI stub checked</text>
<rect x="20" y="320" width="330" height="54" rx="8" fill="#EEF3F1" stroke="#9FB8B2"/><text x="34" y="342" font-size="13.5" font-weight="700" fill="#1D3B3A">5  Check duplicates</text><text x="34" y="361">Compare with documents the user may see</text>
<rect x="20" y="398" width="160" height="54" rx="8" fill="#CFE3DD" stroke="#7FA89E"/><text x="100" y="420" text-anchor="middle" font-size="13" font-weight="700" fill="#1D3B3A">Candidate Ready</text><text x="100" y="439" text-anchor="middle" font-size="11">clear single best match</text>
<rect x="190" y="398" width="160" height="54" rx="8" fill="#F6ECD9" stroke="#B9822B"/><text x="270" y="420" text-anchor="middle" font-size="13" font-weight="700" fill="#7A5416">Needs Review</text><text x="270" y="439" text-anchor="middle" font-size="11">low score · tie · warning</text>
<rect x="20" y="476" width="330" height="54" rx="8" fill="#FFFFFF" stroke="#B9822B" stroke-width="2"/><text x="34" y="498" font-size="13.5" font-weight="700" fill="#1D3B3A">6  Human review</text><text x="34" y="517">Confirm · Correct · Reject · Escalate</text>
<rect x="20" y="554" width="330" height="54" rx="8" fill="#1D3B3A"/><text x="34" y="576" font-size="13.5" font-weight="700" fill="#FFFFFF">7  Decision recorded</text><text x="34" y="595" fill="#CFE3DD">Append-only decision + audit event</text>
</g>
<g stroke="#1D3B3A" stroke-width="1.6">
<line x1="185" y1="62" x2="185" y2="84" marker-end="url(#b1)"/>
<line x1="185" y1="140" x2="185" y2="162" marker-end="url(#b1)"/>
<line x1="185" y1="218" x2="185" y2="240" marker-end="url(#b1)"/>
<line x1="185" y1="296" x2="185" y2="318" marker-end="url(#b1)"/>
<line x1="100" y1="374" x2="100" y2="396" marker-end="url(#b1)"/>
<line x1="270" y1="374" x2="270" y2="396" marker-end="url(#b1)"/>
<line x1="100" y1="452" x2="100" y2="474" marker-end="url(#b1)"/>
<line x1="270" y1="452" x2="270" y2="474" marker-end="url(#b1)"/>
<line x1="185" y1="530" x2="185" y2="552" marker-end="url(#b1)"/>
</g>
<g font-size="11.5" fill="#1E2B2A">
<rect x="410" y="8" width="270" height="54" rx="8" fill="#F8E6DF" stroke="#A64B2F"/><text x="424" y="30" font-size="13" font-weight="700" fill="#A64B2F">Upload rejected</text><text x="424" y="49">Clear message, attempt logged, nothing stored</text>
<rect x="410" y="164" width="270" height="54" rx="8" fill="#F8E6DF" stroke="#A64B2F"/><text x="424" y="186" font-size="13" font-weight="700" fill="#A64B2F">Processing Failed</text><text x="424" y="205">Reason shown; retry or assign manually</text>
<rect x="410" y="242" width="270" height="54" rx="8" fill="#F8E6DF" stroke="#A64B2F"/><text x="424" y="264" font-size="13" font-weight="700" fill="#A64B2F">AI output problem</text><text x="424" y="283">Output discarded; result → Needs Review</text>
<rect x="410" y="320" width="270" height="54" rx="8" fill="#F6ECD9" stroke="#B9822B"/><text x="424" y="342" font-size="13" font-weight="700" fill="#7A5416">Warning raised</text><text x="424" y="361">Duplicate, conflict or other version</text>
<rect x="410" y="476" width="270" height="54" rx="8" fill="#F8E6DF" stroke="#A64B2F"/><text x="424" y="498" font-size="13" font-weight="700" fill="#A64B2F">Escalated</text><text x="424" y="517">Only a supervising attorney resolves it</text>
</g>
<g stroke="#A64B2F" stroke-width="1.5" stroke-dasharray="5 3">
<line x1="350" y1="35" x2="408" y2="35" marker-end="url(#b2)"/>
<line x1="350" y1="191" x2="408" y2="191" marker-end="url(#b2)"/>
<line x1="350" y1="269" x2="408" y2="269" marker-end="url(#b2)"/>
<line x1="350" y1="347" x2="408" y2="347" marker-end="url(#b2)"/>
<line x1="350" y1="503" x2="408" y2="503" marker-end="url(#b2)"/>
</g>
<g font-size="11" fill="#55666A">
<line x1="414" y1="573" x2="444" y2="573" stroke="#1D3B3A" stroke-width="1.6"/><text x="452" y="577">normal path</text>
<line x1="414" y1="595" x2="444" y2="595" stroke="#A64B2F" stroke-width="1.5" stroke-dasharray="5 3"/><text x="452" y="599">exception or warning branch</text>
</g>
</svg>
<figcaption><strong>Figure 2. End-to-end workflow.</strong> Neither Candidate Ready nor Needs Review is a confirmation. Only an authorized reviewer's action in step 6 produces Confirmed, Corrected, Rejected or Escalated. An unexpected error at any step is rolled back and becomes Processing Failed.</figcaption>
</figure>

### 4.3 Components (Assignment 2 mapping)

| Assignment 2 component | Implementation | Notes |
|---|---|---|
| 1. Intake UI / API | `app.py` Upload page, `intake.py` | Checks type, size, emptiness and source type; strips folder paths from file names |
| 2. Access Control | `auth.py` | PBKDF2 password login, three roles, matter-scoped visibility |
| 3. Document Store | `intake.py` | Original written once (exclusive create), named by document ID |
| 4. Metadata / Matter Repository | `db.py` | SQLite schema and triggers |
| 5. Text Extraction | `extraction.py` | `pypdf` per page; TXT per paragraph |
| 6. Candidate Retrieval | `pipeline.py`, `matching.py` | Only matters the user may access are considered |
| 7. AI Matching Service | `matching.py` (rules), `ai_service.py` (stub) | Rule-based matcher; replaceable AI interface with output validation |
| 8. Duplicate / Conflict Checker | `duplicates.py` | Checksum, reference/amount/date, text similarity |
| 9. Review Workbench | `app.py` Review queue | Evidence, warnings, allowed actions, original download, extracted text, history |
| 10. Decision / Audit Service | `review.py`, `audit.py` | Re-checks permission and transition rules before saving |
| 11. Exception Queue | Review queue filter | Not a separate component (see Section 10) |

### 4.4 Technology choices

| Technology | Version tested | Reason |
|---|---|---|
| Python | 3.13.7 | Readable, with a useful standard library (`sqlite3`, `hashlib`) |
| Streamlit | 1.67.0 | A working web interface from plain Python, with no separate front end |
| SQLite | Python built-in | No server to install; triggers enforce the append-only rules |
| pypdf | 7.1.1 | Pure-Python PDF text extraction by page |
| pytest | 9.2.0 | Simple, widely used test framework |

No cloud services, external APIs, API keys or extra frameworks are used.

## 5. Requirement Analysis

### 5.1 Scope

**In scope:** the bounded workflow shown in Figure 2, for PDF and TXT documents and synthetic matters.

**Out of scope** in Assignments 1 and 2, and still out of scope:

- legal analysis and strategy
- chronology generation
- case valuation and negotiation
- task management
- full document management
- integration with a real case-management system

**Also excluded from the prototype:**

- a real AI provider or any cloud service
- file types other than PDF and TXT
- OCR
- production deployment
- real client data

### 5.2 Changes since Assignments 1 and 2

The requirements baseline is the Assignment 2 version. It carried forward Assignment 1's FR-01 to FR-09 and NFR-01 to NFR-09, and added FR-10, NFR-10 and NFR-11. Implementation produced these further updates:

| Area | Assignments 1–2 | Final prototype |
|---|---|---|
| AI matching | AI-assisted matching planned | A deterministic rule-based matcher does the matching. The AI interface exists with a stub that returns no suggestions. |
| Roles | Paralegal, attorney, records custodian | Paralegal, attorney and intake clerk. Matter access is set in the seed data instead of by a custodian. |
| Escalation | A next step after review | A real **Escalated** status that only an attorney can resolve |
| Duplicate scope | Open question: within one matter or across matters? | Compared with every document the uploading user may see, across matters |
| Exception Queue | Separate component | A filter of the Review queue |

### 5.3 Functional requirements

The status values are:

- **Implemented and tested:** the behavior exists in the code, and at least one automated test checks it.
- **Partial:** part of the requirement is met.
- **Met by design:** satisfied by how the project is built, but no automated test checks it.

<div class="req" markdown="1">

| ID | Requirement (summary) | Status | Evidence |
|---|---|---|---|
| FR-01 | Register each document with a unique ID, source, timestamp, file type and initial status | Implemented and tested | `test_valid_upload_registers_metadata_and_preserves_original`; four invalid-upload cases rejected |
| FR-02 | Propose a candidate matter from the content and permitted matter metadata | Implemented and tested | Clear-match, similar-name and ambiguous tests (rule-based matcher; AI service is a stub) |
| FR-03 | Give source references for each candidate | Implemented and tested | `test_every_candidate_has_a_source_reference`, `test_metadata_evidence_is_used_and_referenced` |
| FR-04 | Flag likely duplicates, other versions and conflicts | Implemented and tested | Exact-duplicate, conflict, near-duplicate and unrelated-document tests |
| FR-05 | Let an authorized reviewer confirm, correct or reject | Implemented and tested | Review tests; Escalate was also implemented |
| FR-06 | Record candidate, action, reviewer, time and resulting status | Implemented and tested | `test_confirm_records_reviewer_from_session`, `test_correct_keeps_original_candidate_in_history` |
| FR-07 | Prevent an unreviewed candidate from being treated as confirmed | Implemented and tested | Statuses stay unconfirmed until a reviewer acts; a clerk calling the service directly is refused |
| FR-08 | Preserve originals and possible duplicates; never auto-delete or merge | Implemented and tested | `test_exact_duplicate_is_flagged_and_both_files_preserved`, `test_flag_review_never_deletes_documents`, database triggers |
| FR-09 | Restrict access to users authorized for the matter | Implemented and tested | `test_cross_matter_access_is_denied_and_logged` |
| FR-10 | Handle missing metadata, unreadable files, errors and low confidence without silent confirmation | Implemented and tested | Unreadable PDF, binary TXT, faulty AI output, unexpected error and low-confidence tests |

</div>

### 5.4 Nonfunctional requirements

<div class="req nfr" markdown="1">

| ID | Category | Status | Evidence and notes |
|---|---|---|---|
| NFR-01 | Privacy | Met by design | All data is synthetic; matter-scoped access is tested under NFR-02 |
| NFR-02 | Security | Implemented and tested | Login required; role and matter checks in the service layer; denials logged |
| NFR-03 | Source traceability | Implemented and tested | Every candidate and warning points to a segment, metadata field or linked document |
| NFR-04 | Review status | Implemented and tested | All six required statuses exist, plus Received, Processing and Escalated. Status colours were checked by eye only. |
| NFR-05 | Readability | **Partial** | One review screen shows candidate, evidence, warnings, status and actions. **No usability walkthrough was done.** |
| NFR-06 | Response time | Implemented and tested | 20-page synthetic PDF ready in about 0.1 s against a 2-minute target (rules and stub only) |
| NFR-07 | AI operating conditions | Implemented and tested | Low, ambiguous and unsupported results go to Needs Review; threshold configurable (0.60) |
| NFR-08 | Retained human authority | Implemented and tested | No code path confirms, deletes or merges automatically |
| NFR-09 | Auditability | Implemented and tested | `test_history_survives_multiple_decisions`, `test_audit_and_decision_history_are_append_only` |
| NFR-10 | Reliability / failure handling | **Partial** | Extraction, AI, validation and unexpected-error failures are tested. **A storage (disk-write) failure is not tested.** |
| NFR-11 | Data integrity | Implemented and tested | Stable `DOC-` IDs; database blocks changes to identity fields |

</div>

**Summary:**

- All 10 functional requirements are implemented and tested.
- Of the 11 nonfunctional requirements:
    - 8 are implemented and tested.
    - 1 is met by design (NFR-01).
    - 2 are partial (NFR-05, NFR-10).

## 6. Solution Design

### 6.1 Matter matching

The matcher checks each **permitted** matter for five signals in the document text and metadata. Each signal found adds a fixed weight:

<div class="narrow" markdown="1">

| Signal | Weight |
|---|---|
| Matter number | 0.50 |
| Claim number | 0.50 |
| Client name | 0.35 |
| Client date of birth | 0.25 |
| Incident date | 0.10 |

</div>

- **Score.** The sum of the weights found, capped at 1.0. Up to three candidates are kept, each with every passage that produced a signal.
- **Uncertainty label.** High at 0.85 or above; Medium from the threshold up to 0.85; Low below the threshold.
- **Status rule.** A result is **Candidate Ready** only if the best score is at or above the threshold (default 0.60) and none of the following applies:
    - another matter scores within 0.15 of it
    - there is a duplicate or conflict warning
    - there is an AI-service problem
    - the AI and the rules disagree on the best matter

    Otherwise it is **Needs Review**, with the reasons listed. Neither status is a confirmation.

Because the rules are fixed, the same document always gets the same result, and every score can be explained from the evidence shown.

### 6.2 Duplicate and conflict checks

A new document is compared with every document the uploading user may see. Documents the user cannot see are never compared or revealed. Each result is a **warning** linked to the other document. Nothing is deleted, merged or replaced.

| Warning | Rule |
|---|---|
| Exact duplicate | Identical SHA-256 checksum (byte-identical file) |
| Possible conflict | Same reference number (such as an invoice number), but a different amount or date of service |
| Possible duplicate / other version | Same reference number with no conflicting values, or word-trigram text overlap of 0.70 or more |

### 6.3 AI service interface (stub)

`ai_service.py` defines a replaceable interface and a `StubAIService` that returns no suggestions. A future provider would have to return this structure:

```
{"candidates": [{"matter_id", "confidence", "evidence_segment_ids"}]}
```

Output is treated as untrusted. A suggestion is kept only if all three of these hold:

- the structure is valid
- the matter is one the user may access
- it cites at least one real text segment of the document

A timeout, malformed output, an invented matter or missing evidence sends the result to Needs Review, and the raw output is never stored or shown. The tests check this with fake AI services written for the tests.

### 6.4 Document status model

| Status | Meaning | Next steps allowed |
|---|---|---|
| Received | File and source registered | Processing |
| Processing | Extraction and matching running | Candidate Ready, Needs Review, Processing Failed |
| Candidate Ready | Clear suggestion; **not confirmed** | Confirm, Correct, Reject, Escalate |
| Needs Review | Low score, tie, warning or AI problem | Confirm, Correct, Reject, Escalate, Retry |
| Confirmed | Reviewer accepted the suggested matter | Correct (new history entry; old entries kept) |
| Corrected | Reviewer assigned a different matter | Correct again |
| Rejected | Reviewer rejected the suggestions (note required) | Correct (manual assignment), Escalate, Retry |
| Escalated | Sent to a supervising attorney (note required) | Attorney only: Confirm, Correct, Reject |
| Processing Failed | File could not be processed | Retry, Correct (manual assignment), Escalate. **Cannot be confirmed.** |

### 6.5 Data model

| Table | Purpose | Key rules |
|---|---|---|
| `users`, `matters`, `matter_access` | Demo accounts, synthetic matters, who may see which matter | Passwords stored as salted PBKDF2 hashes |
| `documents` | One row per upload: `DOC-` ID, file name and type, source, time, submitter, SHA-256, status, assigned matter | **Cannot be deleted; identity fields cannot change** |
| `extracted_segments` | Text by page or paragraph | Referenced by evidence |
| `matter_candidates` | Suggestions with score, label, evidence, matcher name and version | Older ones marked Superseded on retry, never deleted |
| `duplicate_candidates` | Duplicate and conflict warnings with evidence | Reviewed separately from the matter decision |
| `review_decisions` | Reviewer (from the session), action, note, resulting status, time | **Append-only** |
| `audit_events` | Every other action, including denied attempts | **Append-only** |

### 6.6 Security, privacy and human oversight

**Authentication and authorization.**

- Every service call requires a session issued by `login()`.
- Role and matter checks run in the service layer, and tests call the services directly as unauthorized users to prove it.
- A missing document and a forbidden one return the same "not found or not authorized" message.

**Logging.** Denied access attempts and failed logins are recorded with the user and the time.

**Safe input and output.**

- Uploads are checked for type, size and content.
- Folder paths are stripped from file names, and originals are stored under generated IDs.
- Users never see stack traces.

**Privacy.** Only synthetic data is used. The `data/` folder is excluded from Git.

**Human oversight.**

- No code path confirms a matter association or deletes, merges or replaces a document.
- Only paralegals and attorneys can review, and only attorneys can resolve escalations.
- The reviewer's identity always comes from the session, never from form input.

**All final matter-association decisions remain with authorized humans.**

### 6.7 Retry

Retry is allowed from Processing Failed, Needs Review and Rejected. It keeps the same document ID and reuses the extracted text. Earlier unreviewed candidates and warnings are marked Superseded and kept in the history.

## 7. Implementation Process

### 7.1 How the prototype was built

1. **Baseline.** The requirements (FR-01 to FR-10, NFR-01 to NFR-11) and the 11-component architecture came from Assignments 1 and 2. They were kept as the specification.
2. **Data layer first.** The SQLite schema and its triggers were written first, so that the append-only and no-delete rules held before any feature used them.
3. **Service modules.** Each Assignment 2 component became a plain Python module (Section 4.3). Authorization and status rules were placed inside the services, not in the user interface.
4. **User interface.** The Streamlit pages were built on top of the services and call only service functions.
5. **Synthetic data.** The seed script creates four matters, four existing records and nine sample documents. Each sample is designed to trigger one scenario.
6. **Automated tests.** Tests were written per requirement and per failure path, and errors they found were fixed until all 52 passed.
7. **Manual testing.** The author ran the application in the browser and tested the main scenarios by hand (Section 8.3).
8. **Documentation.** The README, CONTRIBUTING guide, license and this report were written to match the code.

Generative AI tools were used during this process, as disclosed in Section 11.

### 7.2 Planned versus implemented

| Planned feature (Assignments 1–2) | Final prototype |
|---|---|
| Upload with source metadata | **Implemented.** PDF and TXT up to 10 MB, seven source types, optional description |
| Preserve originals with a stable ID | **Implemented.** `DOC-` + 12 hex characters, SHA-256 checksum, written once |
| Text extraction with page references | **Implemented.** PDF per page; TXT per paragraph |
| AI-assisted matter matching | **Partly implemented.** Rule-based matcher; the AI interface, validation and error handling exist, but the only AI implementation is a **stub** |
| Model name and version recorded | **Implemented.** Stored with each candidate (for example `rules` 1.0) |
| Duplicate / conflict detection | **Implemented.** Exact, conflict and other-version warnings with evidence |
| Review: confirm, correct, reject, escalate | **Implemented.** Warnings can also be confirmed, dismissed or escalated. |
| Escalated item returns to the paralegal | **Not implemented.** The attorney resolves escalations directly. |
| Separate Exception Queue | **Not implemented as a component.** Shown through a Review queue filter |
| Source preview | **Partly implemented.** Original-file download and full extracted text; no inline PDF viewer |
| Encryption at rest | **Not implemented** |
| OCR for scanned documents | **Not implemented.** Scanned PDFs fail clearly and go to manual assignment. |
| Append-only audit history | **Implemented** in both the application and the database |

### 7.3 User interface

| Page | Who | What it shows |
|---|---|---|
| Login | Everyone | Username and password, plus a panel listing the demo accounts |
| Upload | All roles | File, source type and description. The resulting status is shown after analysis. |
| Review queue | Paralegals, attorney (clerk: view only) | Documents the user may see. Opening one shows the status badge, a "candidates only" banner, metadata, original download, candidates with evidence, warnings with their own actions, the allowed decision actions, retry, extracted text and history. |
| Audit log | Attorney only | The full audit history. The service refuses this page for other users. |

### 7.4 Synthetic data

| Matter | Client |
|---|---|
| MT-1001 | Daniel Reyes |
| MT-1002 | Grace Okafor |
| MT-1003 | Erik Lindqvist |
| MT-1004 | Daniela Reyes (deliberately similar to MT-1001) |

The seed also creates four existing documents for the duplicate checks to compare against. All names, dates, claim numbers and amounts are invented.

### 7.5 Configuration

Dependency versions are pinned in `requirements.txt` (Streamlit 1.67.0, pypdf 7.1.1, pytest 9.2.0). `pytest.ini` sets the test folder. `mattertrace/config.py` holds the defaults, and these environment variables can override them:

| Environment variable | Default | Meaning |
|---|---|---|
| `MATTERTRACE_CONFIDENCE_THRESHOLD` | `0.60` | Minimum score for a Candidate Ready result |
| `MATTERTRACE_DATA_DIR` | `./data` | Where the database and original files are stored |
| `MATTERTRACE_AI_SERVICE` | `stub` | `stub` or `none`. No real AI provider is available. |

## 8. Validation Evidence

Three kinds of evidence are reported separately:

- **automated tests (8.1)**
- **scripted checks run during development (8.2)**
- **manual tests performed by the author in the browser (8.3)**

### 8.1 Automated tests

The suite has **52 pytest tests in five files**, and **all 52 pass**. Each test uses its own temporary database and folder, so tests never touch `data/`.

<div class="tests" markdown="1">

| Test file | Tests | What it checks |
|---|---|---|
| `test_intake.py` | 9 | Valid upload and metadata; four invalid uploads rejected and logged; file-name path stripping; identity fields cannot change; bad login logged; unauthenticated upload refused |
| `test_matching.py` | 10 | Clear match with evidence; every candidate has a source reference; similar names; ambiguous and low-confidence documents; threshold boundary and configuration; matter scoping; instructions inside a document do not change behavior |
| `test_duplicates.py` | 6 | Exact duplicate with both files kept; conflict with reason; revised letter flagged; unrelated document not flagged; no comparison with unauthorized documents; warning review deletes nothing |
| `test_review.py` | 13 | Reviewer identity from the session; correction keeps history; notes required; escalation reserved for attorneys; clerk refused even through the service; cross-matter denial logged; append-only history; audit log for attorneys only |
| `test_failures.py` | 14 | Scanned and corrupted PDFs; binary TXT; five kinds of bad AI output sent to review; valid AI suggestion stored with evidence; retry keeps history; unexpected error rolled back; 20-page PDF timing |
| **Total** | **52** | |

</div>

**Recorded runs:**

| Date | Environment | Result |
|---|---|---|
| November 2026 (final development run) | Windows 11 Home, Python 3.13.7, pytest 9.2.0 | `52 passed in 32.20s` |
| 6 December 2026 | Fresh clone of the GitHub repository, new virtual environment | `52 passed` |

To reproduce, run `.\.venv\Scripts\python.exe -m pytest -v`. Appendix A lists every test.

The AI-related tests use **fake AI services written for the tests**. They show that validation and error handling work, not how accurate a real AI model would be.

### 8.2 Scripted checks during development

| Check | Method | Result |
|---|---|---|
| All nine sample documents | Development script through the application services, on a fresh temporary database | Every result matched the expected outcome in Section 9.4 |
| User interface actions | Scripted checks with Streamlit's `AppTest` | A confirm action stored Confirmed and MT-1001. Pat opening Riley's document showed "Access denied". The attorney's audit log displayed. |
| Server start | `streamlit run app.py` and the server health check | The server started and the health check returned "ok" |

### 8.3 Manual tests by the author

The author tested three scenarios in the browser as user `pat`, between 21 and 23 November 2026. Each result below was checked against the application's own database and audit log.

| Sample file | What happened | Final state |
|---|---|---|
| `01_clear_match_reyes_records_request.txt` (clear match) | Candidate MT-1001, score 1.00, High, status Candidate Ready. The author **manually confirmed** it. | **Confirmed** to MT-1001 |
| `02_duplicate_reyes_er_bill.pdf` (duplicate bill) | **Exact duplicate** warning against the existing ER bill (same SHA-256 checksum); status Needs Review. The author **escalated** it with a note for attorney review. | **Escalated, unresolved** |
| `03_conflicting_reyes_er_bill.txt` (conflicting bill) | **Possible conflict** warning: same invoice number INV-44817, but $2,890.00 against $2,340.00 in the existing bill; status Needs Review. The author **escalated** it with a note for attorney review. | **Escalated, unresolved** |

No attorney has resolved either escalation, and no one has confirmed or dismissed the duplicate and conflict warnings themselves. Their final disposition is **not** part of these results. In all three cases, every file remains stored.

File 03 also raised a second conflict warning, against file 02, because file 02 had been uploaded earlier. This is expected, because duplicate checks include the user's own earlier uploads.

The browser file-upload widget is **not** covered by automated tests, because Streamlit's test harness cannot drive it. It was exercised only in these manual tests. The upload logic itself is tested at the service level.

### 8.4 Performance

`test_twenty_page_pdf_is_ready_for_review_within_two_minutes` runs a 20-page synthetic PDF through the full pipeline. It was ready for review in about **0.10 s** (91 ms of pipeline time) in the final run, far below the 2-minute target. This covers the rule-based matcher and the stub only. A real AI provider or OCR would add time that has not been measured.

### 8.5 What the evidence does not show

The tests use synthetic documents written to exercise specific rules. They show that the prototype behaves as designed. They do **not** show:

- how accurate the matcher would be on real legal documents
- how often it would produce false matches or miss duplicates in practice
- whether real paralegals would find the review screen clear

## 9. How Does the System Work?

### 9.1 Bounded end-to-end capability

A logged-in user uploads a PDF or TXT document with its source. MatterTrace then:

1. registers the document and keeps the original unchanged
2. extracts its text
3. suggests up to three matters the user is allowed to see, each with the passages that support it
4. warns about duplicates and conflicts
5. places the document in the Review queue

An authorized reviewer decides the outcome, and the decision is written to an append-only history. The system never makes the decision itself.

### 9.2 Normal path

1. Pat logs in and uploads `01_clear_match_reyes_records_request.txt` with source type "Client upload".
2. The document gets an ID such as `DOC-…`, its checksum is recorded, and the original is stored.
3. The text is split into paragraphs. The matcher finds four MT-1001 signals: the client name, date of birth and claim number (paragraph 2) and the incident date (paragraph 3). Their weights add up to 1.20, which is capped at 1.00.
4. No other matter comes close, and there are no warnings, so the status is **Candidate Ready**. The screen states that this is a candidate only.
5. Pat opens the document in the Review queue. Pat sees the score (1.00, High), each evidence passage with its paragraph number, the original file and the extracted text.
6. Pat chooses **Confirm**. The status becomes **Confirmed**, the matter is assigned, and the decision appears in the document's history with Pat's name and the time.

### 9.3 Exception paths

| Situation | What the system does | What the user can do |
|---|---|---|
| Wrong file type, empty file, file over 10 MB, or no source type | Rejects the upload with a clear message, logs the attempt, stores nothing | Upload a valid file |
| Not logged in, or document belongs to another user's matter | Refuses the action with "not found or not authorized" and logs the attempt | Nothing; access is limited by matter |
| Scanned PDF with no text, corrupted PDF, or binary data in a TXT file | **Processing Failed** with a reason; the original is kept | Retry, assign the matter manually, or escalate. Cannot be confirmed. |
| Best score below 0.60 | **Needs Review**, labelled Low | Correct (choose the matter), reject or escalate |
| Two matters score within 0.15 of each other | **Needs Review**, both candidates shown | Choose the right one with Correct |
| Exact duplicate, conflict or other version | **Needs Review** with a warning linked to the other document; both kept | Confirm, dismiss (note required) or escalate the warning |
| AI service timeout, malformed output, invented or unauthorized matter, no evidence | AI output discarded; **Needs Review** with the reason | Review the rule-based result |
| Unexpected error during processing | Changes rolled back; **Processing Failed** with the error type only | Retry |
| Reviewer is unsure | **Escalate** with a required note | Only the supervising attorney can then confirm, correct or reject |
| Intake clerk tries to review | No review actions shown; the service refuses even a direct call | None; clerks can only upload |

### 9.4 Grader walkthrough with the sample documents

Start from a clean database. Run `.\.venv\Scripts\python.exe -m mattertrace.seed --reset`, then start the app (Section 2.1). For each file, use the **Upload** page with any source type, then open the document from the **Review queue**.

**Step 1: files 01–08 as Pat.** Log in as **`pat`** / `demo123` and upload files 01 to 08.

<div class="walk" markdown="1">

| # | Sample file | Expected result |
|---|---|---|
| 1 | `01_clear_match_reyes_records_request.txt` | Candidate Ready, MT-1001, High, with evidence passages. Try **Confirm**. |
| 2 | `02_duplicate_reyes_er_bill.pdf` | Needs Review with an "Exact duplicate" warning linked to the existing bill |
| 3 | `03_conflicting_reyes_er_bill.txt` | Needs Review with a "Possible conflict" warning: same invoice, different total |
| 4 | `04_ambiguous_two_clients.txt` | Needs Review: MT-1002 and MT-1004 tie at 0.60 |
| 5 | `05_low_confidence_fax_cover.txt` | Needs Review: best score 0.10 is below the 0.60 threshold |
| 6 | `06_scanned_image_only.pdf` | Processing Failed (no text layer), with retry and manual-assignment options |
| 7 | `07_corrupted_file.pdf` | Processing Failed (damaged file), with retry and manual-assignment options |
| 8 | `08_okafor_insurer_letter_revised.txt` | Needs Review with a "Possible duplicate / other version" warning |

</div>

<div class="walk keep" markdown="1">

**Step 2: file 09 as Riley.** Log out, log in as **`riley`** / `demo123`, and upload file 09. This file belongs to matter MT-1003, which only Riley may access. It shows that matching is limited by matter: the matcher only considers matters the uploading user is allowed to see.

| # | Sample file | Expected result |
|---|---|---|
| 9 | `09_lindqvist_pt_note_followup.txt` | As `riley`: Candidate Ready, MT-1003, High. (If Pat uploads the same file, it goes to Needs Review with no candidate, because Pat cannot access MT-1003.) |

</div>

Then try the role checks:

- **Correct a match.** As `pat`, open a document and choose **Correct**. The original suggestion stays in the history.
- **Escalation.** As `pat`, escalate a document with a note. Log in as `avery` to resolve it, and open the **Audit log** page.
- **Access control.** As `riley`, enter one of Pat's document IDs in "open by document ID". Access is denied and the attempt is logged.
- **Role limits.** As `casey`, upload a file. No review actions are offered.

## 10. Limitations and Future Improvements

| Limitation | Effect | Possible improvement |
|---|---|---|
| Rule-based matcher only | Matches exact identifiers, names and dates only (ignoring case and separators); weights not tuned on real data | Tune weights with real data; add fuzzy name matching |
| No real AI provider | The AI interface is a stub; no AI suggestions are produced | Connect a provider behind the existing interface and validation, then measure accuracy and speed |
| No OCR; PDF and TXT only | Scanned PDFs need manual assignment; other formats are rejected | Add OCR with quality warnings; add formats one at a time with tests |
| No encryption at rest | The database and originals in `data/` are readable on disk | Encrypt the database and stored files |
| Shared demo password; no session timeout or lockout | Not suitable for real users | Individual accounts, timeouts, lockout and HTTPS |
| No separate Exception Queue; no return-to-paralegal escalation step | Failures appear in the Review queue; attorneys resolve escalations directly | Dedicated queue with assignment; an "escalation answered" step |
| Gaps in testing | Upload widget tested only manually; storage failure (NFR-10) not tested; no usability walkthrough (NFR-05) | Browser end-to-end test; simulated write failure; walkthrough with users |
| No stakeholder validation | The problem and matching rules are unverified | Interview practicing paralegals and attorneys |
| Local single-machine prototype | Not deployed; not built as a shared multi-user server | Server database and proper hosting before any real use |

## 11. Generative AI Usage Disclosure

Two generative AI tools were used in this project, for different purposes.

| Tool | How it was used |
|---|---|
| ChatGPT (OpenAI) | The author used it to plan the project, understand the requirements, prepare the prompts given to Claude and review results. It also helped draft and organize the Assignment 1 and Assignment 2 reports, as disclosed in those reports. |
| Claude (Anthropic), through Claude Code | Generated and modified the application code, the automated tests and synthetic sample documents, the documentation (README, `CONTRIBUTING.md`) and this report. It also ran the automated tests and fixed the errors they revealed. |

- **Author's role.** The author ran the application personally, reviewed its behavior and performed the manual tests in Section 8.3.
- **Inputs.** The requirements, design decisions and constraints came from the Assignment 1 and 2 reports and from the author's instructions.
- **Data.** Only synthetic data was used in prompts, code and test fixtures. No confidential client, patient or firm information was given to any AI tool.
- **Controls.** The prototype's safety controls are explicit application and database logic, not delegated to an AI model. They cover authentication, authorization, status transitions, deletion restrictions and audit recording.
- **Responsibility.** Claims in this report are based on the code and on test output. The author is responsible for reviewing the code and this report before submission.

## 12. Conclusion

MatterTrace delivers the bounded review loop planned in Assignments 1 and 2: an incoming document becomes a candidate matter with evidence and is checked for duplicates and conflicts. A human then reviews it, and the confirmed, corrected, rejected or escalated result is recorded in an append-only history.

All ten functional requirements are implemented and covered by 52 passing automated tests, and the author tested three main scenarios manually in the browser. The design keeps the system in a supporting role:

- Matching is deterministic and explainable, and the AI interface is only a stub.
- Duplicates and conflicts are warnings, never actions.
- Every final decision is made by an authorized human and recorded.

MatterTrace is a local classroom prototype using synthetic data, not production-ready legal software. The most important next steps are:

1. validate the problem and the matching rules with real paralegals and attorneys
2. run a usability walkthrough
3. only then consider a real AI provider, OCR, and the security controls that real client data would require

## 13. References

1. Quintero, M. *MatterTrace: Source-Traceable Document Intake for Personal-Injury Practice — Assignment 1 Solution Design Report.* CEN 4010, 2026.
2. Quintero, M. *MatterTrace — Assignment 2: Solution Architecture and Design.* CEN 4010, 2026.
3. CEN 4010 course materials. *Scenario: Injure Law Office* (course-provided scenario).
4. MatterTrace source code repository. https://github.com/mathewquinte2025/Matter-Trace
5. Streamlit documentation. https://docs.streamlit.io
6. pypdf documentation. https://pypdf.readthedocs.io
7. SQLite documentation (`CREATE TRIGGER`). https://www.sqlite.org/lang_createtrigger.html
8. pytest documentation. https://docs.pytest.org
9. Python Software Foundation. `hashlib`, including `pbkdf2_hmac`. https://docs.python.org/3/library/hashlib.html

<div class="appendix" markdown="1">

## Appendix A. Automated Test Inventory

Final development run: Windows 11 Home, Python 3.13.7, pytest 9.2.0. Result: **52 passed in 32.20s**.

| # | Test | Result |
|---|---|---|
| 1 | test_duplicates.py::test_exact_duplicate_is_flagged_and_both_files_preserved | Passed |
| 2 | test_duplicates.py::test_conflicting_version_is_flagged_with_reason | Passed |
| 3 | test_duplicates.py::test_revised_letter_is_flagged_as_near_duplicate | Passed |
| 4 | test_duplicates.py::test_unrelated_document_is_not_flagged | Passed |
| 5 | test_duplicates.py::test_duplicate_check_does_not_compare_against_unauthorized_documents | Passed |
| 6 | test_duplicates.py::test_flag_review_never_deletes_documents | Passed |
| 7 | test_failures.py::test_unreadable_pdf_fails_visibly_and_keeps_original[06_scanned_image_only.pdf] | Passed |
| 8 | test_failures.py::test_unreadable_pdf_fails_visibly_and_keeps_original[07_corrupted_file.pdf] | Passed |
| 9 | test_failures.py::test_binary_data_in_txt_fails_visibly | Passed |
| 10 | test_failures.py::test_failed_document_without_candidates_is_routed_to_attorney | Passed |
| 11 | test_failures.py::test_bad_ai_output_goes_to_review_never_confirmed[timeout] | Passed |
| 12 | test_failures.py::test_bad_ai_output_goes_to_review_never_confirmed[malformed] | Passed |
| 13 | test_failures.py::test_bad_ai_output_goes_to_review_never_confirmed[hallucinated] | Passed |
| 14 | test_failures.py::test_bad_ai_output_goes_to_review_never_confirmed[unauthorized] | Passed |
| 15 | test_failures.py::test_bad_ai_output_goes_to_review_never_confirmed[untraceable] | Passed |
| 16 | test_failures.py::test_valid_ai_suggestion_is_stored_as_traceable_candidate | Passed |
| 17 | test_failures.py::test_retry_after_ai_recovers_keeps_same_document_and_history | Passed |
| 18 | test_failures.py::test_retry_not_allowed_on_confirmed_document | Passed |
| 19 | test_failures.py::test_unexpected_error_becomes_processing_failed | Passed |
| 20 | test_failures.py::test_twenty_page_pdf_is_ready_for_review_within_two_minutes | Passed |
| 21 | test_intake.py::test_valid_upload_registers_metadata_and_preserves_original | Passed |
| 22 | test_intake.py::test_invalid_uploads_…[report.docx — unsupported file type] | Passed |
| 23 | test_intake.py::test_invalid_uploads_…[empty.txt — empty file] | Passed |
| 24 | test_intake.py::test_invalid_uploads_…[note.txt — source type required] | Passed |
| 25 | test_intake.py::test_invalid_uploads_…[note.txt — unknown source type] | Passed |
| 26 | test_intake.py::test_filename_path_components_are_stripped | Passed |
| 27 | test_intake.py::test_document_identity_fields_cannot_be_changed_or_deleted | Passed |
| 28 | test_intake.py::test_login_rejects_bad_password_and_logs_it | Passed |
| 29 | test_intake.py::test_unauthenticated_upload_is_refused | Passed |
| 30 | test_matching.py::test_clear_match_produces_traceable_candidate | Passed |
| 31 | test_matching.py::test_every_candidate_has_a_source_reference | Passed |
| 32 | test_matching.py::test_metadata_evidence_is_used_and_referenced | Passed |
| 33 | test_matching.py::test_similar_client_names_do_not_cross_match | Passed |
| 34 | test_matching.py::test_ambiguous_document_requires_review | Passed |
| 35 | test_matching.py::test_low_confidence_requires_review | Passed |
| 36 | test_matching.py::test_threshold_boundary | Passed |
| 37 | test_matching.py::test_threshold_is_configurable | Passed |
| 38 | test_matching.py::test_candidates_only_include_matters_the_user_can_access | Passed |
| 39 | test_matching.py::test_document_instructions_do_not_change_behavior | Passed |
| 40 | test_review.py::test_confirm_records_reviewer_from_session | Passed |
| 41 | test_review.py::test_correct_keeps_original_candidate_in_history | Passed |
| 42 | test_review.py::test_history_survives_multiple_decisions | Passed |
| 43 | test_review.py::test_reject_and_escalate_require_a_note | Passed |
| 44 | test_review.py::test_escalated_item_can_only_be_resolved_by_attorney | Passed |
| 45 | test_review.py::test_intake_clerk_cannot_confirm_even_by_calling_the_service | Passed |
| 46 | test_review.py::test_cross_matter_access_is_denied_and_logged | Passed |
| 47 | test_review.py::test_cannot_correct_to_a_matter_the_reviewer_cannot_access | Passed |
| 48 | test_review.py::test_invalid_requests_are_rejected | Passed |
| 49 | test_review.py::test_failed_document_cannot_be_confirmed_only_manually_assigned | Passed |
| 50 | test_review.py::test_flag_dismiss_requires_note_and_cannot_be_reviewed_twice | Passed |
| 51 | test_review.py::test_audit_and_decision_history_are_append_only | Passed |
| 52 | test_review.py::test_full_audit_log_is_attorney_only | Passed |

</div>
