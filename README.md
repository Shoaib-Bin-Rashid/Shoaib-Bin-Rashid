<div align="center">

# Shoaib Bin Rashid (`R3D_XplOiT`)

**Junior VAPT Engineer | Cybersecurity, Software Engineering & Quality Assurance**

Final-Semester CSE Undergraduate (RUET) · Junior VAPT Engineer @ Cyenetic Solutions Ltd. · General Secretary @ RUET Cyber Security Club

<p>
  <a href="https://github.com/Shoaib-Bin-Rashid/engineering-articles">
    <img src="https://img.shields.io/badge/Engineering_Articles-8_Guides_+_Brief-10B981?style=for-the-badge" alt="Engineering Articles"/>
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/shoaib-bin-rashid">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  &nbsp;
  <a href="https://hackerone.com/r3d_xploit">
    <img src="https://img.shields.io/badge/HackerOne-494649?style=for-the-badge&logo=hackerone&logoColor=white" alt="HackerOne"/>
  </a>
  &nbsp;
  <a href="https://medium.com/@shoaibbinrashid11">
    <img src="https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"/>
  </a>
  &nbsp;
  <a href="mailto:shoaibbinrashid11@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

</div>

---

## Engineering Focus

I build software, design automated verification harnesses to try to break it, evaluate competing implementations for subtle correctness and security defects, and document reproducible engineering findings.

- **AI Code Evaluation & Benchmarking:** Multi-language task authoring, reference implementations, discriminative test suites, grading rubrics, and subtle failure analysis (`Python`, `C++17`, `TypeScript`).
- **QA & Test Automation:** Playwright + Pytest Page Object Model suites, exhaustive state-matrix testing, Gherkin acceptance specifications, and CI verification.
- **Application Security (VAPT):** Junior VAPT Engineer contributing to authorized web, API, browser, Android and iOS security assessments and remediation retests.
- **Systems & Product Engineering:** Native macOS utilities (`Objective-C`, `AppKit`, `IOKit`, `Swift 6`) and offline-first full-stack applications (`TypeScript`, `React`, `Next.js`, `PostgreSQL`).
- **ML Security Research:** Undergraduate B.Sc. thesis in progress on machine-learning detection of DNS data exfiltration (unpublished).

---

## Flagship Repositories

| Repository | Domain | Stack | Verified Highlights |
| :--- | :--- | :--- | :--- |
| [**CodeJudge-Lab**](https://github.com/Shoaib-Bin-Rashid/codejudge-lab) | Code Evaluation Harness | Python, C++17, TypeScript, CI | **100 coding tasks + 30 small bug-fix tasks**, each with reference, alternative and deliberately flawed solutions; `360` control runs: all `60` valid patches accepted, all `60` negative controls rejected. Author-written controls; no model solve rate is claimed |
| [**SQL-Systems-Eval-Lab**](https://github.com/Shoaib-Bin-Rashid/sql-systems-eval-lab) | SQL & Data Integrity Eval | SQL, SQLite, Python, Pytest, CI | **15 SQL tasks** (`49` assertions, `31/31` pytest): joins, NULL traps, `EXPLAIN` covering indexes, ACID transfers, multi-tenant SQLi guards |
| [**QA Acceptance Lab**](https://github.com/Shoaib-Bin-Rashid/qa-acceptance-lab) | QA & Regression Verification | Python, WSGI, Gherkin, Playwright, CI | **54 Gherkin-mapped tests in CI** catching **15/15** self-seeded bugs; 3 Chromium Playwright journeys run locally |
| [**Engineering Reliability Lab**](https://github.com/Shoaib-Bin-Rashid/engineering-reliability-lab) | Backend & Reliability | FastAPI, PostgreSQL 18, Redis, Docker, CI | ACID ledger with idempotency keys and ordered row locking, incident runbook, **one local 2,000-request run** (`0` errors, `p95 84.04 ms`; a laptop test, not production load) |
| [**ML Leakage Audit Kit**](https://github.com/Shoaib-Bin-Rashid/ml-leakage-audit-kit) | ML Evaluation Integrity | Python (pure stdlib), Pytest, CI | `dropna()` selection-bias auditor, metadata leakage detector, predictor-group K-fold, ECE/Brier calibration collapse guard, SHA-256 manifests (**58 tests passing**) |
| [**MacPulse**](https://github.com/Shoaib-Bin-Rashid/MacPulse) | Native macOS Utility | Objective-C, AppKit, IOKit, Universal DMG | Event-driven keep-awake utility (`v1.0.0` release, ad-hoc signed); automated **3,840-state matrix** with four invariants per state (simulated power source) and a 5,000-operation lock stress test |
| [**Security Reporting & QA Showcase**](https://github.com/Shoaib-Bin-Rashid/security-reporting-qa-showcase) | Security Reporting & QA | Python, CVSS v3.1, PDF Gen, Pytest | Reporting QA engine on fully synthetic reports: CVSS v3.1 calculator, deduplicator, retest verifier, redaction guard (**57 tests passing**) |
| [**CTF Evaluation Methodology**](https://github.com/Shoaib-Bin-Rashid/ctf-evaluation-methodology) | Evaluation Engineering | Python, Pytest, CI | Bridges CTF problem setting to AI evaluation: 6-dimension anti-AI rubric, difficulty calibration stats, dual-control harness (**42 tests passing**) |
| [**Agent Powerpack Skills**](https://github.com/Shoaib-Bin-Rashid/agent-powerpack-skills) | AI Engineering Workflows | Bash, Markdown, Multi-Agent Specs, CI | **`v1.0.0` release**: 6 cross-harness skills (`/teamform`, `/hard-review`, `/ctf-author`, `/ctf-verify`, `/karpathy`, `/apple-design`), **47/47 installer & schema checks passing** |
| [**Engineering Articles**](https://github.com/Shoaib-Bin-Rashid/engineering-articles) | Technical Writing & Research | Markdown | **`v1.0.0`**: **8 evidence-backed technical articles** + DNS Data Exfiltration reproducibility & data-leakage audit brief |
| [**Engineering Design & Debugging Lab**](https://github.com/Shoaib-Bin-Rashid/engineering-design-and-debugging-lab) | System Design, Debugging & DSA | Python, Mermaid, Pytest, CI | **`v1.1.0`**: **12 System Design ADRs** (Mermaid + SLOs) + **15 executable debugging labs** + **14-topic differential-tested DSA oracle** (**60 tests passing**) |

### Additional Security & Engineering Tooling
- [**ReconXploit**](https://github.com/Shoaib-Bin-Rashid/ReconXploit) — 7-phase FastAPI + React + CLI reconnaissance automation platform
- [**jwtXploit**](https://github.com/Shoaib-Bin-Rashid/jwtXploit) — Python JWT security testing CLI (`alg:none`, key confusion, header injection)
- [**RsaXploit**](https://github.com/Shoaib-Bin-Rashid/RsaXploit) & [**CipherXploit**](https://github.com/Shoaib-Bin-Rashid/CipherXploit) — Automated cryptanalysis and cipher solving frameworks
- [**PcapXploit**](https://github.com/Shoaib-Bin-Rashid/PcapXploit) & [**malware-analysis-copilot**](https://github.com/Shoaib-Bin-Rashid/malware-analysis-copilot) — Network forensics and static binary triage tooling

---

## Professional Experience & Research

- **Junior VAPT Engineer — Cyenetic Solutions Ltd.** *(Nov 2023 – Present)*
  Contributed to authorized security assessments for 12+ clients across web applications, APIs, browser products, Android and iOS apps; took part in remediation retests on the engagements that included them.
- **Intern, Cybersecurity and Security Governance — G8ICT Limited** *(Mar 2026, six months)*
  Worked on security governance and secure development architecture; drafted a governance proposal referencing ISO/IEC 27001 and FAIR.
- **Undergraduate Thesis — RUET CSE** *(in progress, unpublished)*
  Machine-learning detection of DNS data exfiltration on the exfiltration subset of `BCCC-CIC-Bell-DNS-2024` (557,842 flow records). No results are claimed yet.
- **General Secretary — RUET Cyber Security Club (RCSC)** *(Jan 2026 – Present)*
  With the organizing team, ran the 12-hour national preliminary round of RUET CSE Fest CTF 2027 (250+ teams, 1,000+ participants, 81 challenges; organizer figures). Delivered 40+ security training sessions; previously CTF and Training Lead.
- **AI-Assisted Development Disclosure:** The project repositories listed here were built as independent AI-assisted engineering work where Shoaib directed architecture, specifications, invariants, and empirical test verification.

---

## Verified Certifications & Competitive Highlights

| Credential / Placement | Scope / Authority | Year |
| :--- | :--- | :---: |
| **INE Security eJPT — 93% Score** (`ID: 180648128`) | INE Security | 2026 |
| **HackerOne Bug Hunt 2026 — Finalist** | HackerOne & BBCB (`R3D_XplOiT`) | 2026 |
| **DIU CyberCon National CTF — 3rd Place** *(Team)* | National | 2025 |
| **RUET Intra-University CTF — 2nd Place** *(Individual)* | RUET | 2024 |
| **07CTF — 6th Place** *(Team)* | International | 2025 |
| **H4ckc0n CTF — 10th Place** *(Team)* | International | 2025 |
| **BrunnerCTF — 32nd Place** *(Team)* | International | 2025 |
| **CTFtime 2025 — 10th in Bangladesh** *(Team [OSAM_z3r0day](https://ctftime.org/team/364108/))* | CTFtime country ranking | 2025 |
| **RUET CSE Certificate of Excellence** | Dept. of CSE, RUET | 2025 |

---

## Technical Stack

- **Core Languages:** `Python`, `C++17`, `TypeScript`, `SQL`, `C`, `Objective-C`, `Swift`, `Bash`
- **Testing & Evaluation:** `pytest`, `Vitest`, `Playwright`, `Gherkin`, discriminative benchmarking, regression & state-matrix testing
- **Engineering & Systems:** `Git`, `GitHub Actions`, `Docker`, `Linux`, `PostgreSQL`, `AppKit`, `IOKit`, `React`, `Next.js`, `Flask`
- **ML & Security:** `scikit-learn`, `LightGBM`, `PyTorch`, `pandas`, OWASP Top 10, API/Android security testing, `Burp Suite`, `Nmap`, `Wireshark`, `Ghidra`, `radare2`

---

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Shoaib-Bin-Rashid&show_icons=true&theme=github_dark&hide_border=true&border_radius=12&title_color=10B981&icon_color=10B981&text_color=c9d1d9&bg_color=0d1117&include_all_commits=true" height="170" alt="GitHub Stats"/>
  &nbsp;
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Shoaib-Bin-Rashid&layout=compact&theme=github_dark&hide_border=true&border_radius=12&title_color=10B981&text_color=c9d1d9&bg_color=0d1117&langs_count=8" height="170" alt="Top Languages"/>
</div>
