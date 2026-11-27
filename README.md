# Week 4 -- Mediroza Hospital Security Assessment

## Cybersecurity & Ethical Hacking Training

**Training:** NETWORKWALKS\
**Project:** Week 4 -- Medirozahospital\
**Environment:** Browser-based training portal and Kali Linux lab\
**Purpose:** Educational security assessment of the provided training
environment

------------------------------------------------------------------------

## 1. Project Overview

This project involved reviewing the Mediroza Hospital training web
application and examining security-related artifacts provided for the
lab. The practical work covered patient portal observation,
password-protected PDF analysis, basic domain reconnaissance, network
service discovery, and review of an exposed SQL backup.

The objective was to understand how weak file passwords, publicly
accessible backup files, and exposed network services can increase
security risk in a healthcare-style environment.

## 2. Scope and Safety

All testing and analysis should be limited to the authorised training
environment and materials supplied for this project. Do not scan,
access, or attempt to recover credentials for systems or files without
permission.

**Privacy note:** Screenshots and report samples may contain patient
names, IDs, medical results, staff contact details, database records, or
recovered passwords. Redact these details before publishing this
repository.

## 3. Tools and Materials

-   Kali Linux
-   `whois`
-   `nslookup`
-   `nmap`
-   Mediroza training patient portal
-   NetworkWalks Hash Calculator
-   NetworkWalks Password Cracker
-   Provided password-protected PDF lab reports
-   Provided SQL database backup sample

## 4. Work Performed

### 4.1 Domain Reconnaissance

Used WHOIS to collect domain registration information and `nslookup` to
resolve the domain name.

Example commands used:

``` bash
whois <training-domain>
nslookup <training-domain>
```

### 4.2 Network Service Discovery

Used Nmap to perform a basic scan of the training target and observe
responding ports and service labels.

Example command used in the lab:

``` bash
nmap <authorised-training-target>
```

The scan output was recorded for analysis. Open ports indicate services
that responded during the scan; they do not, by themselves, confirm a
vulnerability.

### 4.3 Patient Portal Review

Reviewed the patient login page and the report dashboard. The portal
indicated that laboratory reports were password-protected and required a
password supplied by the laboratory.

### 4.4 Password-Protected PDF Analysis

-   Downloaded the provided training PDF reports.
-   Used the NetworkWalks Hash Calculator to extract compatible password
    hashes from the protected PDFs.
-   Used the NetworkWalks Password Cracker to test candidate passwords
    in the training exercise.
-   Successfully recovered passwords for the provided lab PDFs and
    opened the reports.

**Result:** The exercise demonstrated that weak or easily guessed PDF
passwords may not provide adequate protection for confidential
documents.

### 4.4 Laboratory Report Review

Opened the recovered training reports and reviewed their layout, test
names, results, units, reference ranges, and flags.

Medical information is not reproduced in this public report to protect
privacy.

### 4.6 SQL Backup Review

Reviewed the accessible SQL backup provided/observed during the exercise
and examined its table structure and sample data.

**Security concern:** An exposed database backup may disclose personal,
organisational, or other sensitive information if it is not protected.

## 5. Observations and Security Risks

  -----------------------------------------------------------------------
  Observation                         Potential Risk
  ----------------------------------- -----------------------------------
  Multiple network services           Larger attack surface requiring
  responding                          secure configuration

  Password-protected PDF reports      Weak passwords may allow
                                      unauthorised document access

  Accessible SQL backup               Sensitive records may be exposed

  Medical and personal data in        Privacy and confidentiality
  reports                             concerns
  -----------------------------------------------------------------------

These are observations from the training exercise. Further validation
would be required before describing any observation as a confirmed
vulnerability in a real system.

## 6. Recommendations

-   Use strong, unique passwords for confidential PDF files.
-   Prefer secure authenticated document access instead of relying only
    on PDF passwords.
-   Remove database backups from public web directories.
-   Restrict access to backups and encrypt them at rest.
-   Review exposed services and disable services that are not required.
-   Apply updates and use secure service configurations.
-   Monitor access to sensitive files and maintain appropriate audit
    logs.
-   Redact confidential information from reports and evidence before
    sharing.

## 7. Learning Outcomes

Through this project, I practised:

-   Using WHOIS and DNS lookup tools
-   Performing basic Nmap service discovery
-   Reviewing a web-based patient portal
-   Extracting and analysing password hashes from training PDFs
-   Performing dictionary-based password testing in a lab
-   Recognising the risks of exposed database backups
-   Documenting observations and security recommendations

## 8. Conclusion

The Mediroza Week 4 project provided practical experience in basic
reconnaissance, password security auditing, PDF analysis, network
service discovery, and database exposure review. It highlighted the
importance of strong authentication, secure backup storage, service
hardening, and protection of sensitive healthcare information.

This report documents an educational exercise carried out within an
authorised training scope.

------------------------------------------------------------------------

## Evidence / Screenshots

<img width="1920" height="1080" alt="Screenshot (644)" src="https://github.com/user-attachments/assets/a0b7f814-3492-4874-af38-8b5170e552a9" />
<img width="1920" height="1080" alt="Screenshot (645)" src="https://github.com/user-attachments/assets/602d994b-12a7-4ddb-b9d9-a50074b925d8" />
<img width="1920" height="1080" alt="Screenshot (646)" src="https://github.com/user-attachments/assets/e23745da-e644-4162-8531-55f659b5e9f0" />
<img width="1920" height="1080" alt="Screenshot (647)" src="https://github.com/user-attachments/assets/6fb442b7-3803-4808-b691-708442a6fcb9" />
<img width="1920" height="1080" alt="Screenshot (648)" src="https://github.com/user-attachments/assets/0c55ba72-3e0f-43a1-882f-721949d914d8" />
<img width="1920" height="1080" alt="Screenshot (633)" src="https://github.com/user-attachments/assets/443cbf18-dd01-49a3-8592-08f08d753cf0" />
<img width="1920" height="1080" alt="Screenshot (634)" src="https://github.com/user-attachments/assets/03ea67f4-5eaa-4abb-a9a7-ee966ba528d3" />
<img width="1920" height="1080" alt="Screenshot (637)" src="https://github.com/user-attachments/assets/dec72ddf-4d4a-4cc8-bed2-b45bec6655e8" />
<img width="1920" height="1080" alt="Screenshot (640)" src="https://github.com/user-attachments/assets/d8c4b3a7-1859-459b-9ba4-00532710a88c" />
<img width="1920" height="1080" alt="Screenshot (651)" src="https://github.com/user-attachments/assets/746bc44d-2ce8-452a-aef3-0cb03e5d713c" />
<img width="1920" height="1080" alt="Screenshot (643)" src="https://github.com/user-attachments/assets/32320485-8486-4e10-bc56-0c605583fa82" />
<img width="1920" height="1080" alt="Screenshot (641)" src="https://github.com/user-attachments/assets/4c7b62bf-c97b-4f43-baf6-a38243570210" />
<img width="1920" height="1080" alt="Screenshot (642)" src="https://github.com/user-attachments/assets/b5cc0e47-f685-4e11-a84f-ef28ecfab42a" />

''' text
evidence/
├── 01-whois-output.png 
├── 02-dns-lookup.png
├── 03-nmap-scan.png
├── 04-patient-portal.png
├── 05-report-dashboard.png
├── 06-pdf-hash-extraction.png
├── 07-password-test-result.png
├── 08-redacted-report-view.png
└── 09-sql-backup-review.png
'''
