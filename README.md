# **Penetration Testing Report**

## **Web Application Exploitation & Sensitive Data Exposure**

**W4-PM | Cybersecurity | Networkwalks**

> **  Training / CTF Engagement:** This repository documents an authorised assessment of a fictitious CTF target. All names and records are simulated. Do not use these techniques against any system without explicit written authorisation.

---

## **Project Overview**

| **Field** | **Details** |
|---|---|
| **Pentester Name** | Tabia Babar |
| **Program/Batch** | B084C-Networkwalks |
| **Date** | 26 November 2026 |
| **Modules Completed** | W4-PM1, W4-PM2, W4-PM3, W4-PM4 |
| **Client/Target** | medirozahospital.com |
| **Permission Secured** | Yes |
| **Phases Covered** | Reconnaissance, Encrypted-File Recovery, Data Analysis, Risk Rating & Remediation |

---

## **1. Liability Disclaimer**

All activities described in this report were carried out only against the **Mediroza General Hospital** web application, a fictitious target built and authorised for this capture-the-flag (CTF) exercise. No real patient, staff or shareholder data was accessed; all names and records encountered are simulated.

The material is shared for **learning and research purposes only** and must not be used against any system without explicit written authorisation. Every action taken is the sole responsibility of the person performing it, and unauthorised use of these techniques against real systems can lead to criminal charges, heavy fines and a permanent criminal record.

---

## **2. Introduction**

This report documents an authorised black-box penetration test of the Mediroza General Hospital web application (`https://medirozahospital.com/`), a CTF target.

The engagement covered reconnaissance, authentication testing, encrypted-file recovery and sensitive-data analysis across four milestones:

- **M1:** Reconnaissance and Unauthorised Access
- **M2:** Encrypted-File Recovery
- **M3:** Data Analysis and Critical Exposure
- **M4:** Risk Rating and Remediation

The assessment found unauthenticated directory listings exposing a full SQL database backup, a SQL injection vulnerability allowing authentication bypass on the patient portal, three weakly encrypted PDF lab reports and a database backup containing simulated staff and shareholder information.

### **Overall Risk Assessment: CRITICAL**

### **Limitations**

- Report 3's full content could not be decrypted.
- The staff login did not yield to the tested SQL injection payloads.
- `/patient/error_log` and `/.git/` returned HTTP 403.
- No screenshots were captured in the automated run; evidence is provided through HTTP transcripts and decoded data.

---

## **3. Tools Used**

The following tools were used during the engagement:

| **Tool** | **Purpose** |
|---|---|
| Browser, curl, Python 3.12 | General reconnaissance, HTTP requests and scripting |
| pikepdf, PyPDF2, pycryptodome (RC4/MD5) | PDF cryptanalysis of encrypted lab reports |
| Custom Fast PDF R3 Password Verifier | MD5 + RC4 brute-force verification |
| SecLists / Xato Wordlists | Password cracking against encrypted PDF reports |
| Manual SQL Injection Testing | Testing the patient portal login |
| Known-Plaintext Attack (RC4 Keystream Recovery) | Recovering metadata from the PDF report that resisted cracking |

---

## **4. Activities Performed**

### **4.1 M1 – Reconnaissance and Unauthorised Access**

#### **F1 – Exposed Directory Listings**

The `robots.txt` file disclosed the following paths:

- `/patient/`
- `/staff/`
- `/old/`

All three directories had **autoindex enabled**. Visiting `/old/` revealed an autoindex listing containing:

- `mediroza_db_backup_2019.sql` (7 KB)

#### **F2 – SQL Injection: Patient Login Authentication Bypass**

The patient login endpoint (`POST /patient/login.php`) was vulnerable to SQL injection.

- A single quote in the username field produced a verbose MySQL error.
- The payload `admin'--` returned **HTTP 302 Found** to `portal.php`.
- Authentication was bypassed.
- The patient portal displayed three encrypted lab reports.

#### **F3 – Staff Login**

The staff login (`/staff/login.php`) did not yield to the SQL injection payloads tested and was not required for M1 completion.

---

### **4.2 M2 – Encrypted Files**

Three encrypted PDF lab reports were downloaded from the patient portal using `download.php?id=1..3`.

All three used the **PDF Standard Security Handler V=2 R=3 (RC4-128)**.

#### **F4 – Three Encrypted PDF Lab Reports**

| **Rpt #** | **Patient** | **Lab Ref** | **Subject** | **Password** | **Status** |
|:---:|---|---|---|---|---|
| 1 | Sipho Dlamini | LR-2024-1187 | Full Blood Count | `123456` |  Cracked |
| 2 | Priya Reddy | LR-2024-1192 | Lipid Profile | `password` | Cracked |
| 3 | E. Thompson | LR-2024-1205 | Full Blood Count | Not cracked |  Metadata recovered |

#### **F5 – Known-Plaintext Metadata Recovery on Report 3**

Assuming `/Producer = Mediroza Lab Reporting Module`, the RC4 keystream for object 1 was recovered, decrypting the report's metadata strings.

| **Field** | **Recovered Value** |
|---|---|
| **Producer** | Mediroza Lab Reporting Module |
| **Title** | Pathology Report – E. Thompson |
| **Subject** | Full Blood Count |
| **Author** | j.malik |
| **Creator** | Mediroza CMS 1.4.2 |
| **Keywords** | pathology, patient report |
| **Comments** | DB backup moved to /old before… (truncated) |

The recovered `/Comments` field pointed directly to the exposed database backup.

---

### **4.3 M3 – Data Analysis and Critical Exposure**

#### **F6 – Exposed SQL Database Backup (Critical)**

The following database backup was publicly downloadable:

- `/old/mediroza_db_backup_2019.sql`

It contained two tables.

#### **Table 1: Staff (30 Employees)**

The table contained names, job titles, departments, emails, phones, national IDs, monthly salaries (ZAR) and join dates.

**Total Monthly Payroll: 1,970,000 ZAR**

| **#** | **Name** | **Job Title** | **Department** | **Monthly Salary (ZAR)** |
|:---:|---|---|---|---:|
| 1 | Dr. Rajesh Naidoo | Chief Pathologist | Diagnostics Lab | 138,000 |
| 2 | Sarah Botha | Chief Financial Officer | Finance | 152,000 |
| 3 | Dr. Johan van der Merwe | Medical Director | Management | 160,000 |
| 4 | Dr. Anita Naicker | Consultant Cardiologist | Cardiology | 132,000 |
| 5 | Dr. Ahmed Kara | Consultant Physician | Internal Medicine | 128,000 |
| 6 | Dr. Yusuf Cassim | Senior Registrar | Emergency & Trauma | 74,000 |
| 7 | Michael Roberts | HR Director | Human Resources | 96,000 |
| 8 | Susan Pretorius | HR Officer | Human Resources | 32,000 |
| 9 | Jameel Malik | IT Systems Administrator | IT | 58,000 |
| 10 | Thabo Molefe | Network Engineer | IT | 46,000 |
| 11 | Nomvula Khumalo | Registered Nurse | Emergency & Trauma | 34,000 |
| 12 | Lerato Mokoena | Registered Nurse | Pediatrics | 33,000 |
| 13 | Bongani Ndlovu | Registered Nurse | Cardiology | 35,000 |
| 14 | Zanele Mahlangu | Nursing Sister | Theatre | 42,000 |
| 15 | Kagiso Sithole | Pharmacist | Pharmacy | 61,000 |
| 16 | Naledi Zulu | Pharmacy Assistant | Pharmacy | 26,000 |
| 17 | Themba Nkosi | Radiographer | Radiology | 44,000 |
| 18 | Palesa Radebe | Radiographer | Radiology | 43,000 |
| 19 | Deepak Pillay | Lab Technologist | Diagnostics Lab | 41,000 |
| 20 | Kavitha Govender | Lab Technician | Diagnostics Lab | 35,000 |
| 21 | Dr. Suresh Moodley | Consultant Radiologist | Radiology | 130,000 |
| 22 | Dr. Fatima Patel | Pediatrician | Pediatrics | 118,000 |
| 23 | Nisha Singh | Physiotherapist | Rehabilitation | 48,000 |
| 24 | Dr. Vikram Chetty | Anaesthetist | Theatre | 135,000 |
| 25 | David Smith | Facilities Manager | Operations | 52,000 |
| 26 | Karen O'Connor | Billing Administrator | Finance | 29,000 |
| 27 | James Wilson | Security Supervisor | Operations | 27,000 |
| 28 | Linda Fourie | Receptionist | Front Office | 19,000 |
| 29 | Peter van Wyk | Procurement Officer | Supply Chain | 38,000 |
| 30 | Andile Mbeki | Ward Clerk | Administration | 21,000 |

#### **Table 2: Shareholders (10 Shareholders, 1,000,000 Total Shares)**

| **#** | **Shareholder** | **Share %** | **Shares Held** | **Class** |
|:---:|---|---:|---:|---|
| 1 | Dr. Rajesh Naidoo | 18.0% | 180,000 | Ordinary |
| 2 | Cedar Health Holdings (Pty) Ltd | 15.0% | 150,000 | Ordinary |
| 3 | Dr. Johan van der Merwe | 12.0% | 120,000 | Ordinary |
| 4 | Reddy Family Trust | 11.0% | 110,000 | Ordinary |
| 5 | Thabo Molefe | 10.0% | 100,000 | Ordinary |
| 6 | Sarah Botha | 9.0% | 90,000 | Ordinary |
| 7 | Dr. Ahmed Kara | 8.0% | 80,000 | Preferential |
| 8 | Naledi Zulu | 7.0% | 70,000 | Ordinary |
| 9 | Michael Roberts | 6.0% | 60,000 | Ordinary |
| 10 | Dr. Vikram Chetty | 4.0% | 40,000 | Preferential |

#### **F7 – Verbose Error Disclosure**

The patient login displayed raw `mysqli_query()` SQL syntax errors to users, aiding exploitation of the SQL injection vulnerability.

---

### **4.4 M4 – Risk Rating and Remediation**

Findings were consolidated and risk-rated. The complete risk analysis and remediation guidance are provided below.

---

## **5. Risk Analysis / Impact**

Based on the findings, the following risks were identified and rated.

| **#** | **Risk / Finding** | **Evidence / Observation** | **Potential Impact** | **Risk Level** |
|:---:|---|---|---|:---:|
| F1 | Exposed directory listings | `robots.txt` disclosed `/patient/`, `/staff/`, `/old/`; all three had autoindex enabled, exposing a full SQL database backup. | Unauthenticated access to confidential data without exploitation. | 🔴 **Critical** |
| F2 | SQL injection – authentication bypass | `username=admin'--` on `/patient/login.php` returned HTTP 302 to `portal.php`. | Full access to patient portal and encrypted lab reports. | 🔴 **Critical** |
| F6 | Exposed SQL database backup | `mediroza_db_backup_2019.sql` was publicly downloadable from `/old/`. | Disclosure of staff salaries, national IDs and personal data, plus shareholder holdings. | 🔴 **Critical** |
| F4 | Weak PDF passwords | Two of three encrypted lab reports used `123456` and `password`. | Patient lab reports could be opened with minimal effort. | 🟠 **High** |
| F5 | Known-plaintext metadata leak | Known `/Producer` string enabled RC4 keystream recovery for object 1. | Confidential metadata and database backup hints recovered without the password. | 🟡 **Medium** |
| F7 | Verbose SQL error disclosure | A single quote returned a raw `mysqli_query()` syntax error. | Helps attackers construct and confirm SQL injection payloads. | 🟢 **Low** |

### **Risk Level Key**

| **Level** | **Meaning** |
|---|---|
| 🔴 **Critical** | Immediate, severe impact; fix first |
| 🟠 **High** | Serious impact with minimal effort required |
| 🟡 **Medium** | Moderate impact or limited exploitability |
| 🟢 **Low** | Minor impact; aids other attacks |

All findings above were confirmed through exploitation or direct recovery of data, not merely inferred from version or configuration disclosure.

---

## **6. Recommendations**

1. Disable directory indexing and remove backups from the web root.
2. Use parameterised queries / prepared statements on all login and download endpoints.
3. Enforce strong, unique passwords on encrypted reports, or move to authenticated serving instead of password-protected files.
4. Disable verbose error messages in production; never return raw SQL errors to users.
5. Validate and authorise the `download.php?id` parameter on every request, verifying ownership before serving a file.
6. Strip or randomise PDF metadata, and upgrade Mediroza CMS from version 1.4.2.
7. Treat all leaked PII (salaries, national IDs, shareholder data) as compromised and notify affected parties.
8. Restrict `robots.txt` from disclosing sensitive paths, as a defence-in-depth measure.

---

## **7. Conclusion**

This engagement showed that a chain of low-effort issues , an overly informative `robots.txt`, directory indexing left enabled, a classic SQL injection in the login form and weak PDF passwords , combined to expose highly sensitive data without requiring any advanced exploitation technique.

Reconnaissance alone (`robots.txt` and directory listings) was enough to locate a full database backup. From there, a single SQL injection payload bypassed patient authentication entirely and the encrypted lab reports it unlocked fell to password lists within minutes. Even the one report that resisted cracking still leaked confidential metadata through a known-plaintext attack on its encryption.

The overall risk to Mediroza General Hospital is rated **CRITICAL**: an unauthenticated remote attacker could, with no special tooling beyond a browser and curl, obtain confidential HR records, shareholder holdings and patient lab reports.

The recommendations in Section 6 address each finding and should be treated as a priority remediation list.

As with any security testing, all activity in this report was carried out only against the authorised CTF target described above.

---

## **Author**

**Tabia Babar**

linkedIn: https://lnkd.in/p/dzMZKdfZ

Cybersecurity Professional | B084C-Networkwalks

---
