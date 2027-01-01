# Day 06 — Protect Against Threats, Risks, and Vulnerabilities

**Date:** 1 January 2027  
**Learning area:** Google Cybersecurity Professional Certificate — Module 3  
**Status:** In progress  
**Focus covered so far:** Security frameworks, security controls, CIA Triad, NIST Cybersecurity Framework, compliance, and major security regulations and standards.

> **Note:** These are the topics studied so far on Day 06. This document is a work in progress and will be expanded as the remaining lessons are completed.

---

## 1. Introduction to Protecting Against Threats, Risks, and Vulnerabilities

Organisations use security frameworks, controls, policies, and procedures to protect their systems, information, and people from threats and risks.

Cybersecurity is not a one-time activity. Threats change, systems evolve, and organisations must continuously review and improve their security practices.

### 1.1 Security as a continuous process

A useful analogy is protecting a garden. A gardener plans the garden, considers possible risks, installs fences or other protective measures, watches for problems, and adapts when unexpected conditions appear.

Organisational security works in a similar way:

- Identify valuable assets and possible risks.
- Establish policies and procedures.
- Apply suitable security controls.
- Monitor systems and activities.
- Review results and improve security measures.

### 1.2 Security keys and authentication

A security key can be used as an additional authentication factor. It helps verify a user's identity and can provide protection even if a password is compromised.

The important idea is that relying on a password alone may not be sufficient. Additional authentication factors can strengthen account security.

---

## 2. Security Frameworks and Security Controls

### 2.1 What is a security framework?

A **security framework** is a set of guidelines used to build plans that help an organisation mitigate risks and threats to its data and privacy.

Frameworks provide a structured approach to managing security through a security lifecycle.

### 2.2 Security lifecycle

A **security lifecycle** is a constantly evolving set of policies and standards that defines how an organisation:

- Manages risks.
- Follows established guidelines.
- Meets regulatory and legal requirements.
- Reviews and improves its security practices.

The lifecycle is ongoing because risks, technologies, business needs, and regulations can change.

### 2.3 Purposes of security frameworks

Security frameworks help organisations:

- Protect personally identifiable information (PII).
- Secure financial information.
- Identify security weaknesses.
- Manage organisational risks.
- Align security activities with business goals.

### 2.4 Four core components of security frameworks

1. **Identify and document security goals.**  
   An organisation identifies what it needs to protect and records its security objectives. For example, it may set a goal of aligning its data-handling practices with GDPR.

2. **Set guidelines to achieve the goals.**  
   The organisation develops policies and guidelines that explain how the objectives should be achieved. For example, it may create policies for handling individual users' personal-data requests.

3. **Implement strong security processes.**  
   The organisation puts procedures into practice. For example, it may establish a process for handling verified requests to update or delete profile information.

4. **Monitor and communicate results.**  
   The organisation monitors its systems and reports potential security or compliance issues to the appropriate manager or compliance officer.

These components help security analysts collaborate with other members of the security team to document, implement, and use security policies and procedures.

### 2.5 What are security controls?

**Security controls** are safeguards designed to reduce specific security risks.

Example: An organisation may require employees to complete privacy training to reduce the risk of data breaches. A security analyst may use a software tool to assign the training and track completion.

### 2.6 Frameworks vs. controls

| Security frameworks | Security controls |
|---|---|
| Provide an overall structure and guidelines. | Provide safeguards that address specific risks. |
| Help define security goals and processes. | Help put security requirements into practice. |
| Guide how security is managed over time. | Reduce the likelihood or impact of particular risks. |

**Remember:** A framework guides the security programme; controls are the safeguards used within it.

---

## 3. The CIA Triad

The **CIA Triad** is a foundational information-security model consisting of Confidentiality, Integrity, and Availability. It helps organisations think about security risks when designing systems and policies.

### 3.1 Confidentiality

**Confidentiality** means ensuring that information is accessible only to authorised people, systems, or processes.

Examples of measures that support confidentiality:

- Access controls.
- Authentication and authorisation.
- Encryption.
- Multi-factor authentication (MFA).

Example: Only authorised staff should be able to view a customer's sensitive personal information.

### 3.2 Integrity

**Integrity** means maintaining the accuracy, authenticity, and reliability of information. Data should not be changed improperly or without authorisation.

Measures that can support integrity include:

- Hashing and integrity checks.
- Digital signatures.
- File-integrity monitoring.
- Audit logs and controlled change processes.

**Important distinction:** Encryption is mainly used to protect confidentiality. It does not, by itself, guarantee that data has not been altered.

### 3.3 Availability

**Availability** means ensuring that information and systems are accessible to authorised users when they need them.

Examples of measures that support availability:

- Backups.
- Disaster-recovery planning.
- Redundancy.
- System maintenance.
- Monitoring.

Example: An online banking service should remain accessible to legitimate customers when they need to use it.

### 3.4 CIA Triad summary

| Principle | Main question | Example |
|---|---|---|
| Confidentiality | Who is allowed to see the information? | Restricting access to customer records. |
| Integrity | Is the information accurate and trustworthy? | Detecting unauthorised changes to records. |
| Availability | Can authorised users access it when needed? | Maintaining backups and recovery systems. |

### 3.5 Assets and their value

An **asset** is an item that an organisation considers valuable. Its value can be associated with the cost or impact of losing, exposing, damaging, or disrupting it.

For example, an application that stores Social Security numbers or bank-account information contains sensitive data and may require stronger protection than a public news website.

Security teams should identify important assets because attackers may target assets that provide financial, operational, or personal value.

### 3.6 Least privilege

The **Principle of Least Privilege (PoLP)** means giving a user or process only the permissions necessary to perform its required tasks.

For example, an employee who only needs to view records should not automatically receive permission to modify or delete them.

**Do not confuse this with availability:** Least privilege limits access rights; availability concerns access to systems and information when authorised users need them.

---

## 4. NIST and the NIST Cybersecurity Framework

### 4.1 What is NIST?

**NIST** stands for the **National Institute of Standards and Technology**. It is a United States government agency that develops standards, guidelines, and other resources, including cybersecurity guidance.

### 4.2 What is the NIST Cybersecurity Framework?

The **NIST Cybersecurity Framework (NIST CSF)** is a framework of standards, guidelines, and best practices that organisations can use to understand, assess, prioritise, and manage cybersecurity risks.

Security teams may use it as a baseline when planning both short-term and long-term risk-management activities.

### 4.3 Why identify valuable assets and threat actors?

Security teams should understand:

- Which assets are valuable to the organisation.
- What information or systems need protection.
- Who might target those assets.
- What motivates potential threat actors.
- What security weaknesses could be exploited.

For example, a disgruntled employee may pose a risk because they already have legitimate access to sensitive information and may understand where important information is stored.

Understanding different perspectives and motivations can help security teams anticipate malicious activity and improve risk mitigation.

---

## 5. Compliance

**Compliance** means adhering to internal standards and policies as well as applicable external laws, regulations, and requirements.

Organisations use frameworks and controls to help meet compliance obligations and reduce security risks.

Important points:

- Compliance requirements depend on the organisation, industry, data, and jurisdictions involved.
- Frameworks and controls can help an organisation meet applicable requirements.
- Being compliant can reduce risk, but it does not guarantee that an organisation will never experience a security incident.
- Security professionals must keep up with changing requirements.

---

## 6. Important Regulations, Frameworks, Standards, and Assurance Reports

The following items are not all the same type of thing. Some are laws, some are standards or frameworks, some are programmes, and some are audit reports.

### 6.1 FERC and NERC

- **FERC:** Federal Energy Regulatory Commission.
- **NERC:** North American Electric Reliability Corporation.

They are associated with the reliability and security of the North American bulk electric system. NERC develops and enforces reliability standards under FERC oversight. Critical Infrastructure Protection (CIP) standards address cybersecurity and physical-security risks to relevant electric-sector assets.

**Remember:** FERC-NERC → electricity and power-grid reliability.

### 6.2 FedRAMP

**FedRAMP** stands for the **Federal Risk and Authorization Management Program**.

It standardises security assessment, authorisation, and continuous monitoring for cloud products and services used by US federal agencies.

**Remember:** FedRAMP → security authorisation for US federal government cloud services.

### 6.3 CIS Controls

**CIS** stands for the **Center for Internet Security**.

CIS is a nonprofit organisation that provides practical security recommendations, including the CIS Controls, to help organisations protect systems and networks against common cyber threats.

**Remember:** CIS Controls → practical safeguards for systems and networks.

### 6.4 GDPR

**GDPR** stands for the **General Data Protection Regulation**. It is a European Union data-protection regulation that gives individuals rights and protections concerning their personal data and governs the processing of personal data within its scope.

Examples of related organisational responsibilities include:

- Handling valid requests from individuals concerning their personal data.
- Being transparent about personal-data processing.
- Protecting personal information.
- Following applicable personal-data breach notification requirements.

**Important timing distinction:** Under GDPR Article 33, a controller generally must notify the relevant supervisory authority within 72 hours of becoming aware of a personal-data breach, unless the breach is unlikely to pose a risk to individuals' rights and freedoms. Article 34 separately addresses notifying affected individuals without undue delay when the breach is likely to result in a high risk.

**Remember:** GDPR → personal data and privacy in the EU.

### 6.5 PCI DSS

**PCI DSS** stands for the **Payment Card Industry Data Security Standard**.

It is a security standard for organisations that store, process, or transmit payment-card data. Its purpose is to help protect cardholder information and reduce payment-card fraud.

**Remember:** PCI DSS → payment-card information.

### 6.6 HIPAA

**HIPAA** stands for the **Health Insurance Portability and Accountability Act**. It is a US federal law that includes protections for certain health information held by covered entities and their business associates.

**PHI** means **Protected Health Information**. It includes individually identifiable information relating to a person's past, present, or future physical or mental health, healthcare, or payment for healthcare.

HIPAA includes three important rule areas:

- **Privacy Rule:** Establishes protections and permitted uses and disclosures for PHI.
- **Security Rule:** Establishes safeguards for electronic protected health information (ePHI).
- **Breach Notification Rule:** Establishes notification requirements for certain breaches of unsecured PHI.

HIPAA does not mean that every disclosure of patient information is prohibited; the law permits certain uses and disclosures under defined conditions.

**Remember:** HIPAA → protected health information in the US.

### 6.7 HITRUST

**HITRUST** stands for the **Health Information Trust Alliance**.

HITRUST provides a security and assurance framework and related assessment programmes that help organisations manage information-security and privacy risks, particularly in healthcare and other sensitive-data environments.

HITRUST is not itself a law and is not the same thing as HIPAA.

**Remember:** HITRUST → security and assurance framework often used in healthcare.

### 6.8 ISO

**ISO** stands for the **International Organization for Standardization**. It develops international standards across many industries and areas.

An important information-security example is **ISO/IEC 27001**, which specifies requirements for establishing, implementing, maintaining, and continually improving an Information Security Management System (ISMS).

**Remember:** ISO → international standards; ISO/IEC 27001 → information-security management system requirements.

### 6.9 SOC 1 and SOC 2

**SOC** stands for **System and Organization Controls**. SOC reports are independent assurance reports developed under standards issued by the American Institute of Certified Public Accountants (AICPA).

- **SOC 1:** Focuses on controls at a service organisation that are relevant to user entities' internal control over financial reporting.
- **SOC 2:** Focuses on controls related to the Trust Services Criteria: security, availability, processing integrity, confidentiality, and privacy.

SOC reports are assurance reports, not certifications.

**Remember:**
- SOC 1 → controls relevant to financial reporting.
- SOC 2 → controls relevant to security and other Trust Services Criteria.

---

## 7. Additional Regulations Mentioned for Further Research

These were suggested as additional topics to explore:

### 7.1 GLBA

**GLBA** stands for the **Gramm-Leach-Bliley Act**. It is a US federal law that includes requirements concerning the privacy and safeguarding of certain consumer financial information held by financial institutions.

### 7.2 SOX

**SOX** stands for the **Sarbanes-Oxley Act**. It is a US federal law focused on corporate accountability, financial reporting, internal controls, auditing, and transparency.

---

## 8. Quick Revision Table

| Name | Main area to associate with it |
|---|---|
| FERC-NERC | Electric power-grid reliability and security |
| FedRAMP | US federal government cloud security authorisation |
| CIS Controls | Practical safeguards for systems and networks |
| GDPR | EU personal-data protection and privacy |
| PCI DSS | Payment-card data |
| HIPAA | US protected health information |
| HITRUST | Healthcare-oriented security and assurance |
| ISO/IEC 27001 | Information Security Management System |
| SOC 1 | Controls relevant to financial reporting |
| SOC 2 | Security and other Trust Services Criteria |
| GLBA | US consumer financial information |
| SOX | US corporate financial reporting and accountability |

---

## 9. Key Takeaways So Far

1. Cybersecurity is a continuous process of identifying risks, applying safeguards, monitoring results, and improving security.
2. Security frameworks provide structure and guidance; security controls are safeguards that reduce specific risks.
3. The four core framework components are identifying goals, setting guidelines, implementing processes, and monitoring and communicating results.
4. The CIA Triad consists of Confidentiality, Integrity, and Availability.
5. Least privilege means giving users only the access they need; it should not be confused with availability.
6. NIST CSF provides guidance for managing cybersecurity risk.
7. Compliance means following applicable internal policies and external requirements.
8. Different regulations and standards protect different types of information and industries.
9. Compliance reduces risk but does not guarantee that incidents cannot occur.
10. Security professionals should continue learning because threats, technologies, and requirements change.

---

## Learning Status

**Day 06 is still in progress.** This file records the material covered so far. More sections will be added after the remaining lessons are studied.
