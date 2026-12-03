# Week 4: Mediroza Hospital Website Penetration Test

**Program:** Cybersecurity & Ethical Hacking Internship, Networkwalks
**Author:** Daniel Nwabueze
**Date:** 2 December 2026
**Modules completed:** M1 (Gaining access & retrieving confidential files), M2 (Cracking file encryption), M3 (Critical data exposure), M4 (Reporting)

> **Disclaimer:** All activities were performed only on the Mediroza hospital website, a controlled training environment provided by Networkwalks as part of this program (permission granted). All patient, staff and shareholder data involved is simulated for educational purposes. This repository is for education only. Do not use anything here against systems you do not own or have permission to test.

## What this project covers

| Milestone | Goal |
|---|---|
| M1 | Attack the website and find the 3 confidential PDF lab reports of patients |
| M2 | Crack the encryption on all 3 retrieved files |
| M3 | Find the critical data exposure on the client server |
| M4 | Write a full professional penetration testing report |

Full written report: [`WK4/05_Final_Report/Mediroza_Pentest_Report_W4.pdf`](WK4/05_Final_Report/Mediroza_Pentest_Report_W4.pdf)

**Lab setup:** Kali Linux running as a virtual machine in Oracle VirtualBox on a Windows PC. Target: the Mediroza Patient Portal (medirozahospital.com).

---

## Milestone 1: Gaining Access & Retrieving Confidential Files (M1)

**Target:** medirozahospital.com (permission granted)

### 1. Reconnaissance — robots.txt

- **Command:** `curl https://medirozahospital.com/robots.txt`
- **What it does:** Shows which paths the site owner has asked search engines not to index — a public file anyone can read.
- **What I found:** Three restricted paths — `/patient/`, `/staff/` and `/old/` — plus a sitemap at `/sitemap.xml`. Listing a path here doesn't hide it; it only told me where to look next.
- **Evidence:**

![curl of robots.txt showing Disallow /patient/, /staff/, /old/](WK4/01_Reconnaissance/curl_robots.png)

### 2. Locating the Patient Portal

- **What I found:** The `/patient/` path led to a login page at `/patient/login.php`, asking for a username and password to view lab reports and results.
- **Evidence:**

![Mediroza Patient Portal login page](WK4/01_Reconnaissance/patient_portal_login.png)

### 3. Testing the login form

- **What I found:** A plausible test login was rejected with "Incorrect password," confirming the form was actively validating credentials.
- **Evidence:**

![Incorrect password rejection](WK4/02_Vulnerability_Findings/incorrect_password.png)

### 4. SQL injection authentication bypass

- **What it does:** Tests whether the login form properly sanitises user input before using it in a database query.
- **What I found:** Submitting an SQL injection payload in the login fields bypassed authentication entirely, without a valid username or password — meaning the query is built by concatenating raw user input.
- **Evidence** (patient details in the background redacted):

![Patient Portal unlocked via SQL injection](WK4/02_Vulnerability_Findings/sqli_bypass_redacted.png)

**Deliverable retrieved:** `patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf` (see [`WK4/04_PDF_Analysis/`](WK4/04_PDF_Analysis))

---

## Milestone 2: Cracking the Encryption on All 3 Files (M2)

### 1. File property analysis

- **Command:** `exiftool report1.pdf / report2.pdf / report3.pdf`
- **What it does:** Reveals hidden document properties — author, title, comments — that aren't visible just from opening the file.
- **What I found:** `report1.pdf` and `report2.pdf` opened freely with no password. `report3.pdf` was encrypted, authored by **j.malik**, with a comment reading: *"DB backup moved to /old before site migration, do not delete."*
- **Evidence:**

![ExifTool metadata – report 1 (S. Dlamini)](WK4/04_PDF_Analysis/metadata_report1.png)
![ExifTool metadata – report 2 (P. Reddy)](WK4/04_PDF_Analysis/metadata_report2.png)
![ExifTool metadata – report 3 (E. Thompson)](WK4/04_PDF_Analysis/metadata_report3.png)

### 2. Cracking report3.pdf's password

- **Command:** `pdfcrack -f "patient_report_3.pdf" -w "/home/kali/rockyou.txt"`
- **What it does:** Attempts every password in a wordlist against the PDF's encryption until one works.
- **What I found:** The password was recovered within seconds, confirming it was short and present in a common wordlist rather than resistant to dictionary attack.
- **Evidence** (recovered password redacted):

![pdfcrack recovering report3.pdf's password](WK4/04_PDF_Analysis/pdfcrack_redacted.png)

---

## Milestone 3: Critical Data Exposure on the Client Server (M3)

The comment on `report3.pdf` — referencing a backup "moved to `/old`" — pointed straight back to the `/old/` path disclosed by `robots.txt` in Milestone 1. Following that lead, I located a database backup in `/old/` containing:

- **Hospital staff salaries** — full name, job title, department, monthly salary and date joined for all 30 staff members.
- **Hospital shareholder details** — shareholder name, shareholding %, shares held and share class for all 10 shareholders.

Raw backup data: [`WK4/03_Evidence/Mediroza_critical_data.txt`](WK4/03_Evidence/Mediroza_critical_data.txt)
Full breakdown, risk rating and summary: [final report](WK4/05_Final_Report/Mediroza_Pentest_Report_W4.pdf)

---

## 💡 What I Learned / Experience

- **Small public details can point straight at big problems.** A single line in `robots.txt` was enough to tell me where the interesting parts of the site were, before I'd tried to break anything.
- **Input validation (or the lack of it) is still a huge deal.** Bypassing the login with SQL injection reminded me that a form which doesn't properly handle user input can hand over full access with zero valid credentials.
- **Metadata is an overlooked attack surface.** A developer's own comment in a PDF's metadata is what pointed me to the critical data exposure.
- **Password strength really matters, even "after the fact."** Watching `pdfcrack` recover a password from `rockyou.txt` in seconds was a reminder that encryption is only as strong as the password behind it.
- **Findings chain together.** No single step here was catastrophic alone, but the recon detail + the injection flaw + the weak password + the leaked comment combined into a critical exposure.
- **Documentation discipline matters as much as the hacking.** Writing this up properly — what I did, what I found, why it matters, what should be fixed — was its own skill to practice.

## ✅ Recommendations

1. **Fix the SQL injection vulnerability** — use parameterised queries and server-side input validation on the login form.
2. **Remove or secure the `/old/` directory** — legacy/backup files should never sit in a web-accessible path.
3. **Stop relying on `robots.txt` to hide sensitive paths** — it is public and not an access control.
4. **Use strong, unique passwords** to protect data at rest.
5. **Strip sensitive metadata/comments** from documents before they leave internal systems.
6. **Enforce least-privilege access** across the patient portal, staff records and shareholder data.
7. **Add logging and monitoring** on the Patient Portal for failed logins and injection attempts.
8. **Run regular, authorised penetration tests** to catch issues like these internally first.

---

**Status:** Completed – Week 4 deliverable submitted as part of the Networkwalks Cybersecurity internship program.
