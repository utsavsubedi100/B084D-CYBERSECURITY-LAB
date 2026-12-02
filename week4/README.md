# Networkwalks Cybersecurity Internship — Week 4 (B084)

## Overview

For this week's capstone, I ran a full black-box penetration test against a simulated hospital web app (`medirozahospital.com`) in an authorised Networkwalks lab environment. Starting with zero credentials, I worked through recon, exploitation, and data extraction, then wrote it all up in a professional pentest report.

## Goals

- **M1 — Initial Access:** Get into the app and pull 3 confidential patient PDF reports
- **M2 — Data Extraction:** Crack the encryption on those files
- **M3 — Critical Exposure:** Dig up staff salary data and shareholder details
- **M4 — Report:** Write everything up as a formal pentest report

## What I did

1. Started with recon using `curl` — `robots.txt` leaked the paths `/patient/`, `/staff/`, and `/old/`, and `/patient/` had directory listing wide open
2. Bypassed the patient portal login with a basic SQL injection (`admin'-- -`), which returned a valid session
3. Used that session to find `download.php?id=1..3` was an IDOR — pulled all 3 patient lab reports with sequential IDs
4. Cracked the PDF passwords (RC4 128-bit) with `pdf2john` + John the Ripper + rockyou — turned out to be `123456`, `password`, and `!@#$%^&`
5. Ran ExifTool on the decrypted PDFs and found a comment in the metadata pointing to a forgotten DB backup in `/old`
6. Downloaded that backup — no authentication needed — and found full `staff` and `shareholders` tables inside: 30 salary records and 10 shareholder entries

## Findings

| ID | Finding | Severity |
|----|---------|----------|
| F-01 | SQL Injection — Authentication Bypass | Critical |
| F-02 | Exposed Database Backup in Web Root | Critical |
| F-03 | Directory Listing Enabled | High |
| F-04 | Insecure Direct Object Reference (IDOR) | High |
| F-05 | Weak PDF Passwords / Encryption | High |
| F-06 | Sensitive Data Disclosure via Metadata | Medium |
| F-07 | Version / Banner Disclosure | Low |

**Overall risk: Critical** — the two critical issues alone were enough for a remote, unauthenticated attacker to fully compromise patient records and confidential company data.

## Tools used

Kali Linux, curl, John the Ripper, pdf2john, rockyou wordlist, ExifTool, pdftotext

## Files in this repo

- `W4-PM-FINAL_Report_Utsav_Subedi.docx` — full report with methodology, evidence, and remediation steps
- `screenshots/` — supporting evidence images

## Disclaimer

This was done strictly for learning purposes in an authorised lab. "Mediroza General Hospital" and all its data are fictitious — nothing here touches a real system. These techniques are for systems you own or have explicit written permission to test. Don't try this on anything else.
