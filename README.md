# 🏥 Mediroza Hospital Attack Report

**W4-PM-FINAL | Cybersecurity | Networkwalks**

![Cybersecurity](https://img.shields.io/badge/Field-Cybersecurity-blue)
![Program](https://img.shields.io/badge/Program-Networkwalks-green)
![Week](https://img.shields.io/badge/Week-04-orange)
![Purpose](https://img.shields.io/badge/Purpose-Education%20%26%20Research-lightgrey)

---

## 📌 Project Information

| Field | Details |
|---|---|
| **Pentester Name** | Damilola Bello (Cybersecurity Professional) |
| **Program / Batch** | B084 – Networkwalks |
| **Program Name** | Cybersecurity Program at Networkwalks |
| **Week** | 04 |
| **Date** | 29 November 2026 |
| **Modules Completed** | PM1 (Initial Access), PM2 (Data Extraction), PM3 (Attack) |
| **Client / Target** | Mediroza Hospital |
| **Permission secured from client?** | ✅ Yes (written permission secured) |
| **Phases Covered** | Phase 1: Reconnaissance, Phase 2: Gaining Access, Phase 3: Data Extraction, Phase 4: Cracking |

---

## 📑 Table of Contents

1. [Liability Disclaimer](#1-liability-disclaimer)
2. [Introduction](#2-introduction)
3. [Tools Used](#3-tools-used)
4. [Activities Performed](#4-activities-performed)
5. [Risk Analysis / Impact](#5-risk-analysis--impact)
6. [Recommendations](#6-recommendations)
7. [Conclusion](#7-conclusion)
8. [Author](#author)

---

## 1. Liability Disclaimer

> I have performed these activities only on systems and devices where I had secured written permission, or on devices and systems that I own myself. All materials in this repository are for **education and research purposes only**.

---

## 2. Introduction

This report covers the steps taken to conduct an attack on `medirozahospital.com`, cracking and recovering weak passwords of locked PDF files.

- **One module** covers conducting reconnaissance and attacking the website using `robots.txt`.
- **The next modules** cover using the information obtained from the first module to access restricted areas and recover locked files.

Together they show how important it is to carry out regular penetration testing and system hardening.

Every step below includes the exact command used, the result observed, a screenshot as evidence, and a short note on why the finding matters from an attacker's point of view.

---

## 3. Tools Used

| Tool | Purpose |
|---|---|
| `robots.txt` | To uncover hidden directories |
| PDF Hash Extractor / `pdf2john` | To find the hash value of the encrypted PDF |
| Kali Linux | Operating system used to carry out the attack |
| Networkwalks Password Cracker / Hashcat | Crack the PDF password from the hash value |

---

## 4. Activities Performed

### 4.1 Reconnaissance

I first browsed the site and then checked the page source for comments, hidden links, or hardcoded paths. I also ran a `WHOIS` command to find out registration details of the site.

Then, using `robots.txt` (`medirozahospital.com/robots.txt`), I uncovered sensitive aspects of the site — paths to folders the owner didn't want indexed by search engines, which hinted at hidden directories. `robots.txt` revealed the path to several files.

### 4.2 Gaining Access

For the second phase, I visited the exposed folder path (`medirozahospital.com/patient`) to retrieve sensitive patient data. To gain access into the patient portal, I performed an SQL injection by inputting `admin' --` into the username field, which granted access into the patient portal page.

### 4.3 Data Extraction

The portal contained encrypted lab report PDFs of patients. I downloaded these reports from the portal.

To unlock the encrypted PDFs, I used an online PDF hash calculator to generate the hash value and the Networkwalks Password Cracker to retrieve the file password from the hash and open the file.

The first two patient PDFs were accessible through straightforward online hash calculators and password-cracking workflows. However, the third file (`patient_report_3.pdf`) resisted standard online hash lookup and browser-based cracking methods, because the PDF security handler parameters and hash structure required local inspection, hash extraction, and offline dictionary testing against `/usr/share/wordlists/rockyou.txt` inside Kali Linux. Inspection of the extracted hash revealed a PDF Standard Security Handler revision 2, 128-bit RC4 token (`pdf2*3*128*...`).

To gain access, I first inspected the PDF encryption metadata:

```bash
qpdf --show-encryption "patient_report_3.pdf"
```

This confirmed revision/parameters such as `R = 3` and `P = -4`.

Then, I ran `pdf2john` to extract the John/Hashcat-compatible hash string from the encrypted PDF:

```bash
pdf2john "patient_report_3.pdf" > patient_report_3.pdf.hash
```

I isolated the raw hash token without the filename prefix:

```bash
grep -o '\$pdf\$[^:]*' patient_report_3.pdf.hash > raw_pdf3.hash
```

...and verified its contents:

```bash
head -n 1 patient_report_3.pdf.hash
cat raw_pdf3.hash
```

Next, I ran an offline dictionary attack using Hashcat mode `10500` (PDF 1.4–1.6 / Acrobat 5–8, matching `pdf2*3*128*...`) in dictionary mode (`-a 0`) against `rockyou.txt`:

```bash
hashcat -m 10500 -a 0 raw_pdf3.hash /usr/share/wordlists/rockyou.txt --force
```

Using the following command, the recovered password was displayed after a colon, and the PDF was unlocked:

```bash
hashcat -m 10500 raw_pdf3.hash --show --force
```

### 4.4 Cracking

To complete the final task of finding the staff salaries and shareholder details, I looked at another folder revealed in `robots.txt` (`medirozahospital.com/staff`).

I was unable to log in even with basic SQL injection, so I visited the final folder listed (`medirozahospital.com/old`).

This directory had no access restriction and revealed sensitive staff data, including staff salaries and shareholder details.
# 📊 Extracted Data — Mediroza Hospital (`/old/` Directory)


---

## 👥 Staff Salary Data

| ID | Name | Job Title | Department | Monthly Salary (ZAR) | Date Joined |
|---|---|---|---|---|---|
| 1 | Dr. Rajesh Naidoo | Chief Pathologist | Diagnostics Lab | 138,000 | 2009-03-16 |
| 2 | Sarah Botha | Chief Financial Officer | Finance | 152,000 | 2011-07-01 |
| 3 | Dr. Johan van der Merwe | Medical Director | Management | 160,000 | 2007-01-22 |
| 4 | Dr. Anita Naicker | Consultant Cardiologist | Cardiology | 132,000 | 2012-09-10 |
| 5 | Dr. Ahmed Kara | Consultant Physician | Internal Medicine | 128,000 | 2013-02-18 |
| 6 | Dr. Yusuf Cassim | Senior Registrar | Emergency & Trauma | 74,000 | 2018-05-04 |
| 7 | Michael Roberts | HR Director | Human Resources | 96,000 | 2010-11-15 |
| 8 | Susan Pretorius | HR Officer | Human Resources | 32,000 | 2016-08-23 |
| 9 | Jameel Malik | IT Systems Administrator | IT | 58,000 | 2015-04-12 |
| 10 | Thabo Molefe | Network Engineer | IT | 46,000 | 2017-10-02 |
| 11 | Nomvula Khumalo | Registered Nurse | Emergency & Trauma | 34,000 | 2016-01-19 |
| 12 | Lerato Mokoena | Registered Nurse | Pediatrics | 33,000 | 2017-06-07 |
| 13 | Bongani Ndlovu | Registered Nurse | Cardiology | 35,000 | 2015-12-01 |
| 14 | Zanele Mahlangu | Nursing Sister | Theatre | 42,000 | 2013-03-25 |
| 15 | Kagiso Sithole | Pharmacist | Pharmacy | 61,000 | 2014-09-08 |
| 16 | Naledi Zulu | Pharmacy Assistant | Pharmacy | 26,000 | 2019-02-14 |
| 17 | Themba Nkosi | Radiographer | Radiology | 44,000 | 2016-07-30 |
| 18 | Palesa Radebe | Radiographer | Radiology | 43,000 | 2017-04-11 |
| 19 | Deepak Pillay | Lab Technologist | Diagnostics Lab | 41,000 | 2015-05-20 |
| 20 | Kavitha Govender | Lab Technician | Diagnostics Lab | 35,000 | 2018-08-06 |
| 21 | Dr. Suresh Moodley | Consultant Radiologist | Radiology | 130,000 | 2012-10-17 |
| 22 | Dr. Fatima Patel | Pediatrician | Pediatrics | 118,000 | 2013-10-17 |
| 23 | Nisha Singh | Physiotherapist | Rehabilitation | 48,000 | 2016-11-09 |
| 24 | Dr. Vikram Chetty | Anaesthetist | Theatre | 135,000 | 2011-06-13 |
| 25 | David Smith | Facilities Manager | Operations | 52,000 | 2014-01-27 |
| 26 | Karen O'Connor | Billing Administrator | Finance | 29,000 | 2018-03-19 |
| 27 | James Wilson | Security Supervisor | Operations | 27,000 | 2019-09-02 |
| 28 | Linda Fourie | Receptionist | Front Office | 19,000 | 2020-02-10 |
| 29 | Peter van Wyk | Procurement Officer | Supply Chain | 38,000 | 2015-08-24 |
| 30 | Andile Mbeki | Ward Clerk | Administration | 21,000 | 2019-11-05 |

---

##  Shareholder Data

| ID | Shareholder Name | Share % | Shares Held | Share Class |
|---|---|---|---|---|
| 1 | Dr. Rajesh Naidoo | 18.0 | 180,000 | Ordinary |
| 2 | Cedar Health Holdings (Pty) Ltd | 15.0 | 150,000 | Ordinary |
| 3 | Dr. Johan van der Merwe | 12.0 | 120,000 | Ordinary |
| 4 | Reddy Family Trust | 11.0 | 110,000 | Ordinary |
| 5 | Thabo Molefe | 10.0 | 100,000 | Ordinary |
| 6 | Sarah Botha | 9.0 | 90,000 | Ordinary |
| 7 | Dr. Ahmed Kara | 8.0 | 80,000 | Preferential |
| 8 | Naledi Zulu | 7.0 | 70,000 | Ordinary |
| 9 | Michael Roberts | 6.0 | 60,000 | Ordinary |
| 10 | Dr. Vikram Chetty | 4.0 | 40,000 | Preferential |

---

*Data extracted during authorized penetration testing of `medirozahospital.com` as part of the Networkwalks Cybersecurity Program, Week 4, under written client permission. Included here for reporting and training evidence purposes only.*

## 5. Risk Analysis / Impact

Based on the activities, I identified the following potential risks.

| # | Risk / Finding | Evidence / Observation | Potential Impact | Risk Level |
|---|---|---|---|---|
| 1 | Sensitive directory disclosure via `robots.txt` | `robots.txt` listed `/patient/`, `/staff/`, and `/old/` — directories the owner tried to hide from search engines but left unauthenticated and browsable | Reveals the existence and location of restricted areas to any attacker; acts as a roadmap for further attacks | 🟠 Medium |
| 2 | SQL Injection in Patient Portal login | `admin' --` in the username field bypassed authentication entirely | Attackers can gain full access to the patient portal without valid credentials | 🔴 Critical |
| 3 | Exposure of confidential patient lab reports | Encrypted PDF lab reports were downloadable directly from the patient portal | Breach of patient confidentiality; violates data protection regulations (e.g. HIPAA-equivalent healthcare data laws) | 🔴 Critical |
| 4 | Weak PDF encryption (Standard Security Handler R=3, 128-bit RC4) | 2 of 3 PDFs cracked via simple online hash-lookup tools; the third cracked offline via Hashcat against `rockyou.txt` | Weak/legacy encryption and weak user-chosen passwords mean "protected" files offer little real protection once obtained | 🔴 Critical |
| 5 | Unauthenticated/unrestricted `/old/` directory | No login or access control of any kind; revealed staff salary and shareholder data | Direct, trivial exposure of highly sensitive internal financial and personnel data to anyone who finds the path | 🔴 Critical |

**Risk level key:** 🔴 Critical | 🟠 Medium | 🟢 Low

---

## 6. Recommendations

Based on the observations from these activities, I recommend the following security improvements:

1. **`robots.txt` disclosure**
   Never rely on `robots.txt` to hide sensitive paths. Restricted directories must be protected with proper server-side authentication/authorization, not just excluded from search indexing.
2. **SQL Injection**
   Implement parameterized queries / prepared statements for all database interactions. Never concatenate user input directly into SQL strings. Deploy a Web Application Firewall (WAF) as a secondary control, and conduct input validation and output encoding on all form fields.
3. **Patient data exposure**
   Enforce strict access controls (role-based access control) on all patient-portal endpoints. Ensure session validation occurs server-side on every request, not just at login.
4. **Weak PDF encryption/passwords**
   Upgrade from legacy RC4-based PDF encryption (Revision 2/3) to AES-256 (Revision 6). Enforce strong, unique password policies for any password-protected documents — avoid dictionary words or predictable patterns found in common wordlists like `rockyou.txt`.
5. **Unrestricted `/old/` directory**
   Immediately remove or properly secure legacy/deprecated directories. Any decommissioned pages or files containing sensitive data should be deleted entirely, not left accessible "by obscurity." Conduct periodic audits for forgotten or orphaned directories.
6. **Internal Testing**
   Conduct regular internal penetration tests and vulnerability scans. Apply the principle of least privilege across all systems. Establish a formal patch/configuration review cycle for legacy files and folders.

---

## 7. Conclusion

During Week 4 of my Cybersecurity & Ethical Hacking internship, I carried out a full attack on Mediroza Hospital.

This engagement demonstrated a complete attack chain against Mediroza Hospital's web infrastructure — from passive reconnaissance (`robots.txt` disclosure), through active exploitation (SQL injection authentication bypass), to sensitive data extraction (patient lab reports) and further escalation (unrestricted access to staff salary and shareholder data).

The findings highlight a critical gap between perimeter awareness (the organization clearly tried to hide these paths) and actual access control enforcement (none of the paths were properly protected). This is a common but dangerous pattern: obscurity was used as a substitute for authentication. Regular penetration testing, secure coding practices (parameterized queries), strong encryption standards, and proper decommissioning of legacy files are essential to closing these gaps.
EVIDENCES

<img width="449" height="447" alt="recon" src="https://github.com/user-attachments/assets/92e15d38-cdaf-42a4-a412-7ff2d60e241a" />
<img width="339" height="132" alt="Capture" src="https://github.com/user-attachments/assets/7fbaa93c-35e7-439e-bbde-3de1ce7611de" />
<img width="635" height="302" alt="patient login" src="https://github.com/user-attachments/assets/92a011d4-1bdb-4d87-a006-97eee0101664" />
<img width="656" height="267" alt="lab report download" src="https://github.com/user-attachments/assets/f285ebae-72ad-4513-8b4b-4bbc01365009" />
<img width="438" height="324" alt="LR1" src="https://github.com/user-attachments/assets/0f3dad48-9cb5-4e50-9a0f-a2ac068c462f" />
<img width="436" height="304" alt="LR2" src="https://github.com/user-attachments/assets/5eec42f8-57ab-4988-8cba-c439ab779391" />
<img width="485" height="186" alt="PASS NOT CRACKED" src="https://github.com/user-attachments/assets/645bff65-842e-41fe-a818-3aea6a99cd94" />
<img width="960" height="540" alt="lab report 3" src="https://github.com/user-attachments/assets/2a8abbe6-bc19-4f15-97bd-f523447c9ff5" />
<img width="960" height="540" alt="old" src="https://github.com/user-attachments/assets/3efbbba6-f27e-43fd-bfc5-400e91491847" />


---

## Author

**Damilola Bello**
Cybersecurity Professional, B084
🔗 [LinkedIn](https://www.linkedin.com/in/damilolabelloo/)

---

*Program: Cybersecurity Program at Networkwalks | Week 04*
