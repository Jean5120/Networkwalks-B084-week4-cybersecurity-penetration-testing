# NETWORKWALKS – WEEK 4
## Penetration Testing & Vulnerability Assessment
### Mediroza General Hospital

![Cybersecurity](https://img.shields.io/badge/Project-Penetration%20Testing-blue)
![Programme](https://img.shields.io/badge/Programme-Networkwalks-orange)
![Batch](https://img.shields.io/badge/Batch-B084-green)
![Status](https://img.shields.io/badge/Assessment-Week%204-purple)

---

## 1. Executive Summary

This repository documents the penetration testing and vulnerability assessment activities undertaken as part of the Networkwalks Week 4 cybersecurity assessment.

The assessment involved investigating the security posture of a simulated hospital web infrastructure, identifying exposed resources, examining authentication mechanisms, analysing DNS configurations, and investigating potential information disclosure vulnerabilities.

The assessment consisted of four milestones:

1. **Milestone 1 – Initial Access**
2. **Milestone 2 – Data Extraction**
3. **Milestone 3 – Critical Data Exposure**
4. **Milestone 4 – Final Penetration Testing Report**

The investigation identified several technical observations, including web server information, DNS configuration details, accessible website resources, and directory references.

Further investigation identified an SQL database backup containing employee-related information, salary records and shareholder information.

The assessment highlighted the importance of protecting sensitive database backups, restricting access to internal resources, securing authentication mechanisms and implementing appropriate information security controls.

All confidential information and actual infrastructure addresses have been excluded from this repository.

---

## 2. Assessment Scope and Methodology

### 2.1 Assessment Scope

**Target:** [REDACTED TARGET DOMAIN]

**Assessment Type:** Black-Box Penetration Testing

**Environment:** Kali Linux / VirtualBox

The assessment covered:

- Domain and DNS reconnaissance.
- Website technology identification.
- Web server response analysis.
- Directory and resource discovery.
- Patient portal investigation.
- Authentication interface analysis.
- PDF document security assessment.
- Database backup investigation.
- Employee information exposure.
- Shareholder information exposure.
- Security risk assessment and remediation.

### 2.2 Methodology

The assessment followed a structured penetration testing methodology:

1. Reconnaissance and information gathering.
2. Identification of exposed resources and potential entry points.
3. Examination of authentication mechanisms.
4. Investigation of document security.
5. Analysis of exposed database information.
6. Evidence collection and verification.
7. Risk classification.
8. Recommendations and remediation.

### 2.3 Testing Restrictions

All activities were intended for the authorised educational testing environment.

No confidential information, patient records, credentials or private infrastructure details are published.

---

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| WHOIS | Domain registration reconnaissance |
| WhatWeb | Website technology identification |
| DIG | DNS record investigation |
| NSLookup | DNS information gathering |
| cURL | HTTP response and header analysis |
| DNSRecon | DNS enumeration |
| Nmap | Network discovery and scanning |
| Zenmap | Graphical network scanning |
| Wireshark | Network traffic analysis |
| John the Ripper | Password-security auditing |
| Hydra | Authentication security testing |
| Burp Suite | Web application security assessment |
| VirtualBox | Virtual laboratory environment |
| GitHub | Documentation and version control |

---

# 4. Milestone 1 – Initial Access

## 4.1 Objective

The objective of Milestone 1 was to conduct reconnaissance, identify potential entry points, investigate authentication mechanisms and locate three patient laboratory PDF reports.

### 4.2 Domain Reconnaissance

**Tool:** WHOIS

WHOIS was used to investigate domain registration information and identify relevant infrastructure details.

Information examined included:

- Domain registrar.
- Domain registration status.
- Registration and expiry information.
- Nameserver configuration.
- DNSSEC status.

**Finding:**

The domain registration investigation identified an unsigned DNSSEC configuration.

**Security implication:**

DNSSEC provides an additional layer of protection against certain DNS-related attacks. Its absence represents an opportunity to strengthen DNS security.

### 4.3 Website Technology Identification

**Tool:** WhatWeb

WhatWeb was used to identify technologies and server information associated with the target website.

**Findings:**

- The web server was identified as LiteSpeed.
- An initial request returned HTTP 403 Forbidden.
- Server identification information was disclosed in the response.

**Security implication:**

Server technology disclosure can assist reconnaissance by providing information about the hosting environment.

### 4.4 DNS Enumeration

**Tools:** DIG and DNSRecon

DNS enumeration was conducted to identify publicly available DNS records.

Records investigated included:

- A records.
- NS records.
- MX records.
- TXT records.
- SOA records.
- SPF configuration.
- DMARC configuration.
- SRV records.

**Findings:**

- SPF configuration included a soft-fail mechanism.
- DMARC was configured with a monitoring policy.
- DNSSEC was unsigned.
- Additional service records relating to CalDAV, CardDAV and autodiscovery were identified.

**Security implication:**

The DNS configuration presented opportunities to strengthen email authentication, domain security and infrastructure information management.

### 4.5 HTTP Response Analysis

**Tool:** cURL

HTTP response headers were examined using cURL.

**Findings:**

- The root website returned HTTP 200 OK.
- LiteSpeed server identification was present.
- HTML content was returned.
- The recorded content length was approximately 5.4 KB.

**Security implication:**

Unnecessary server information disclosure should be minimised through appropriate configuration.

### 4.6 Directory Discovery

**Resource:** robots.txt

The robots.txt file was examined to identify publicly referenced website directories.

The investigation identified references relating to:

- Patient portal resources.
- Staff portal resources.
- An older website directory.

**Security implication:**

The robots.txt file does not provide access control. Sensitive directories must be protected through proper authentication and authorisation.

### 4.7 Patient Portal Investigation

The patient login interface was examined to understand its authentication structure.

**Findings:**

- Username input field.
- Password input field.
- POST-based login form.
- Login endpoint.
- Response indicating that username and password information was required when fields were left empty.

The investigation established the structure of the authentication interface.

Successful authentication bypass or unauthorised access to restricted patient records was not established by the available evidence.

### 4.8 Milestone 1 Outcome

The reconnaissance activities produced findings relating to domain registration, DNS configuration, server identification, website resources and the patient authentication interface.

The milestone required identifying three patient laboratory PDF reports. Their successful retrieval and restricted-area access remain unverified in the available evidence.

---

# 5. Milestone 2 – Data Extraction

## 5.1 Objective

The objective of Milestone 2 was to investigate the encryption applied to the three patient laboratory PDF reports identified during Milestone 1.

The assessment required examining document protection and attempting authorised password recovery.

### 5.2 Password Security Assessment

**Tool:** John the Ripper

John the Ripper was identified as the password-security auditing tool for this milestone.

The intended assessment involved:

- Examining PDF encryption.
- Identifying document protection formats.
- Assessing password-security characteristics.
- Applying password-auditing techniques.
- Documenting successful recovery where demonstrated.

### 5.3 Findings and Limitations

The available assessment evidence does not establish successful John the Ripper recovery or successful decryption of all three PDF documents.

Accordingly, successful document recovery is not claimed.

No patient laboratory contents or confidential medical information are reproduced.

### 5.4 Milestone 2 Outcome

The milestone established the requirement for document encryption analysis and password-security auditing.

Further verified evidence is required to confirm successful recovery.

---

# 6. Milestone 3 – Critical Data Exposure

## 6.1 Objective

The objective of Milestone 3 was to investigate further information exposure within the assessment environment.

The milestone specifically involved identifying:

- Employee salary information.
- Hospital shareholder information.

### 6.2 Database Backup Identification

During the investigation, an SQL database backup associated with the hospital environment was identified and examined.

The database contained structured information relating to internal hospital administration.

Two relevant database tables were examined:

**Staff Table**

The staff table contained fields relating to:

- Employee identification.
- Job titles.
- Departments.
- Contact information.
- Salary information.
- Employment dates.

**Shareholders Table**

The shareholders table contained fields relating to:

- Shareholder identification.
- Shareholding percentages.
- Number of shares held.
- Share classifications.

### 6.3 Employee Information Exposure

The database examination confirmed that employee salary information was stored within the staff table.

The database contained records for 30 staff members.

**Security implications:**

- Unauthorised access could expose confidential employee information.
- Salary information could be misused for financial fraud.
- Personal identifiers could increase identity-related risks.
- Exposure could compromise employee privacy.

### 6.4 Shareholder Information Exposure

The database contained a dedicated shareholders table.

The table included information relating to shareholding percentages, shares held and share classifications.

The database contained 10 shareholder records.

**Security implications:**

- Unauthorised disclosure of ownership information.
- Exposure of confidential organisational information.
- Potential misuse of corporate and financial information.
- Increased risk of targeted business-related fraud.

### 6.5 Root Cause Analysis

The presence of an internal SQL database backup within the investigated environment represents a significant information-security concern.

Potential contributing weaknesses include:

- Inadequate access controls.
- Improper backup storage.
- Insufficient separation between public-facing resources and internal files.
- Lack of appropriate backup protection.
- Inadequate monitoring of sensitive file access.

### 6.6 Milestone 3 Outcome

The SQL database examination identified employee salary information and shareholder information within the database structure.

This demonstrated the potential consequences of insufficiently protected database backups.

All confidential records have been excluded from this repository.

---

# 7. Milestone 4 – Final Penetration Testing Report

## 7.1 Objective

Milestone 4 involved consolidating the findings from the previous milestones into a professional penetration testing report.

The report evaluates identified weaknesses, documents supporting evidence, assigns risk ratings and provides recommendations for remediation.

### 7.2 Consolidated Findings

| Finding ID | Description | Risk Rating |
|---|---|---|
| F-01 | Web server technology disclosure | Low |
| F-02 | Publicly accessible directory references | Low |
| F-03 | DNS and email security configuration observations | Medium |
| F-04 | Patient portal authentication interface requiring further testing | Informational |
| F-05 | Database backup containing sensitive employee information | High |
| F-06 | Shareholder information exposure within database backup | High |

*Risk ratings represent preliminary assessments based on available evidence and should be validated against the organisation's risk assessment framework.*

### 7.3 Risk Rating Justification

**Low Risk**

Disclosure of server technology and directory references can assist reconnaissance but does not independently demonstrate successful exploitation.

**Medium Risk**

DNS and email configuration observations indicate opportunities to strengthen domain and email security.

**High Risk**

The database backup contained sensitive employee and organisational information. Unauthorised access could result in significant confidentiality and privacy consequences.

**Informational**

The patient portal authentication interface was identified and examined. Successful authentication bypass was not demonstrated.

---

# 8. Recommendations and Remediation

## 8.1 Database Backup Security

- Remove database backups from publicly accessible directories.
- Store backups outside the public web root.
- Restrict access to authorised administrators.
- Encrypt backup files.
- Implement secure backup retention procedures.
- Monitor access to backup files.
- Regularly review file permissions.

## 8.2 Employee Data Protection

- Apply strict access controls to employee records.
- Restrict access to salary information.
- Encrypt sensitive personal information.
- Implement role-based access controls.
- Review database permissions regularly.
- Maintain appropriate audit logs.

## 8.3 Shareholder Information Protection

- Restrict access to ownership and financial records.
- Store internal corporate information securely.
- Apply database-level access restrictions.
- Monitor access to sensitive corporate records.
- Implement appropriate information classification procedures.

## 8.4 DNS and Email Security

- Review SPF configuration.
- Move towards an appropriately tested DMARC enforcement policy.
- Implement DNSSEC where supported.
- Review publicly exposed service records.
- Regularly audit domain configuration.

## 8.5 Web Server Security

- Review HTTP response headers.
- Minimise unnecessary server technology disclosure.
- Keep server software and components updated.
- Apply appropriate security headers.
- Review public-facing directory permissions.
- Restrict access to sensitive resources.

## 8.6 Patient Portal Security

- Implement robust authentication controls.
- Enforce secure session management.
- Apply rate limiting.
- Implement appropriate account lockout protections.
- Validate user input on the server side.
- Apply role-based access control.
- Conduct regular authorised security assessments.

---

# 9. Overall Assessment Conclusion

The Week 4 Networkwalks assessment provided practical experience in conducting a structured penetration testing engagement.

The investigation demonstrated the importance of reconnaissance, DNS enumeration, website technology identification, HTTP analysis, authentication investigation and database security.

The most significant documented finding was the presence of sensitive employee and shareholder information within an internal SQL database backup.

This highlighted the importance of secure backup storage, appropriate access controls and the protection of confidential organisational information.

The assessment also identified opportunities to strengthen DNS and email security configuration and reduce unnecessary information disclosure.

The available evidence does not establish successful completion of every exploitation objective in Milestones 1 and 2. These limitations have been documented transparently.

The assessment reinforced the importance of responsible penetration testing, evidence-based reporting, risk assessment and practical remediation.

---

# 10. Evidence and Supporting Documentation

Supporting evidence should be organised into the following categories:

| Evidence ID | Description |
|---|---|
| E-01 | WHOIS reconnaissance |
| E-02 | WhatWeb website identification |
| E-03 | DNS enumeration results |
| E-04 | cURL HTTP response headers |
| E-05 | robots.txt directory references |
| E-06 | Patient portal authentication interface |
| E-07 | SQL database structure |
| E-08 | Employee information exposure – sanitised |
| E-09 | Shareholder information exposure – sanitised |
| E-10 | Final risk assessment and remediation |

All screenshots must be reviewed and sanitised before publication.

---

# 11. Repository Structure

```text
networkwalks-week4-penetration-testing/
│
├── README.md
│
├── Milestone-1-Initial-Access/
│   ├── reconnaissance.md
│   ├── dns-enumeration.md
│   ├── web-analysis.md
│   └── evidence/
│
├── Milestone-2-Data-Extraction/
│   ├── pdf-security-analysis.md
│   └── evidence/
│
├── Milestone-3-Critical-Data-Exposure/
│   ├── database-analysis.md
│   └── evidence/
│
├── Milestone-4-Final-Report/
│   ├── penetration-testing-report.md
│   ├── risk-assessment.md
│   └── recommendations.md
│
├── tools/
│   └── tools-used.md
│
└── .gitignore
