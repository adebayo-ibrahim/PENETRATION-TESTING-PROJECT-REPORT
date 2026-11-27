# Mediroza General Hospital — Black-Box Penetration Test

**Program:** NetworkWalks Cybersecurity & Ethical Hacking Internship — Week 4 Project

**Pentester:** Adebayo Ibrahim Ayomide (Batch B084-Networkwalks)

**Target:** [medirozahospital.com](https://medirozahospital.com)

**Engagement type:** Black-box penetration test

**Date:** 27 November 2026

**Status:** ✅ Completed — all milestones achieved


> ⚠️ **Scope & authorization**: This engagement was performed under written authorization from the client as part of a structured training program, strictly limited to the stated target domain. No social engineering or denial-of-service testing was performed. This repository documents the methodology and findings for portfolio/educational purposes only — do not apply these techniques to any system without explicit written permission.

---

## 📋 Overview

This project documents a full black-box penetration test against a hospital web application, covering reconnaissance, authentication testing, data extraction, and a critical data exposure discovery — demonstrating a realistic attack chain from a single misconfigured `robots.txt` entry to full compromise of sensitive records.

**Milestones completed:**

| # | Milestone | Outcome |
|---|-----------|---------|
| M1 | Initial Access | Gained access to the Patient Portal; retrieved 3 encrypted patient lab report PDFs |
| M2 | Data Extraction | Cracked PDF password protection on all 3 retrieved reports |
| M3 | Critical Data Exposure | Found an exposed DB backup revealing staff salaries & shareholder data |
| M4 | Reporting | Delivered a full professional penetration testing report |

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Browser DevTools / View-Source | Inspect client-side HTML, forms, cookies and page behaviour |
| WHOIS, WhatWeb, DNSRecon | Initial passive reconnaissance of the target domain |
| Burp Suite (Repeater) | Intercept and modify HTTP requests; test SQL injection, header-based access bypass and forced browsing |
| John the Ripper | Extract and crack PDF password hashes offline |
| Hashcrack | Calculation of PDF password hashes |
| NetworkWalks tools (hash calculator and password cracker) | Calculation and cracking of PDF password hashes |

---

## 🔍 Methodology & Findings

### 1. Reconnaissance & Enumeration
`robots.txt` disclosed three directories the site owner did not want indexed — `/patient/`, `/staff/` and `/old/` — along with a reference to `sitemap.xml`. Since `robots.txt` entries are advisory only and do not restrict access, each path was investigated directly. ![](Evidences/ROBOTS.png)

Passive reconnaissance with WHOIS, WhatWeb and DNSRecon was performed but returned limited actionable information about the application itself.

### 2. Initial Access (M1)
- The **Staff Login** form (`/staff/login.php`) authenticates with a "Staff ID" and password rather than a username. Multiple SQL injection payloads were submitted (`' OR '1'='1'--`, `admin'--`, `' OR 1=1 LIMIT 1 --`, and boolean/time-based variants). All attempts returned an identical generic message, "Invalid username or password" — no SQL injection bypass was achieved on this form within the time available. ![](Evidences/STAFFLOGIN.png)
- The **Patient Login** form (`/patient/login.php`) behaves differently: an unrecognised username returns the distinct message "Username not found", separate from the "Invalid username or password" message used elsewhere — a user-enumeration weakness. View-source also confirmed the form carries no CSRF token.
- Access to the Patient Portal was ultimately obtained using **`admin'--`**. Once authenticated, the "My Lab Reports" page was reached, listing three password-protected PDF pathology reports:
  - Pathology Report – S. Dlamini | Lab Ref LR-2024-1187 | 2024-11-04
  - Pathology Report – P. Reddy | Lab Ref LR-2024-1192 | 2024-11-05
  - Pathology Report – E. Thompson | Lab Ref LR-2024-1205 | 2024-11-06

![](Evidences/LAB-REPORTS.png)

### 3. Data Extraction & Password Cracking (M2)
Each of the three retrieved PDFs was confirmed as encrypted while trying to access the information they contained. Password hashes were extracted with online hash crack and attacked offline using John the Ripper and the NetworkWalks password-cracking tools, recovering the full contents of all 3 confidential lab reports.

![](Evidences/REPORT-PDF.png)

### 4. Critical Data Exposure (M3)
Direct navigation to `/old/` returned a **publicly accessible, unauthenticated SQL database backup** (`mediroza_db_backup_2019.sql`), containing two complete tables in plain text:
- `staff` — 30 records: full name, job title, department, email, phone, national ID, monthly salary, date joined
- `shareholders` — shareholder name, ownership %, shares held, share class

![](Evidences/EXPOSED-STAFF-CRED.png)

This single exposed file fully satisfied the milestone's goal of locating employee salary and shareholder data.

---

## ⚠️ Risk Summary

| # | Finding | Risk Level |
|---|---------|------------|
| 1 | Sensitive paths disclosed via `robots.txt` | Low |
| 2 | Unauthenticated exposure of full database backup | **Critical** |
| 3 | User enumeration on patient login | Medium |
| 4 | No CSRF protection on authentication forms | Medium |
| 5 | Weak/guessable credentials permitted Patient Portal access | **Critical** |
| 6 | Confidential PDF reports protected by crackable passwords | High |

---

## ✅ Recommendations

1. Remove `/old/` and any legacy/backup directories from the public web root; store backups outside the webroot.
2. Never rely on `robots.txt` to protect sensitive paths — enforce real authentication/authorization.
3. Use a single, generic error message for all failed logins to eliminate user enumeration.
4. Add CSRF tokens to all authentication and data-submission forms.
5. Enforce strong password policies; remove default/shared/guessable credentials.
6. Generate strong, system-generated passwords for PDF reports; prefer server-side access control over PDF encryption alone.
7. Encrypt sensitive database fields (national IDs, salaries) at rest; restrict backup access to need-to-know personnel.
8. Implement account lockout / rate limiting on all login forms.
9. Conduct a full audit of the web root for stale or unlinked files, with a recurring review process.

---

## 📄 Full Report

The complete penetration testing report — including detailed methodology, evidence screenshots, and full risk justifications — is available in [`report.pdf`](./report.pdf).

---

## 📜 Disclaimer

This engagement was conducted only against infrastructure for which written permission was secured, as part of the NetworkWalks Week 4 training project. All activity was for educational purposes within agreed scope. Unauthorized use of these techniques against systems without explicit written permission is illegal in most jurisdictions.

# 👤 Author

**ADEBAYO IBRAHIM**\
Cybersecurity Professional B084

LinkedIn: [www.linkedin.com/in/ibrahim-adebayo-118613449](www.linkedin.com/in/ibrahim-adebayo-118613449/)

---

## 📌 Project Information

**Program Name:** Cybersecurity at Networkwalks | **Week:** 04 | **Project:**  PENETRATION TESTING | **Repository:** GitHub

-End-
