<div align="center">

# <img src="https://github.com/webauthn-open-source/webauthn-logos/blob/b21be672811eb4a5caadaba41044970cae299a55/final-webauthn-logo-logo-black.svg" /> Web Application Penetration Testing Report

## 🛡️ MEDIROZA HOSPITAL

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Skill-Cybersecurity-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Ver-Virtualbox%20v7.2-0070C0?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Kali%20Linux-v2026.2-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Skill-Linux-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Penetration%20Testing-C00000?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Skill-Virtualization-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/GitHub-404040?style=flat-square&labelColor=0070C0&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/Web%20Application-E87500?style=flat-square&labelColor=000000&logo=webauthn&logoColor=white" />
  <img src="https://img.shields.io/badge/NetworkWalks-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Ethical%20Hacking-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Rotexilva%20Technology-C00000?style=flat-square" />
</p>

---

| Project Information | Details |
| --- | --- |
| ![Assessment](https://img.shields.io/badge/🎓_Assessment-C00000?style=flat-square) | ![Week4](https://img.shields.io/badge/Week%204%20Cybersecurity%20Internship-404040?style=flat-square) |
| ![Training Provider](https://img.shields.io/badge/🏢_Training%20Provider-C00000?style=flat-square) | ![Networkwalks](https://img.shields.io/badge/Networkwalks-404040?style=flat-square) |
| ![Batch](https://img.shields.io/badge/👥_Batch-C00000?style=flat-square) | ![B084](https://img.shields.io/badge/B084-404040?style=flat-square) |
| ![Target](https://img.shields.io/badge/🌐_Target-C00000?style=flat-square) | `https://medirozahospital.com` |
| ![Assessment Date](https://img.shields.io/badge/📅_Assessment%20Date-C00000?style=flat-square) | ![Date](https://img.shields.io/badge/10%20December%202026-404040?style=flat-square) |
| ![Assessment Type](https://img.shields.io/badge/🔬_Assessment%20Type-C00000?style=flat-square) | ![Type](https://img.shields.io/badge/Authorised%20Web%20Application%20Security%20Assessment-404040?style=flat-square) |
| ![Status](https://img.shields.io/badge/✅_Status-C00000?style=flat-square) | ![Completed](https://img.shields.io/badge/Completed-404040?style=flat-square) |


---

## ![TABLE OF CONTENTS](https://img.shields.io/badge/📑-TABLE%20OF%20CONTENTS-2B2D42?style=for-the-badge)

1. [Executive Summary](#-1-executive-summary)
2. [Assessment Scope](#-2-assessment-scope)
3. [Methodology and Tools](#-3-methodology-and-tools)
4. [Findings Summary](#-4-findings-summary)
5. [Detailed Findings](#-5-detailed-findings)
6. [Assessment Limitations](#-6-assessment-limitations)
7. [Overall Risk Assessment](#-7-overall-risk-assessment)
8. [Conclusion](#-8-conclusion)
9. [Evidence Register](#-9-evidence-register)

---

## ![EXECUTIVE SUMMARY](https://img.shields.io/badge/🎯-01%20EXECUTIVE%20SUMMARY-111318?style=for-the-badge)

An authorised security assessment was conducted against the Mediroza Hospital training website to identify weaknesses in its web application, authentication mechanisms, document protection, and exposure of sensitive information.

The assessment identified multiple security vulnerabilities, including username enumeration, a successful SQL injection authentication bypass, weak PDF document passwords, sensitive metadata disclosure, and an exposed database backup directory.

> ![Key Security Observation](https://img.shields.io/badge/⚠️_Key%20Security%20Observation-B22222?style=flat-square&labelColor=1a1a1a)
>
> The patient login mechanism could be bypassed using a crafted username input. This provided access to the patient portal and enabled the retrieval of all three PDF reports.

Further examination of the documents identified weak password protection and metadata containing an internal reference to a database backup directory. The exposed `/old/` directory contained a downloadable SQL backup with staff salary information and shareholder records.

These findings demonstrate weaknesses in authentication, sensitive document handling, and server-side information protection.

## ![ASSESSMENT SCOPE](https://img.shields.io/badge/🎯-02%20ASSESSMENT%20SCOPE-17243A?style=for-the-badge)

The assessment focused on the following target and application areas:

| 🔎 Area            | Assessment Focus                         |
| ------------------ | ---------------------------------------- |
| 🌐 Public website  | Reconnaissance and information gathering |
| 🔐 Patient portal  | Authentication and input handling        |
| 👤 Staff portal    | Login page reconnaissance                |
| 📄 Patient reports | Document access and password protection  |
| 🤖 `/robots.txt`   | Disclosed directory references           |
| 📂 `/old/`         | Directory listing and backup exposure    |
| 🗄️ SQL backup     | Offline review of exposed records        |

Testing was limited to the authorised training environment and the activities required by the assignment.

## ![METHODOLOGY AND TOOLS](https://img.shields.io/badge/🧰-03%20METHODOLOGY%20AND%20TOOLS-0B3C5D?style=for-the-badge)

The assessment followed a structured penetration testing approach.

### ![RECONNAISSANCE](https://img.shields.io/badge/🔍-Reconnaissance%20%26%20Discovery-2B6CB0?style=flat-square)

- Browser-based website inspection
- `curl` for HTTP requests and response inspection
- Review of `robots.txt` and sitemap information
- DIRB directory discovery attempt

### ![AUTH TESTING](https://img.shields.io/badge/🔐-Authentication%20%26%20App%20Testing-6B46C1?style=flat-square)

- Manual login input testing
- SQL injection authentication bypass demonstration
- SQLMap for automated SQL injection testing

### ![DOCUMENT ANALYSIS](https://img.shields.io/badge/📄-Document%20Analysis-B7791F?style=flat-square)

- Networkwalks Hash Calculator and Password Cracker
- `qpdf` for PDF decryption verification
- `exiftool` for document metadata extraction

### ![DB ANALYSIS](https://img.shields.io/badge/🗄️-Database%20Backup%20Analysis-2C7A7B?style=flat-square)

- `grep` for targeted content review
- Python and command-line inspection of SQL records
- Offline review of staff and shareholder data

## ![FINDINGS SUMMARY](https://img.shields.io/badge/🚨-04%20FINDINGS%20SUMMARY-C65102?style=for-the-badge)

The assessment identified seven security findings.

| ID   | Vulnerability                                     | Location               | Severity    |
| ---- | ------------------------------------------------- | ---------------------- | ----------- |
| F-01 | Username enumeration                              | `patient/login.php`    | 🟠 Medium   |
| F-02 | SQL injection authentication bypass               | `patient/login.php`    | 🔴 Critical |
| F-03 | Patient PDF reports accessible after login bypass | `patient/reports/`     | 🟠 High     |
| F-04 | Weak PDF passwords                                | Patient report PDFs    | 🟠 High     |
| F-05 | Sensitive PDF metadata disclosure                 | `patient_report_3.pdf` | 🟡 Medium   |
| F-06 | Exposed backup directory with directory listing   | `/old/`                | 🔴 Critical |
| F-07 | Confidential staff and shareholder data exposed   | SQL backup             | 🔴 Critical |

### ![SEVERITY DISTRIBUTION](https://img.shields.io/badge/📊-Severity%20Distribution-4A4E69?style=flat-square)

| Severity    | Number of Findings |
| ----------- | -----------------: |
| 🔴 Critical |                  3 |
| 🟠 High     |                  2 |
| 🟡 Medium   |                  2 |
| 🟢 Low      |                  0 |
| **Total**   |              **7** |

---

## ![DETAILED FINDINGS](https://img.shields.io/badge/🐛-05%20DETAILED%20FINDINGS-B3261E?style=for-the-badge)

### Username Enumeration ![MEDIUM](https://img.shields.io/badge/F--01%20MEDIUM-D4A017?style=flat-square&labelColor=1a1a1a)


**Affected Location:** `patient/login.php`

**📝 Description**

The patient login page returned different error responses depending on whether the submitted username existed.

The observed responses distinguished an unknown username from an incorrect password. This behaviour could allow an attacker to identify valid usernames before attempting further attacks.

**⚠️ Impact**

- Identification of valid patient accounts.
- Increased effectiveness of targeted password attacks.
- Potential exposure of account-related information.

**🛠️ Recommendation**

- Return a consistent authentication error for invalid usernames and passwords.
- Apply rate limiting to login attempts.
- Monitor repeated authentication failures.

---

### SQL Injection Authentication Bypass ![CRITICAL](https://img.shields.io/badge/F--02-CRITICAL-D62828?style=flat-square&labelColor=1a1a1a)

**Affected Location:** `patient/login.php`
**Affected Input:** Username field

**📝 Description**

Manual testing demonstrated that the patient login form was vulnerable to SQL injection.

During the authorised test, the username input `admin' -- ` combined with a random password was accepted by the application. The application granted access to the patient portal without a valid password.

SQLMap did not independently confirm the vulnerability during the initial automated test. Its results were inconclusive because of unstable responses and repeated HTTP 400 responses. The successful manual login demonstration provided direct evidence of the authentication bypass.

**⚠️ Impact**

- Authentication could be bypassed.
- Restricted patient portal access could be obtained.
- Patient reports could be accessed and downloaded.
- Confidential information could be exposed.

**🛠️ Recommendation**

- Replace dynamically constructed SQL queries with prepared statements.
- Use parameterised queries for all database operations.
- Validate and safely handle user input.
- Avoid displaying database error messages to users.
- Review authentication and session management logic.
- Audit access to sensitive patient records.

---

### 📄 Patient PDF Reports Accessible After Authentication Bypass ![HIGH](https://img.shields.io/badge/F--03-HIGH-E87500?style=flat-square&labelColor=1a1a1a)


**Affected Area:** Patient reports under `patient/reports/`

**📝 Description**

Following the successful patient portal authentication bypass, all three patient PDF reports were downloaded as instructed in the assessment.

This demonstrated that the authentication weakness could lead to access to restricted patient documents.

**⚠️ Impact**

- Potential disclosure of confidential patient information.
- Unauthorised access to protected medical documents.
- Privacy and confidentiality risks.

**🛠️ Recommendation**

- Store sensitive documents outside the public web root where practical.
- Enforce server-side authorisation checks for every document request.
- Ensure users can only access documents assigned to their accounts.
- Log and monitor document access.
- Apply appropriate encryption and access controls.

---

### 🔐 Weak Password Protection on PDF Reports ![HIGH](https://img.shields.io/badge/F--04-HIGH-E87500?style=flat-square&labelColor=1a1a1a)


**Affected Files:** All three patient PDF reports

**📝 Description**

The downloaded PDF documents were password-protected. However, password recovery testing using the Networkwalks Hash Calculator and Password Cracker successfully recovered the passwords.

The third document was also successfully decrypted using `qpdf`. A verification check confirmed that the resulting copy was no longer encrypted.

**⚠️ Impact**

- Confidential documents could be opened after password recovery.
- Weak document passwords reduced the effectiveness of encryption.
- Exposure of medical information could occur if protected files were obtained.

**🛠️ Recommendation**

- Use strong, unique passwords for sensitive documents.
- Avoid predictable or commonly used passwords.
- Prefer centrally managed access controls over password-only document protection.
- Use modern encryption settings.
- Review how document passwords are generated and distributed.

---

### 🕵️ Sensitive PDF Metadata Disclosure ![MEDIUM](https://img.shields.io/badge/F--05-MEDIUM-D4A017?style=flat-square&labelColor=1a1a1a)

**Affected File:** `patient_report_3.pdf`

**📝 Description**

Metadata analysis using ExifTool identified information that should not have been included in a document intended for external or patient-facing use.

The metadata included:

- **Author:** `j.malik`
- **Comment:** `DB backup moved to /old before site migration, do not delete`

The comment revealed an internal server directory reference and provided a clue for further investigation.

A matching staff identifier was found during offline analysis of the exposed database backup. This correlation does not independently establish who created or moved the backup.

**⚠️ Impact**

- Disclosure of internal usernames or staff identifiers.
- Exposure of internal infrastructure information.
- Additional clues that could assist further reconnaissance.

**🛠️ Recommendation**

- Remove unnecessary metadata before distributing documents.
- Use automated metadata sanitisation during document generation.
- Review document creation and export processes.
- Avoid including internal operational notes in public documents.

---

### 📂 Exposed Backup Directory and Directory Listing ![CRITICAL](https://img.shields.io/badge/F--06-CRITICAL-D62828?style=flat-square&labelColor=1a1a1a)

**Affected Location:** `/old/`

**📝 Description**

The `/old/` directory was referenced in the website's `robots.txt` file.

A request to the directory returned an accessible directory listing. The listing exposed the file:

`mediroza_db_backup_2019.sql`

The backup could be downloaded without authentication.

**⚠️ Impact**

- Unauthorised access to internal database backup files.
- Disclosure of confidential business and employee information.
- Increased risk of further attacks using exposed information.

**🛠️ Recommendation**

- Remove database backups from publicly accessible directories.
- Store backups outside the web root.
- Disable directory listing on the web server.
- Restrict backup access to authorised administrators.
- Implement secure backup retention and deletion policies.
- Review the website for other accidentally exposed backup files within the authorised scope.

---

### 🗄️ Confidential Staff Salary and Shareholder Data Exposure ![CRITICAL](https://img.shields.io/badge/F--07-CRITICAL-D62828?style=flat-square&labelColor=1a1a1a)

**Affected File:** `/old/mediroza_db_backup_2019.sql`

**📝 Description**

Offline analysis of the exposed SQL backup identified two database tables:

**👥 Staff Table**

Contained 30 records, including employee names, job titles, departments, email addresses, national identification information, monthly salaries, and employment dates.

**📈 Shareholders Table**

Contained 10 records, including shareholder names, share percentages, number of shares held, and share classes.

The database backup contained confidential organisational information in readable SQL format.

**⚠️ Impact**

- Exposure of employee personal and salary information.
- Disclosure of shareholder and ownership information.
- Potential identity theft, targeted social engineering, and privacy violations.
- Reputational and regulatory consequences for the organisation.

**🛠️ Recommendation**

- Remove the exposed backup from the public directory.
- Restrict database backup access.
- Encrypt backups at rest and in transit.
- Apply least-privilege access controls.
- Review backup storage and retention practices.
- Investigate possible access to the exposed file.
- Follow appropriate incident response and data breach procedures.

---

## ![ASSESSMENT LIMITATIONS](https://img.shields.io/badge/⚙️-06%20ASSESSMENT%20LIMITATIONS-3A3F44?style=for-the-badge)

The automated SQLMap test did not confirm SQL injection during its initial run. The target returned unstable responses and multiple HTTP 400 errors.

Manual testing subsequently demonstrated a successful authentication bypass. Therefore, the automated result is recorded as inconclusive rather than evidence that the application was secure.

The DIRB directory discovery attempt was also inconclusive because the tool could not establish a stable not-found response. The exposed `/old/` directory was independently identified and verified through a direct request.

The assessment did not include unrestricted server scanning, destructive testing, or changes to the target environment.

## ![OVERALL RISK ASSESSMENT](https://img.shields.io/badge/📊-07%20OVERALL%20RISK%20ASSESSMENT-7A0C0C?style=for-the-badge)

The assessment identified three Critical findings, two High findings, and two Medium findings.

The critical issues present substantial risks because authentication could be bypassed and confidential database records were publicly accessible.

The combination of authentication weaknesses, exposed documents, weak PDF passwords, and an accessible database backup increases the likelihood and potential impact of unauthorised information disclosure.

### ![PRIORITY REMEDIATION](https://img.shields.io/badge/🚩-Priority%20Remediation-C1121F?style=flat-square)

1. **Immediate:** Fix SQL injection and authentication bypass.
2. **Immediate:** Remove publicly accessible database backups.
3. **High priority:** Enforce document-level access controls.
4. **High priority:** Strengthen PDF password protection.
5. **Medium priority:** Remove sensitive metadata and improve login error handling.

## ![CONCLUSION](https://img.shields.io/badge/🏁-08%20CONCLUSION-1B263B?style=for-the-badge)

The authorised assessment successfully identified several security weaknesses in the Mediroza Hospital training website.

The most significant results were the successful patient portal authentication bypass, retrieval of all three patient PDF reports, recovery of their document passwords, discovery of sensitive PDF metadata, and exposure of a database backup containing staff and shareholder information.

The findings demonstrate the importance of secure authentication, prepared SQL statements, proper document protection, metadata sanitisation, and secure backup storage.

Immediate remediation should prioritise the SQL injection vulnerability and public exposure of the database backup. Further attention should be given to document access controls, password strength, and information disclosure.

 > ![Final Assessment Status](https://img.shields.io/badge/🛡️_Final%20Assessment%20Status-COMPLETED-0B6E4F?style=flat-square&labelColor=1a1a1a)
>
> **Prepared for:** Networkwalks Cybersecurity Internship, Batch B084
> 
> **By:** Rotimi Ogunbiyi


---

## ![EVIDENCE REGISTER](https://img.shields.io/badge/📸-09%20EVIDENCE%20REGISTER-0B6E4F?style=for-the-badge)

The following evidence was retained in support of this report. Screenshots and supporting files are included where applicable.

| Evidence ID | Description                                        |
| ----------- | -------------------------------------------------- |
| M1-01       | 🌐 Website reconnaissance and public pages         |
| M1-02       | 🔐 Patient and staff login page inspection         |
| M1-03       | 🐛 SQL injection authentication bypass             |
| M1-04       | 🔓 Successful patient portal access                |
| M1-05       | 📄 Download confirmation for all three PDF reports |
| M2-01       | 🔑 PDF hash identification and password recovery   |
| M2-02       | 🔓 Successful PDF decryption verification          |
| M3-01       | 🕵️ PDF metadata extraction                        |
| M3-02       | 📂 `/old/` directory listing                       |
| M3-03       | 🗄️ SQL backup download confirmation               |
| M3-04       | 📊 Staff and shareholder record analysis           |

### ![EVIDENCE HANDLING](https://img.shields.io/badge/🔒-Evidence%20Handling%20%26%20Confidentiality-5C7A99?style=flat-square)

Patient information, employee personal information, national identification details, passwords, and other confidential values should remain in restricted assessment evidence.

Do not publish raw records or unredacted screenshots in a public portfolio.

Due to the confidential nature of the information discovered during testing, only selected and sanitised screenshots are included in this report. Additional evidence was retained privately for assessment verification.

---

<p align="center">
  <b>🔐 Learn. Test. Document. Secure.</b>
</p>

<p align="center">
  <sub>Cybersecurity Internship | Networkwalks | Batch B084</sub>
</p>


Week4-Mediroza-Penetration-Testing/
│
├── README.md
│
├── report/
│   └── 
│
└── evidence/
    ├── M1-01-reconnaissance.png
    ├── M1-02-login-inspection.png
    ├── M1-03-sql-injection.png
    ├── M1-04-portal-access.png
    ├── M1-05-pdf-download.png
    ├── M2-01-password-recovery.png
    ├── M2-02-pdf-decryption.png
    ├── M3-01-metadata-analysis.png
    ├── M3-02-directory-listing.png
    ├── M3-03-database-backup.png
    └── M3-04-database-analysis.png
