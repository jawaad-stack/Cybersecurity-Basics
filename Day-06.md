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


---

## 10. Protecting Personally Identifiable Information (PII)

This lesson explains why organisations must protect personal information, how privacy laws and regulations affect cybersecurity work, and what can happen when organisations fail to meet their obligations.

### 10.1 What is PII?

**PII** stands for **Personally Identifiable Information**. It is information that can identify a particular person, either directly or when combined with other information.

Examples include:

- Full name.
- Home address.
- Phone number.
- Email address.
- National identity number.
- Passport number.
- Bank account details.
- Certain medical records.

Not all personal information has the same sensitivity. A name may be less sensitive than banking information or an identity number.

### 10.2 Handle personal information deliberately

When collecting PII on behalf of another person, organisations should be deliberate about how it is handled and stored. They should understand:

- Why the information is being collected.
- What information is actually needed.
- How it will be protected.
- Who is allowed to access it.
- Where it is stored at all times.

Personal information may be stored in an internal database, a cloud service, or with a third-party service provider. If an organisation does not know where its sensitive information is stored, protecting it becomes more difficult.

### 10.3 Understand legal and regulatory obligations

Depending on the organisation's role, the type of information handled, and the relevant jurisdiction, it may need to comply with particular laws, regulations, or standards.

Examples:

- Healthcare organisations may have obligations for patient records.
- Organisations processing payment-card information may need to follow PCI DSS.
- Cloud companies handling personal information may have obligations under applicable data-protection laws.

### 10.4 Possible consequences of mishandling PII

The lesson identifies three possible consequences when an organisation fails to meet its obligations:

1. **Government regulatory attention:** A regulator may investigate the organisation's data-handling practices and whether it followed applicable requirements.
2. **Customer inquiries and loss of trust:** Consumers, customers, and business partners may ask what happened to their information, where it is stored, and who accessed it. This can affect customer relationships.
3. **Legal action:** People affected by cybersecurity incidents may take legal action if they believe their information was mishandled or their rights were violated.

These are possible consequences, not automatic outcomes of every data breach. Actual consequences depend on the circumstances and applicable law.

### 10.5 Jurisdiction and staying up to date

Privacy laws are not identical everywhere. Countries, states, and other jurisdictions may have different requirements.

A **jurisdiction** is the geographical or legal area in which a particular authority or set of laws has power.

The speaker recommends consulting relevant official government websites to stay up to date about laws, regulations, and compliance requirements.

### 10.6 Why legal counsel matters

A cybersecurity professional should be aware that privacy laws exist, but should not assume they can independently interpret every legal requirement.

**Legal counsel** means a qualified legal professional who provides legal advice. For questions about a specific law in a particular jurisdiction, an organisation should seek advice from legal counsel familiar with that jurisdiction.

A security analyst can identify where data is stored, review access controls, identify technical risks, and report potential compliance issues. Determining precise legal obligations may require a legal professional.

### 10.7 Connection to cloud security

If an organisation stores customer PII in AWS or another cloud platform, a cloud security professional should consider:

- **Data discovery:** Where is personal information stored?
- **Data classification:** How sensitive is the information?
- **Access control:** Who is authorised to access it?
- **Encryption:** Is information protected when stored and transmitted?
- **Monitoring:** Can suspicious access be detected?
- **Compliance:** Are applicable legal and regulatory requirements being addressed?

### 10.8 Key terminology

| Term | Meaning |
|---|---|
| PII | Personally Identifiable Information |
| Regulation | Rules established by an authorised regulatory body |
| Compliance | Following applicable laws, regulations, and standards |
| Jurisdiction | The geographical or legal area where laws or authorities apply |
| Legal counsel | A qualified legal professional who provides legal advice |
| Data breach | An incident involving unauthorised access, disclosure, alteration, or loss of information |

**Key takeaway:** An organisation's responsibility does not end after collecting personal information. It must understand what information it holds, where it is stored, who can access it, and what legal obligations apply.

---

## 11. Ethics in Cybersecurity

This module shifts the focus from protecting systems and information to understanding how cybersecurity professionals should behave while performing their work.

### 11.1 What are security ethics?

**Security ethics** are guidelines for making appropriate decisions as a security professional. They help professionals understand what is right and wrong when performing their duties.

Security professionals may have greater access privileges than other employees. They must respect that privilege and act ethically.

A central principle is:

> Just because you can do something technically does not mean you should do it.

Technical capability, authorisation, and ethics are different:

- **Technical capability:** What you are able to do.
- **Authorisation:** What you have permission to do.
- **Ethics:** What you should responsibly do.

### 11.2 Remain unbiased when investigating a friend

Imagine an entry-level security analyst receives a high-risk alert and discovers that data has been transferred without authorisation. The investigation identifies a friend from work as the person who made the transfer.

The analyst may feel tempted to protect the friend. However, their professional responsibility is to:

- Remain unbiased.
- Maintain security and confidentiality.
- Follow organisational policies and procedures.
- Report findings through the appropriate channels.
- Avoid hiding or manipulating evidence.

Personal relationships must not influence professional security decisions. The analyst's responsibility is to protect the organisation and handle evidence fairly.

### 11.3 Never abuse privileged access

Imagine an analyst has access to a payroll system and discovers that their permissions would technically allow them to change their own salary.

They must not do so. Access to a system does not provide legitimate authorisation to use it for personal benefit. This would be an abuse of privileged access.

### 11.4 Three ethical principles introduced in the lesson

The lesson identifies three important principles:

1. Confidentiality.
2. Privacy protections.
3. Laws.

#### A. Confidentiality

**Confidentiality** means protecting sensitive or private information and ensuring that it is not disclosed to unauthorised people.

Cybersecurity professionals may encounter:

- PII.
- Proprietary company information.
- Financial records.
- Employee information.
- Customer information.
- Business secrets.

They have an ethical duty to keep this information confidential and safe.

**Example: Giving a coworker unauthorised access**

A coworker asks for access to a computer system. Instead of following the official access-request process, an analyst directly grants access.

This is unethical because the analyst has bypassed documented access-control procedures, even if the intention was to help.

Possible consequences include:

- Reprimand or disciplinary action.
- Damage to professional reputation.
- Legal repercussions, depending on the circumstances.

**Lesson:** Never bypass official access-control procedures simply to help someone.

#### B. Privacy protections

**Privacy protection** means safeguarding personal information from unauthorised use.

Confidentiality and privacy are related but not identical:

| Confidentiality | Privacy |
|---|---|
| Focuses on preventing unauthorised disclosure of information. | Focuses on appropriate handling and use of personal information. |
| Protects sensitive information. | Protects individuals' personal information and interests. |
| Example: Not sharing a confidential password. | Example: Not sharing an employee's personal phone number without proper authorisation. |

**Example: A manager requests an employee's home phone number**

A manager sends a personal email after hours requesting a colleague's home phone number. The manager says they cannot currently access the employee database but need to contact the colleague urgently.

If company policy says employee information must remain in a secure database and must not be accessed or shared through other channels, the analyst should not bypass that procedure.

The appropriate response is to direct the manager to the approved process for obtaining the information.

A manager's higher job title does not automatically make an action authorised.

#### C. Laws

**Laws** are rules recognised by a community and enforced by a governing entity.

Cybersecurity professionals must understand and follow applicable laws when handling information and protecting systems. Unlike general ethical guidelines, laws can carry formal legal consequences when violated.

**Example: Hospital files left unattended**

A hospital employee has been trained to handle PII and SPII. The employee leaves confidential patient files unattended on a desk instead of locking them in the designated secure area. When the employee returns, the files are missing.

The employee failed to follow required security procedures. This may result in:

- A breach of organisational security policies.
- A violation of applicable compliance requirements.
- Regulatory consequences.
- Legal consequences, depending on the applicable law and circumstances.

Negligence can create serious security and legal problems even when there was no intention to cause harm.

### 11.5 PII and SPII

| Term | Full form | Meaning and examples |
|---|---|---|
| PII | Personally Identifiable Information | Information that can identify a person, such as a name, phone number, email address, or home address. |
| SPII | Sensitive Personally Identifiable Information | A course term for particularly sensitive identifying information requiring stricter handling, such as national identity numbers, financial account details, medical records, or certain biometric information. |

The exact classification and legal treatment of sensitive personal information depend on the applicable policy and jurisdiction. **SPII is not a universal legal classification**; other laws and organisations may use terms such as sensitive personal data or sensitive personal information.

### 11.6 Why continuous learning matters

Technology is constantly evolving, and attackers' tactics and techniques evolve too. Security professionals must:

- Continue learning about new technologies.
- Understand emerging security risks.
- Think critically before responding to incidents.
- Follow updated organisational policies.
- Maintain professional ethics.
- Apply appropriate processes and procedures.

**Key takeaway:** Technical skills help identify vulnerabilities; ethics helps professionals use those skills responsibly.

---

## 12. Ethical Concerns, Counterattacks, and Professional Responsibilities

This lesson explores whether an organisation that experiences a cyberattack should attack the attacker in return.

The central distinction is that **defending your organisation and retaliating against an attacker are two different things**.

### 12.1 What is a counterattack?

A **counterattack** in this context means attempting to retaliate against someone who launched a cyberattack.

Defensive activities include:

- Investigating the incident.
- Blocking malicious activity.
- Securing affected systems.
- Preserving evidence.
- Reporting the incident to appropriate authorities.

Attempting to break into the suspected attacker's computer to damage it or retrieve information is retaliation, not ordinary defence.

| Defence | Retaliation |
|---|---|
| Protect your own systems. | Attempt to attack another system. |
| Block malicious activity. | Try to damage an attacker's infrastructure. |
| Restore affected systems. | Attempt unauthorised access to another system. |
| Preserve evidence and report the incident. | Take matters into your own hands. |

Being attacked does not automatically give an organisation permission to attack another system.

### 12.2 United States perspective discussed in the reading

The reading discusses two US laws:

**A. Computer Fraud and Abuse Act (CFAA) of 1986**

The CFAA is a US federal law addressing certain computer-related offences, including various forms of unauthorised access to protected computers.

A person or organisation should not assume it has permission to access someone else's computer simply because that system is believed to belong to an attacker.

**B. Cybersecurity Information Sharing Act (CISA) of 2015**

The 2015 CISA concerns sharing cybersecurity threat information between organisations and the government. It facilitates the sharing of cyber-threat indicators and defensive information.

**Important clarification:** The 2015 Information Sharing Act is not itself a general prohibition on counterattacks. The CFAA and other applicable laws are more directly relevant to unauthorised access and retaliatory hacking.

The course reading describes counterattacks in the US as vigilantism and warns that they can lead to escalation, further damage, and international implications.

### 12.3 What is vigilantism?

A **vigilante** is someone who takes it upon themselves to enforce justice or stop a crime without the authority of law enforcement.

In cybersecurity, independently attacking someone believed to be responsible for an incident can be cyber vigilantism.

### 12.4 Why counterattacks can be dangerous

- **Wrong identification:** The apparent attack source may be an innocent person's compromised computer.
- **Escalation:** Retaliation may make the incident worse.
- **Collateral damage:** Other innocent systems or people may be affected.
- **Legal consequences:** The organisation may itself violate laws.
- **International consequences:** An incident involving a state-sponsored group may create serious diplomatic or international problems.

### 12.5 What is a hacktivist?

A **hacktivist** is a person who uses hacking to pursue a political or social goal, such as promoting social change or civil disobedience.

The word combines “hacker” and “activist”. A hacktivist's motivation is generally political or social rather than purely financial.

### 12.6 International perspective and the Tallinn Manual

The reading refers to international discussions about countermeasures and lists four conditions:

1. The response should affect only the party responsible for the original attack.
2. It should communicate that the initial attacker must stop.
3. It should not escalate the situation.
4. Its effects should be reversible.

Organisations generally avoid counterattacks because it can be difficult to establish who is responsible, whether a response is lawful, whether innocent parties could be affected, whether escalation could occur, and whether effects can be reversed.

**Important legal clarification:** The International Court of Justice (ICJ) does not give private individuals or companies general permission to hack back. International law on countermeasures primarily concerns state-to-state responsibility and has specific requirements.

The **Tallinn Manual** is an expert analysis of how international law applies to cyber operations. It is not itself binding law. The reading recommends it as an additional source: [Tallinn Manual — NATO CCDCOE](https://ccdcoe.org/research/tallinn-manual/).

**Practical lesson:** Cybersecurity professionals should focus on authorised defence, incident response, and reporting rather than retaliation.

### 12.7 Ethical principles and professional responsibilities

The reading revisits confidentiality, privacy protection, and laws.

**Confidentiality:** Only authorised users should access specific assets or data. Professionals must respect privacy and safeguard private information.

**Privacy protection:** Personal information must be protected from unauthorised use. PII and SPII can cause harm if stolen.

The reading identifies four responsibilities for security professionals:

- Secure private information.
- Identify security vulnerabilities.
- Manage organisational risks.
- Align security with business goals.

**Align security with business goals** means ensuring that security activities support the organisation's objectives. For example, an online bank needs to protect customer accounts while allowing legitimate customers to access banking services.

The reading also identifies important professional behaviours:

| Behaviour | What it means |
|---|---|
| Remain unbiased | Do not let personal relationships or interests influence investigations. |
| Work honestly and responsibly | Report findings accurately and take responsibility for actions. |
| Be transparent and just | Make fair decisions and communicate honestly through appropriate channels. |
| Rely on evidence | Base decisions on verified facts rather than assumptions. |
| Continue learning | Keep knowledge and technical skills up to date. |

### 12.8 HIPAA and patient information

**HIPAA** stands for the **Health Insurance Portability and Accountability Act**. It is a US federal law established in 1996 that includes protections for certain healthcare information.

**PHI** stands for **Protected Health Information**. It refers to individually identifiable health information held or transmitted by HIPAA-regulated covered entities and their business associates.

Examples include:

- Patient medical records.
- Medical test results.
- Treatment information.
- Health insurance information.
- Information about healthcare payments.

If a hospital experiences a cybersecurity incident exposing patient information, security professionals may help the organisation:

- Investigate the incident.
- Identify what information was affected.
- Protect remaining patient information.
- Preserve relevant evidence.
- Notify appropriate internal teams.
- Support legally required breach notifications.

**Important legal clarification:** HIPAA does not prohibit every disclosure of patient information without consent. It permits certain uses and disclosures under defined conditions. Its Breach Notification Rule establishes specific notification requirements when applicable.

### 12.9 Main takeaway

A cybersecurity professional must protect people and organisations through lawful, ethical, and evidence-based actions. Being technically capable of retaliating against an attacker does not make retaliation appropriate or authorised.

---

## 13. Scenario-Based Questions Covered

These course questions reinforce how ethical principles should guide practical decisions.

### 13.1 Ransomware incident at a hospital

**Scenario:** A security analyst logs into a work computer and sees a ransom note. Files and applications are locked, indicating a ransomware attack.

**Correct response:** Immediately contact your supervisor.

**Why:** Follow the organisation's incident-response procedures and promptly notify the supervisor or designated incident-response team.

- Initiating a counterattack is not an appropriate response and may be unlawful or escalate the incident.
- Using a self-developed, unverified decryptor may cause further damage and is not an authorised response.
- Contacting government agencies may be appropriate later through established reporting procedures, but immediate internal escalation comes first.

**Remember:** Report promptly, follow the incident-response process, and avoid unauthorised actions.

### 13.2 Unsecured patient files on a doctor's laptop

**Scenario:** While investigating a doctor's laptop performance issue, you notice unsecured patient files visible on-screen instead of being handled within the medical practice's secure software.

**Correct response:** Immediately secure the patient files.

**Why:** The first responsibility is to protect confidential patient information and prevent unauthorised access. Follow approved procedures to protect the exposed information.

- Submitting a formal complaint to Health and Human Services may be a separate reporting matter, but first follow the organisation's incident-reporting process.
- Publicly shaming the doctor is unprofessional and may expose confidential information further.
- Doing nothing leaves patient information at risk.

**Remember:** Protect confidentiality first, then report through appropriate internal channels.

### 13.3 Suspicious employee activity detected by a SIEM

**Scenario:** An entry-level analyst at a pharmaceutical company receives SIEM alerts about unusual employee activity. Account activity shows confidential files being copied to an external folder linked to an unknown destination.

**Correct response:** Follow provided procedures to address the issue.

**Why:** The activity may indicate data leakage or an insider threat. The analyst must respond according to the organisation's established procedures.

- Directly confronting the employee may interfere with an investigation or alert a potentially malicious insider.
- Telling a supervisor but taking no other action may leave required response steps incomplete.
- Reporting to company security personnel may be one part of the procedure, but the broadest correct answer is to follow the complete established procedure.

**Remember:** Do not act independently or make assumptions. Follow documented procedures, preserve evidence, and escalate through authorised channels.

---

## 14. Day 06 Progress Update

The following material has now been covered and recorded:

- Security frameworks and security controls.
- Security lifecycle and its four core framework components.
- CIA Triad: Confidentiality, Integrity, and Availability.
- Assets, threat actors, and least privilege.
- NIST and the NIST Cybersecurity Framework.
- Compliance and the distinction between laws, regulations, standards, frameworks, programmes, controls, and audit reports.
- FERC-NERC, FedRAMP, CIS Controls, GDPR, PCI DSS, HIPAA, HITRUST, ISO/IEC 27001, SOC 1, SOC 2, GLBA, and SOX.
- Protecting PII, data storage awareness, jurisdiction, legal counsel, and consequences of mishandling personal information.
- Ethics in cybersecurity: confidentiality, privacy protections, laws, privileged access, unbiased investigations, and continuous learning.
- Counterattacks, defence versus retaliation, CFAA, CISA, vigilantism, hacktivists, international considerations, and the Tallinn Manual.
- PII, SPII, PHI, and HIPAA-related responsibilities.
- Scenario-based decisions involving ransomware, exposed patient files, and suspicious employee data transfers.

**Day 06 remains in progress.** Add subsequent lessons and scenarios to this same file as the learning continues. Do not mark the day complete until the user confirms the day's learning is finished.


---

## 15. Interview: Holly, Cloud Security Architect at Google Cloud

This interview explored career development in cybersecurity and the importance of ethical decision-making.

### 15.1 Career journey and certifications

Holly described a career path that moved through several industries and roles:

- She worked while studying, including selling hosiery.
- She later entered banking and telecommunications.
- She then worked for a security vendor and developed security knowledge.
- Her technical career included database administration before moving into cybersecurity.
- She eventually became a Cloud Security Architect at Google Cloud.

**Key lesson:** A cybersecurity career does not have to begin with a cybersecurity job. Experience from other technical roles and industries can provide a route into the field.

Holly explained that certifications helped her build credibility with potential employers when she did not yet have direct cybersecurity experience.

Certifications can demonstrate structured knowledge and commitment, but they should be supported by practical experience and hands-on projects.

### 15.2 Ethics as the foundation of cybersecurity

Holly described ethics as central to cybersecurity. Unethical behaviour can begin with seemingly small shortcuts, laziness, or failure to consider consequences.

Examples she highlighted include:

- Sharing passwords.
- Disclosing private information.
- Accessing systems or records for personal reasons.
- Looking up information about friends or celebrities without a legitimate work purpose.

Having technical access does not mean that personal browsing or curiosity is authorised.

### 15.3 An ethical dilemma involving a senior manager

Holly described a difficult situation shortly after the September 11 attacks. A very senior manager asked her to query a telecommunications database containing people's text messages using keywords related to the attacks. The request was not supported by written authorisation or a court order.

Holly felt uncomfortable and asked for the request and its authority to be documented. The manager then found someone else to perform the query.

The lessons from this example are:

- A senior job title does not automatically grant authority for every action.
- Sensitive personal information must be handled according to approved legal and organisational processes.
- Requests involving private data should have a legitimate purpose and appropriate authorisation.
- Asking for documentation is a responsible professional step.
- Ethical decisions should consider the possible consequences for individuals and the organisation.

### 15.4 Questions to ask before taking an action

Before accessing or disclosing sensitive information, consider:

1. Am I authorised to do this?
2. Is there a legitimate work-related purpose?
3. Does this follow organisational policy and applicable law?
4. Could this expose someone's private information?
5. Can I explain and document the decision appropriately?

### 15.5 Career terminology

| Term | Meaning |
|---|---|
| DBA | Database Administrator; a professional who manages and maintains databases. |
| Cloud Security Architect | A professional who designs security approaches and architectures for cloud environments. |
| Authorisation | Formal permission to access information or perform an action. |
| Professional ethics | Principles guiding responsible behaviour in a profession. |

**Career takeaway:** Cybersecurity professionals protect organisations, customers, users, and the wider industry. Technical knowledge matters, but trust, responsibility, and ethical judgement are equally important.

---

## 16. Additional Scenario-Based Questions

### 16.1 Unsecured patient information in a public area

**Scenario:** An employee trained to handle PII and SPII leaves confidential patient information unlocked in a public area.

**Correct answers:**
- Laws.
- Confidentiality.
- Privacy protections.

**Why:**
- **Laws:** Leaving patient information unsecured may violate applicable legal or regulatory requirements.
- **Confidentiality:** Confidential information must not be exposed to unauthorised people.
- **Privacy protections:** Personal and sensitive information must be safeguarded against unauthorised access or disclosure.
- **Remaining unbiased** is not the issue in this scenario; it concerns fair and objective decision-making.

### 16.2 Data breach with unverified hacktivist claims

**Scenario:** A US-based utility company suffers a data breach. Several hacktivist groups claim responsibility, but there is no evidence verifying their claims.

**Correct answer:** Improve the company's defences to help prevent future attacks.

**Why:**
- Claims of responsibility should not be treated as proof without supporting evidence.
- Targeting or attacking a suspected group would be retaliation, not an appropriate defensive response.
- Retaliation can affect innocent parties, escalate the incident, and create legal consequences.
- The organisation should investigate through authorised incident-response procedures, rely on evidence, and strengthen its security controls.

**Remember:** Do not retaliate based on unverified claims. Prioritise evidence-based investigation and defensive improvement.

### 16.3 Primary purposes of security frameworks — knowledge check

**Question:** What are some primary purposes of security frameworks? Select three.

**Correct answers:**
1. Protecting PII data.
2. Managing organisational risks.
3. Aligning security with business goals.

**Incorrect option:** Safeguarding specific individuals.

**Explanation:** Frameworks provide structured guidance to protect sensitive information, identify and manage organisational risks, and ensure security activities support business objectives.

---

## 17. Section Wrap-up: Assessing and Managing Risks

The course wrap-up reviewed the key areas covered in this section:

1. **Security frameworks and controls:** How organisations develop processes and procedures to protect organisations and the people they serve.
2. **Core framework components:** Identifying security goals and establishing guidelines to achieve those goals.
3. **Risk-management concepts:** The CIA Triad and NIST Cybersecurity Framework (NIST CSF), and how they help organisations manage risk.
4. **Security ethics:** Ethical issues and professional responsibilities involving confidentiality, privacy protections, and laws.

The next course section introduces common tools and programming languages used by security analysts to help protect organisational operations.

### Final revision: important distinctions

| Concept | What it does |
|---|---|
| Security framework | Provides structure and guidance for managing security. |
| Security control | Acts as a safeguard to reduce a specific risk. |
| CIA Triad | Describes confidentiality, integrity, and availability objectives. |
| NIST CSF | Provides guidance for managing cybersecurity risk. |
| Compliance | Means adhering to applicable internal and external requirements. |
| Security ethics | Guides responsible and professional decisions. |
| Confidentiality | Protects information from unauthorised disclosure. |
| Privacy protections | Safeguard personal information from unauthorised use. |
| Laws | Establish legally enforceable obligations. |

**Section takeaway:** Frameworks guide the security programme, controls put protections into practice, compliance addresses applicable requirements, and ethics guides how security professionals make decisions.

---

## 18. Day 06 — Today's Learning Summary

Today's additional learning after the previous GitHub update covered:

- PII and SPII handling scenarios and the ethical principles of laws, confidentiality, and privacy protections.
- Responding ethically to a data breach when hacktivist groups make unverified claims.
- Holly's cybersecurity career journey and the value and limits of certifications.
- Common unethical behaviours, including password sharing, disclosing private information, and accessing systems for personal curiosity.
- A real-world ethical dilemma involving a senior manager's undocumented request to query private telecommunications data.
- The importance of authorisation, documentation, privacy, and considering consequences.
- Two additional scenario-based knowledge checks.
- The section wrap-up on frameworks, controls, CIA Triad, NIST CSF, and security ethics.
- The next course section: common security analyst tools and programming languages.

**Day 06 status: In progress.** Today's learning session has ended, but keep this file open for any further Day 06 material the user studies.
