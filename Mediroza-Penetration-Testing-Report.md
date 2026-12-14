# MEDIROZA HOSPITAL
## Penetration Testing Report

**Assessment:** Week 4 Cybersecurity Internship  
**Training Provider:** Networkwalks  
**Batch:** B084 
**Target:** `https://medirozahospital.com`  
**Assessment Date:** 10 December 2026  
**Assessment Type:** Authorised Web Application Security Assessment  
**Status:** Completed

---

## 1. Executive Summary

An authorised security assessment was conducted against the Mediroza Hospital training website to identify weaknesses in its web application, authentication mechanisms, document protection, and exposure of sensitive information.

The assessment identified multiple security vulnerabilities, including username enumeration, a successful SQL injection authentication bypass, weak PDF document passwords, sensitive metadata disclosure, and an exposed database backup directory.

The most significant finding was a successful authentication bypass through the patient login page. The application accepted a crafted username input and granted access despite the use of an invalid password. This allowed the retrieval of all three patient PDF reports as instructed in the exercise.

Further examination of the documents revealed weak password protection and metadata that referenced an internal database backup directory. The exposed `/old/` directory contained a downloadable SQL backup with staff salary information and shareholder records.

These findings demonstrate weaknesses in authentication, sensitive document handling, and server-side information protection.

## 2. Assessment Scope

The assessment focused on the following target and application areas:

| Area | Assessment focus |
|---|---|
| Public website | Reconnaissance and information gathering |
| Patient portal | Authentication and input handling |
| Staff portal | Login page reconnaissance |
| Patient reports | Document access and password protection |
| `/robots.txt` | Disclosed directory references |
| `/old/` | Directory listing and backup exposure |
| SQL backup | Offline review of exposed records |

Testing was limited to the authorised training environment and the activities required by the assignment.

## 3. Methodology and Tools

The assessment followed a structured penetration testing approach.

**Reconnaissance and discovery**
- Browser-based website inspection
- `curl` for HTTP requests and response inspection
- Review of `robots.txt` and sitemap information
- DIRB directory discovery attempt

**Authentication and application testing**
- Manual login input testing
- SQL injection authentication bypass demonstration
- SQLMap for automated SQL injection testing

**Document analysis**
- Networkwalks Hash Calculator and Password Cracker
- `qpdf` for PDF decryption verification
- `exiftool` for document metadata extraction

**Database backup analysis**
- `grep` for targeted content review
- Python and command-line inspection of SQL records
- Offline review of staff and shareholder data

## 4. Findings Summary

| No. | Finding | Location | Risk |
|---|---|---|---|
| 1 | Username enumeration | `patient/login.php` | Medium |
| 2 | SQL injection authentication bypass | `patient/login.php` | Critical |
| 3 | Patient PDF reports accessible after login bypass | `patient/reports/` | High |
| 4 | Weak PDF passwords | Patient report PDFs | High |
| 5 | Sensitive PDF metadata disclosure | `patient_report_3.pdf` | Medium |
| 6 | Exposed backup directory with directory listing | `/old/` | Critical |
| 7 | Confidential staff and shareholder data exposed | `/old/mediroza_db_backup_2019.sql` | Critical |

## 5. Detailed Findings

### Finding 1: Username Enumeration

**Severity:** Medium  
**Affected location:** `patient/login.php`

**Description:**  
The patient login page returned different error responses depending on whether the submitted username existed.

The observed responses distinguished an unknown username from an incorrect password. This behaviour could allow an attacker to identify valid usernames before attempting further attacks.

**Impact:**
- Identification of valid patient accounts.
- Increased effectiveness of targeted password attacks.
- Potential exposure of account-related information.

**Recommendation:**
- Return a consistent authentication error for invalid usernames and passwords.
- Apply rate limiting to login attempts.
- Monitor repeated authentication failures.

### Finding 2: SQL Injection Authentication Bypass

**Severity:** Critical  
**Affected location:** `patient/login.php`  
**Affected input:** Username field

**Description:**  
Manual testing demonstrated that the patient login form was vulnerable to SQL injection.

During the authorised test, the username input `xxxxx' -- ` combined with a random password was accepted by the application. The application granted access to the patient portal without a valid password.

SQLMap did not independently confirm the vulnerability during the initial automated test. Its results were inconclusive because of unstable responses and repeated HTTP 400 responses. The successful manual login demonstration provided direct evidence of the authentication bypass.

**Impact:**
- Authentication could be bypassed.
- Restricted patient portal access could be obtained.
- Patient reports could be accessed and downloaded.
- Confidential information could be exposed.

**Recommendation:**
- Replace dynamically constructed SQL queries with prepared statements.
- Use parameterised queries for all database operations.
- Validate and safely handle user input.
- Avoid displaying database error messages to users.
- Review authentication and session management logic.
- Audit access to sensitive patient records.

### Finding 3: Patient PDF Reports Accessible After Authentication Bypass

**Severity:** High  
**Affected area:** Patient reports under `patient/reports/`

**Description:**  
After successfully bypassing patient portal authentication, all three patient PDF reports downloaded as instructed in the assessment.

This demonstrated that the authentication weakness could lead to access to restricted patient documents.

**Impact:**
- Potential disclosure of confidential patient information.
- Unauthorised access to protected medical documents.
- Privacy and confidentiality risks.

**Recommendation:**
- Store sensitive documents outside the public web root where practical.
- Enforce server-side authorisation checks for every document request.
- Ensure users can only access documents assigned to their accounts.
- Log and monitor document access.
- Apply appropriate encryption and access controls.

### Finding 4: Weak Password Protection on PDF Reports

**Severity:** High  
**Affected files:** All three patient PDF reports

**Description:**  
The downloaded PDF documents were password protected. However, password recovery testing using the Networkwalks Hash Calculator and Password Cracker successfully recovered the passwords.

The third document was also successfully decrypted using `qpdf`. A verification check confirmed that the resulting copy was no longer encrypted.

**Impact:**
- Confidential documents could be opened after password recovery.
- Weak document passwords reduced the effectiveness of encryption.
- Exposure of medical information could occur if protected files were obtained.

**Recommendation:**
- Use strong, unique passwords for sensitive documents.
- Avoid predictable or commonly used passwords.
- Prefer centrally managed access controls over password-only document protection.
- Use modern encryption settings.
- Review how document passwords are generated and distributed.

### Finding 5: Sensitive PDF Metadata Disclosure

**Severity:** Medium  
**Affected file:** `patient_report_3.pdf`

**Description:**  
Metadata analysis using ExifTool identified information that should not have been included in a document intended for external or patient-facing use.

The metadata included:

- Author: `j.malik`
- Comment: `DB backup moved to /old before site migration, do not delete`

The comment revealed an internal server directory reference and provided a clue for further investigation.

A matching staff identifier was found during offline analysis of the exposed database backup. This correlation does not independently establish who created or moved the backup.

**Impact:**
- Disclosure of internal usernames or staff identifiers.
- Exposure of internal infrastructure information.
- Additional clues that could assist further reconnaissance.

**Recommendation:**
- Remove unnecessary metadata before distributing documents.
- Use automated metadata sanitisation during document generation.
- Review document creation and export processes.
- Avoid including internal operational notes in public documents.

### Finding 6: Exposed Backup Directory and Directory Listing

**Severity:** Critical  
**Affected location:** `/old/`

**Description:**  
The `/old/` directory was referenced in the website's `robots.txt` file.

A request to the directory returned an accessible directory listing. The listing exposed the file:

`mediroza_db_backup_2019.sql`

The backup could be downloaded without authentication.

**Impact:**
- Unauthorised access to internal database backup files.
- Disclosure of confidential business and employee information.
- Increased risk of further attacks using exposed information.

**Recommendation:**
- Remove database backups from publicly accessible directories.
- Store backups outside the web root.
- Disable directory listing on the web server.
- Restrict backup access to authorised administrators.
- Implement secure backup retention and deletion policies.
- Review the website for other accidentally exposed backup files within the authorised scope.

### Finding 7: Confidential Staff Salary and Shareholder Data Exposure

**Severity:** Critical  
**Affected file:** `/old/mediroza_db_backup_2019.sql`

**Description:**  
Offline analysis of the exposed SQL backup identified two database tables:

**Staff table:** Contained 30 records, including employee names, job titles, departments, email addresses, national identification information, monthly salaries, and employment dates.

**Shareholders table:** Contained 10 records, including shareholder names, share percentages, number of shares held, and share classes.

The database backup contained confidential organisational information in readable SQL format.

**Impact:**
- Exposure of employee personal and salary information.
- Disclosure of shareholder and ownership information.
- Potential identity theft, targeted social engineering, and privacy violations.
- Reputational and regulatory consequences for the organisation.

**Recommendation:**
- Remove the exposed backup from the public directory.
- Restrict database backup access.
- Encrypt backups at rest and in transit.
- Apply least-privilege access controls.
- Review backup storage and retention practices.
- Investigate possible access to the exposed file.
- Follow appropriate incident response and data breach procedures.

## 6. Assessment Limitations

The automated SQLMap test did not confirm SQL injection during its initial run. The target returned unstable responses and multiple HTTP 400 errors.

Manual testing subsequently demonstrated a successful authentication bypass. Therefore, the automated result is recorded as inconclusive rather than evidence that the application was secure.

The DIRB directory discovery attempt was also inconclusive because the tool could not establish a stable not-found response. The exposed `/old/` directory was independently identified and verified through a direct request.

The assessment did not include unrestricted server scanning, destructive testing, or changes to the target environment.

## 7. Overall Risk Assessment

The assessment identified three Critical findings, two High findings, and two Medium findings.

The critical issues present substantial risks because authentication could be bypassed and confidential database records were publicly accessible.

The combination of authentication weaknesses, exposed documents, weak PDF passwords, and an accessible database backup increases the likelihood and potential impact of unauthorised information disclosure.

## 8. Conclusion

The authorised assessment successfully identified several security weaknesses in the Mediroza Hospital training website.

The most significant results were the successful patient portal authentication bypass, retrieval of all three patient PDF reports, recovery of their document passwords, discovery of sensitive PDF metadata, and exposure of a database backup containing staff and shareholder information.

The findings demonstrate the importance of secure authentication, prepared SQL statements, proper document protection, metadata sanitisation, and secure backup storage.

Immediate remediation should prioritise the SQL injection vulnerability and public exposure of the database backup. Further attention should be given to document access controls, password strength, and information disclosure.

**Assessment Status:** Completed  
**Report Prepared For:** Networkwalks Cybersecurity Internship, Batch B084
**By:** Rotimi Ogunbiyi
---

## 9. Evidence Register

| Evidence ID | Description |
|---|---|
| M1-01 | Website reconnaissance and public pages |
| M1-02 | Patient and staff login page inspection |
| M1-03 | SQL injection authentication bypass |
| M1-04 | Successful patient portal access |
| M1-05 | Download confirmation for all three PDF reports |
| M2-01 | PDF hash identification and password recovery |
| M2-02 | Successful PDF decryption verification |
| M3-01 | PDF metadata extraction |
| M3-02 | `/old/` directory listing |
| M3-03 | SQL backup download confirmation |
| M3-04 | Staff and shareholder record analysis |

**Evidence handling note:** Patient information, employee personal information, national identification details, passwords, and other confidential values remain in restricted assessment evidence.

Due to the confidential nature of the information discovered during testing, only selected and sanitised screenshots are included in this report. Additional evidence was retained privately for assessment verification.
