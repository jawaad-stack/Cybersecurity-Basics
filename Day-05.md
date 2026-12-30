# Day 05 — Historical Cyberattacks, Social Engineering, Vulnerability Management & CISSP Security Domains

**Date:** 30 December 2026  
**Learning area:** Google Cybersecurity Professional Certificate — Cybersecurity Fundamentals  
**Focus:** Historical malware and cyberattacks, social engineering, threat actor motivations, vulnerability management, the eight CISSP security domains, practical domain-identification scenarios, and cloud security connections.

---

## Learning Overview

Today I studied how cybersecurity threats have developed over time and why historical incidents remain relevant to modern security work. I reviewed early malware incidents, including the Brain virus and Morris worm, and examined how the LoveLetter attack and Equifax data breach demonstrated the risks of social engineering and weaknesses in organisational security.

I also revised vulnerability management and completed all eight CISSP security domains. The domains provide a framework for understanding the different responsibilities involved in protecting an organisation, from risk management and data protection to network security, access management, security testing, security operations and secure software development.

## 1. Why the History of Cyberattacks Matters

Cybersecurity is constantly evolving, but many modern attacks are variations or developments of techniques seen in earlier incidents. Attackers may change their tools, delivery methods or targets while continuing to exploit familiar weaknesses.

Studying historical incidents helps security professionals:

- Recognise patterns that may appear in current attacks.
- Understand how malware and security threats have evolved.
- Identify weaknesses in technology and organisational processes.
- Improve prevention, detection, investigation and incident response.
- Learn from the financial, operational and reputational consequences of past incidents.

**Key principle:** Understanding previous attacks can help security analysts investigate and prepare for future variants.

## 2. Early Malware: Brain Virus and Morris Worm

### 2.1 Brain Virus (1986)

The Brain virus appeared in 1986 and is widely recognised as one of the earliest viruses affecting IBM-compatible personal computers.

Important concepts:

- It was a computer virus.
- It infected boot sectors.
- It demonstrated that malware could spread between computers through infected storage media, such as floppy disks.
- It showed that computers needed protection against malicious code, not just unauthorised physical access.

**Security lesson:** Malware can spread through everyday ways of sharing information and software. Organisations need malware prevention, detection and safe handling practices for removable media.

### 2.2 Morris Worm (1988)

The Morris worm was one of the earliest major internet security incidents. It demonstrated how malicious software could spread across interconnected systems and cause widespread disruption.

Important lessons:

- Networked computers can expose one another to security risks.
- Software weaknesses can affect many systems, not just one computer.
- Monitoring and incident response are essential.
- Software and systems should be tested and maintained carefully.
- Security incidents can require coordination between organisations and security professionals.

The incident helped demonstrate the importance of organised incident-response coordination, including the role of the Computer Emergency Response Team (CERT).

### 2.3 Virus vs. Worm

| Computer virus | Computer worm |
|---|---|
| Usually attaches itself to a host file or program. | Can spread independently between systems. |
| Commonly relies on a host file or user/program interaction to spread. | Can propagate across connected systems without attaching to a host file. |
| May infect files or boot sectors. | May consume network and system resources as it spreads. |

**Remember:** A virus typically depends on a host, while a worm is capable of spreading independently.

### 2.4 Lessons from Early Malware

- Individual computers and interconnected networks both need protection.
- Malware can exploit weaknesses in systems and user behaviour.
- Detection and response are as important as prevention.
- Security professionals should understand how older techniques can reappear in modified forms.

## 3. Modern Attacks and Their Historical Connections

The security industry changes, but attackers often adapt existing methods rather than inventing entirely new categories of attacks.

Examples of continuing patterns include:

- Malware evolving in complexity and delivery methods.
- Social engineering continuing to exploit human trust.
- Network attacks becoming more sophisticated.
- Attackers taking advantage of software vulnerabilities and organisational process failures.

Historical knowledge helps an analyst recognise similarities between an earlier incident and a new event. It does not mean every incident is identical; it provides context for investigation and risk assessment.

## 4. Social Engineering and Threat Actor Motivations

**Social engineering** is the use of deception or manipulation to influence people into revealing information, granting access or taking an action that creates a security risk.

Rather than relying only on a technical weakness, social engineering targets human behaviour. Attackers may exploit trust, curiosity, fear, urgency or a person's willingness to help.

### 4.1 LoveLetter / ILOVEYOU Attack (2000)

The LoveLetter attack, also known as the ILOVEYOU worm, emerged in 2000. It spread through deceptive email messages and exploited recipients' trust and curiosity.

What this incident demonstrated:

- Human behaviour is an important part of cybersecurity.
- Deceptive email messages and attachments can create serious risks.
- Security-awareness training matters.
- Email security controls and user awareness should work together.
- Malware can use social engineering as part of its delivery.

**Related concepts:** Social engineering, email security, malware, security awareness and incident response.

### 4.2 Threat Actor Motivations

A **threat actor** is a person or group that may carry out actions that threaten an organisation's systems, networks or information.

Threat actors can have different motivations. Examples include:

- **Financial gain:** Attempting to obtain money or valuable information.
- **Espionage:** Seeking confidential information for strategic or intelligence purposes.
- **Ideological or political goals:** Seeking to promote a cause or influence an organisation.
- **Disruption:** Attempting to interrupt services or normal operations.
- **Personal motives:** Acting because of a grievance or conflict.

Understanding motivation can help security professionals assess the nature of a threat, likely targets and possible consequences. Motivation alone does not prove who is responsible for an incident.

### 4.3 Defensive Lessons

- Be cautious with unexpected email messages, links and attachments.
- Verify unusual requests through a separate trusted communication channel.
- Do not disclose passwords or verification codes in response to unexpected requests.
- Report suspicious messages through the organisation's approved process.
- Combine user awareness with technical email and endpoint protections.

## 5. Equifax Data Breach (2017) and Vulnerability Management

The Equifax breach was a major data-security incident involving the exposure of sensitive personal information. It highlighted the consequences that can follow when software vulnerabilities are not properly managed.

### 5.1 Lessons from the Equifax Breach

- Organisations must identify and maintain an inventory of their systems and software.
- Known software vulnerabilities need to be assessed and addressed.
- Security updates and patches must be managed properly.
- Sensitive personal information requires strong protection.
- Security monitoring and incident response are essential.
- A weakness in one system can have consequences for many people.
- Breaches can create financial, operational and reputational costs.

**Related concepts:** Vulnerability management, data protection, security assessment, incident response and risk management.

### 5.2 What Is a Vulnerability?

A **vulnerability** is a weakness in software, hardware, configuration or a process that could be exploited and cause harm.

Examples include:

- Software that has not received an important security update.
- Incorrectly configured systems.
- Unnecessary services or exposed resources.
- Weak access controls.
- Poorly designed organisational processes.

### 5.3 Threat, Vulnerability, Exploit and Risk

| Term | Meaning |
|---|---|
| Threat | Something capable of causing harm. |
| Vulnerability | A weakness that may be exploited. |
| Exploit | A method or code that takes advantage of a vulnerability. |
| Risk | The possibility and potential impact of harm when a threat can take advantage of a vulnerability. |
| Patch | A software update that fixes an issue, often including a security weakness. |
| Mitigation | A measure that reduces the likelihood or impact of a risk. |

### 5.4 Vulnerability Management Process

Vulnerability management is an ongoing process, not a one-time activity.

1. **Identify assets:** Know which systems, devices, applications and services the organisation owns or uses.
2. **Discover vulnerabilities:** Use approved assessments, security advisories and configuration reviews to identify weaknesses.
3. **Assess and prioritise:** Consider severity, exploitability, exposure, business importance and the sensitivity of affected information.
4. **Remediate:** Apply patches, update software or correct insecure configurations.
5. **Mitigate when necessary:** If an immediate permanent fix is not possible, reduce exposure with suitable temporary controls.
6. **Verify:** Confirm that the weakness has been addressed.
7. **Document and monitor:** Record findings, decisions and remediation status, and continue checking for new vulnerabilities.

### 5.5 Why Patching Matters

A **patch** is an update that fixes a software issue. Security patches are important because attackers may take advantage of publicly known weaknesses in systems that remain unpatched.

Organisations should:

- Keep an accurate inventory of systems and software.
- Track relevant security updates.
- Prioritise patches according to risk and business impact.
- Test updates appropriately before broad deployment.
- Verify that updates were successfully applied.

If an immediate patch is not possible, temporary mitigation may reduce exposure. However, mitigation should not be confused with permanently fixing the underlying vulnerability.

## 6. CISSP and the Eight Security Domains

**CISSP** stands for Certified Information Systems Security Professional. It is a professional cybersecurity certification offered by ISC2.

The CISSP Common Body of Knowledge groups information-security responsibilities into eight domains. These domains help organise the broad areas of work carried out by security professionals.

### Domain 1 — Security and Risk Management

**Main purpose:** Establish and manage the organisational foundation for information security.

Key areas:

- Security goals, policies and objectives.
- Governance and organisational security responsibilities.
- Risk identification, assessment and treatment.
- Legal, regulatory and contractual compliance.
- Professional ethics.
- Business continuity and disaster recovery planning.

**Example:** An organisation establishes security policies, identifies risks to its services and defines how it will maintain essential operations during a disruption.

**Cloud security connection:** Cloud governance, compliance, risk assessments, shared-responsibility decisions and organisational security policies.

**Remember:** Domain 1 is about managing security at the organisational and risk-management level.

### Domain 2 — Asset Security

**Main purpose:** Protect information and other valuable assets throughout their lifecycle.

Key areas:

- Identifying and assigning ownership of assets.
- Data classification according to sensitivity and value.
- Appropriate handling, storage and transmission of information.
- Data retention and secure disposal.
- Protecting information according to its classification.

**Example:** An organisation classifies customer records as sensitive, limits their access and applies suitable handling, retention and disposal requirements.

**Cloud security connection:** Protecting data stored in Amazon S3, applying access restrictions and encryption, and managing retention and deletion policies.

**Remember:** Domain 2 focuses on the information or asset being protected and how it should be handled.

### Domain 3 — Security Architecture and Engineering

**Main purpose:** Design and build systems with security incorporated into their architecture.

Key areas:

- Secure system design.
- Security architecture and engineering principles.
- Security controls and their implementation.
- Firewalls and other technical safeguards.
- Encryption and protection mechanisms.
- Secure configurations and layered protection.

**Example:** An organisation designs an application using network restrictions, encryption, secure configurations and multiple layers of security rather than relying on one control.

**Cloud security connection:** Secure cloud architecture, network security groups, encryption services, hardened workloads and defence-in-depth design.

**Remember:** Domain 3 is concerned with designing and engineering secure systems and implementing technical controls.

### Domain 4 — Communication and Network Security

**Main purpose:** Protect networks, communication channels and information while it is transmitted.

Key areas:

- Network architecture and infrastructure protection.
- Network segmentation.
- Secure communication.
- Virtual private networks (VPNs).
- Wireless network security.
- Network monitoring.
- Intrusion Detection Systems (IDS) and Intrusion Prevention Systems (IPS).

**Important terms:**

- **Network segmentation:** Dividing a network into separate sections to control communication and limit the spread of security incidents.
- **VPN:** A virtual private network that provides a protected communication channel over another network.
- **IDS:** An Intrusion Detection System that detects and alerts on potentially suspicious activity.
- **IPS:** An Intrusion Prevention System that can take action to block or prevent detected activity.

**Example:** A company separates its guest Wi-Fi network from its internal business network to reduce unnecessary access to corporate resources.

**Cloud security connection:** AWS VPC, subnets, route tables, security groups, network access control lists, VPN connectivity and network monitoring.

**Remember:** Domain 4 focuses on protecting network infrastructure and communications.

### Domain 5 — Identity and Access Management (IAM)

**Main purpose:** Ensure that the right identities receive appropriate access to the right resources.

Key areas:

- Identification of users and systems.
- Authentication to verify an identity.
- Authorisation to determine permitted actions.
- Access control and permission management.
- Least privilege.
- Reviewing and managing access.

**Important distinction:**

- **Identification:** A user claims an identity.
- **Authentication:** The system verifies that identity.
- **Authorisation:** The system determines what the verified identity is allowed to access or do.

**Example:** An employee must be authenticated and have the appropriate role and permissions before accessing payroll information.

**Cloud security connection:** AWS IAM users, roles, policies, permissions and multi-factor authentication.

**Remember:** Domain 5 manages identities and access. It answers: who can access what, and what are they allowed to do?

### Domain 6 — Security Assessment and Testing

**Main purpose:** Evaluate and audit whether security controls are working effectively.

Key areas:

- Security audits.
- Security assessments.
- Testing security controls.
- Collecting and analysing assessment evidence.
- Identifying weaknesses and reporting findings.
- Reviewing whether permissions and controls meet requirements.

**Example from the course question:** A supervisor asks for an audit of user permissions for payroll data to ensure unauthorised employees do not have access. The correct domain is **Domain 6 — Security Assessment and Testing** because the main activity is auditing and evaluating access controls.

Although payroll information is an organisational asset, the question asks about an audit. The activity being performed determines the best domain.

**Cloud security connection:** Cloud configuration reviews, permission audits, security-control assessments and authorised vulnerability assessments.

**Remember:** Domain 6 evaluates whether security controls are effective.

### Domain 7 — Security Operations

**Main purpose:** Carry out the day-to-day activities needed to monitor, investigate, respond to and maintain security.

Key areas:

- Security monitoring.
- Investigating alerts and suspicious activity.
- Incident response.
- Threat detection and prevention.
- Following security policies and procedures.
- Recording and communicating incident findings.

**Example from the course question:** An analyst investigates an alert about an unknown device connected to the company's internal network. After the investigation, the analyst follows company procedures and implements preventive measures. The correct domain is **Domain 7 — Security Operations**.

The main activities are investigating an alert and applying preventive measures as part of security operations.

**Cloud security connection:** Monitoring cloud activity, reviewing logs, investigating alerts, and using services such as AWS CloudTrail and GuardDuty.

**Remember:** When a scenario involves monitoring, alerts, investigations or incident response, consider Domain 7.

### Domain 8 — Software Development Security

**Main purpose:** Integrate security into the software development lifecycle.

Key areas:

- Secure software design and development.
- Security requirements.
- Secure coding practices.
- Code review.
- Application security testing.
- Managing software vulnerabilities and dependencies.
- Maintaining security throughout the software lifecycle.

**Example:** A development team reviews code, tests an application for security weaknesses and checks third-party dependencies before releasing software.

**Cloud security connection:** Secure application deployment, protecting development pipelines and secrets, dependency management and DevSecOps.

**Remember:** Domain 8 focuses on building and maintaining secure software.

## 7. How the Eight Domains Work Together

Consider an organisation that wants to protect a customer database. Protecting that one database requires several security responsibilities:

| CISSP domain | Role in protecting the database |
|---|---|
| 1. Security and Risk Management | Establishes policies and evaluates risks. |
| 2. Asset Security | Classifies and protects customer information. |
| 3. Security Architecture and Engineering | Designs secure database infrastructure. |
| 4. Communication and Network Security | Protects network communication. |
| 5. Identity and Access Management | Controls who can access the database. |
| 6. Security Assessment and Testing | Audits permissions and evaluates security controls. |
| 7. Security Operations | Monitors alerts and investigates incidents. |
| 8. Software Development Security | Ensures the database application is developed securely. |

The domains are connected. A real security activity may involve more than one domain, but a scenario question usually asks for the domain most closely related to the main activity described.

## 8. Practical Domain Recognition — Course Knowledge Check

These examples capture the domain-identification questions reviewed during the lesson.

| Scenario or activity | Correct domain | Reason |
|---|---|---|
| Defining security goals, policies and compliance requirements | Domain 1 — Security and Risk Management | Organisational governance and risk. |
| Classifying sensitive information and managing its lifecycle | Domain 2 — Asset Security | Protecting and handling assets. |
| Designing secure systems and configuring a firewall | Domain 3 — Security Architecture and Engineering | Engineering and implementing security controls. |
| Protecting network communications and wireless infrastructure | Domain 4 — Communication and Network Security | Network and communication protection. |
| Verifying employee identities and managing permissions | Domain 5 — Identity and Access Management | Identity, authentication and authorisation. |
| Auditing user permissions for payroll data | Domain 6 — Security Assessment and Testing | Evaluating whether access controls are working correctly. |
| Investigating an unknown device alert and implementing preventive measures | Domain 7 — Security Operations | Monitoring, investigation and prevention as operational activities. |
| Integrating security into application development | Domain 8 — Software Development Security | Secure software lifecycle. |

### Important Exam Distinctions

- **Domain 2 vs Domain 6:** Protecting and classifying payroll information relates to Asset Security. Auditing who has permission to access it relates to Security Assessment and Testing.
- **Domain 5 vs Domain 6:** Managing a user's access is IAM. Auditing whether the access permissions are appropriate is Security Assessment and Testing.
- **Domain 3 vs Domain 7:** Designing or implementing a security control is Architecture and Engineering. Monitoring an alert and investigating an incident is Security Operations.
- **Domain 4 vs Domain 7:** Protecting network communication is Communication and Network Security. Investigating a suspicious network alert is Security Operations.
- **Domain 8 vs Domain 3:** Secure software development is Domain 8. Secure system architecture and engineering is Domain 3.

**Exam technique:** Identify the main verb in the scenario — manage, classify, design, protect, authenticate, audit, investigate or develop — then connect it to the relevant domain.

## 9. Connecting the Eight Domains to Cloud Security

The eight domains are useful foundations for a future cloud-security role.

| Security domain | Cloud security application |
|---|---|
| Security and Risk Management | Cloud governance, risk management and compliance. |
| Asset Security | Protecting cloud storage and classifying data. |
| Security Architecture and Engineering | Designing secure cloud infrastructure. |
| Communication and Network Security | Cloud networks, firewalls, VPNs and segmentation. |
| Identity and Access Management | Cloud identities, roles, authentication and permissions. |
| Security Assessment and Testing | Cloud security audits and vulnerability assessments. |
| Security Operations | Monitoring cloud logs and investigating alerts. |
| Software Development Security | Secure application development and DevSecOps. |

### AWS Examples

- **AWS IAM:** Helps manage identities and permissions.
- **Amazon VPC:** Provides a virtual network environment for organising and controlling network access.
- **AWS CloudTrail:** Records account activity and API events, supporting auditing and investigations.
- **Amazon GuardDuty:** Helps detect potentially suspicious activity and threats in an AWS environment.
- **Amazon S3:** Provides object storage with configurable access and data-protection controls.

These services are examples of how foundational security concepts translate into cloud environments. Using cloud services does not remove the need to understand security responsibilities, configure controls correctly and monitor systems.

## 10. Final Knowledge Check

The following questions capture the revision concepts from this section:

1. Which early malware incident demonstrated how malicious software could spread across interconnected internet systems?  
   **Answer:** Morris worm.

2. Which incident demonstrated the importance of human awareness and email security?  
   **Answer:** LoveLetter / ILOVEYOU attack.

3. An organisation wants to evaluate whether its security controls are working correctly. Which CISSP domain is most relevant?  
   **Answer:** Domain 6 — Security Assessment and Testing.

4. Which domain manages authentication and user permissions?  
   **Answer:** Domain 5 — Identity and Access Management.

5. Why is studying historical cyberattacks useful for security analysts?  
   **Answer:** Historical attacks help analysts identify patterns and understand how threats evolve.

6. A supervisor asks you to audit user permissions for payroll data. Which domain is this?  
   **Answer:** Domain 6 — Security Assessment and Testing.

7. You investigate an alert about an unknown device connected to an internal network and implement preventive measures according to company policy. Which domain is this?  
   **Answer:** Domain 7 — Security Operations.

## 11. Key Takeaways

- Cybersecurity has a history, and understanding early malware helps explain modern threats.
- The Brain virus and Morris worm demonstrated different ways malicious software could spread.
- A virus usually attaches to a host, while a worm can spread independently.
- Modern attacks often adapt older techniques and exploit familiar weaknesses.
- The LoveLetter attack demonstrated how social engineering and malware can work together.
- The Equifax breach highlighted the consequences of software vulnerabilities and poor vulnerability management.
- Human awareness is an important part of organisational security.
- Vulnerability management involves identifying, assessing, prioritising, remediating, verifying and monitoring weaknesses.
- Patching helps address known software vulnerabilities.
- The eight CISSP domains organise the responsibilities of cybersecurity professionals.
- Security Assessment and Testing evaluates controls; Security Operations monitors, investigates and responds.
- Cloud security applies the same foundational principles to identities, data, networks, infrastructure, operations and software.

## Reflection

Today's learning connected the history of cyberattacks with the responsibilities of modern cybersecurity professionals. Early malware incidents showed how threats can spread through computers and networks. LoveLetter demonstrated the role of human behaviour, while Equifax showed the consequences of weaknesses in vulnerability management and data protection.

Completing all eight CISSP security domains helped me understand that cybersecurity is multidisciplinary. It is not only about configuring technical tools; it also involves managing risk, protecting assets, designing secure systems, securing communications, controlling access, testing safeguards, operating security processes and developing secure software.

These foundations are directly relevant to my continued learning in cybersecurity and my longer-term interest in cloud security.

**Core principle:** Understand the threat, identify the vulnerability, protect the asset, apply the appropriate security controls and verify that those controls are working.


## 12. Different Types of Hackers and Threat Actors

A **hacker** is someone who uses technical knowledge to understand, test, modify or gain access to computer systems. The word does not automatically mean a criminal. Hackers are often classified by their authorisation, intentions and activities.

A **threat actor** is a person or group that poses or may pose a cybersecurity threat. Some hacker categories describe how someone operates, while threat-actor categories often describe their role, capability or motivation. These classifications can overlap.

### 12.1 Hacker Types Based on Authorisation and Intent

- **White-hat hackers (ethical hackers):** Work with permission to assess systems, identify vulnerabilities and help organisations improve security. They follow an agreed scope and report findings responsibly.
- **Black-hat hackers:** Access or use systems without permission for harmful or illegal purposes, such as stealing information, disrupting services or committing fraud.
- **Grey-hat hackers:** May access or test systems without permission, but do not necessarily act with the same malicious intent as black-hat hackers. Lack of authorisation still makes such activity inappropriate and potentially unlawful.

### 12.2 Categories Based on Permission or Role

- **Authorised hackers / security researchers:** Have explicit permission to test systems, usually within a defined scope, such as an approved penetration test or bug-bounty programme.
- **Semi-authorised or conditionally authorised researchers:** May have limited permission under specific programme rules or disclosure arrangements. Permission applies only within the stated scope; it must not be assumed to cover other systems or activities.
- **Unauthorised hackers:** Access, test or interfere with systems without the owner's permission. Good intentions do not automatically make unauthorised access acceptable.

### 12.3 Other Common Hacker and Threat-Actor Categories

- **Script kiddies:** People with limited technical understanding who rely on tools, scripts or techniques developed by others. Their skill level may be limited, but their actions can still cause disruption.
- **Cybercriminals:** Individuals or organised groups who use technology for criminal gain, often involving fraud, theft, extortion or sale of stolen information.
- **Hacktivists:** Individuals or groups whose cyber activities are motivated by political, social or ideological causes. Their actions may include unauthorised disruption or disclosure of information.
- **Insider threats:** Risks originating from people who have legitimate access to an organisation's systems or information. An insider threat may be malicious, negligent or caused by an account being compromised.
- **Advanced Persistent Threat (APT) groups:** Capable threat actors that conduct targeted, sophisticated and persistent campaigns. They may seek espionage, intellectual property or strategic access. Some are associated with nation-state interests, but the term describes a style and level of threat activity rather than proving who sponsored a campaign.
- **Hackers-for-hire:** Individuals or groups paid by another party to conduct cyber activities. The legality and ethics depend on authorisation, scope and the nature of the work.
- **Vigilantes:** Individuals or groups who take cyber actions because they believe they are enforcing justice or responding to wrongdoing. Their personal justification does not grant legal authorisation.

### 12.4 Important Differences

| Category | What the label mainly describes |
|---|---|
| White-hat, black-hat, grey-hat | Ethical approach, intent and relationship to authorisation |
| Authorised, semi-authorised, unauthorised | Whether and how permission has been granted |
| Script kiddie | Skill level and reliance on pre-built tools |
| Cybercriminal | Criminal motivation or activity |
| Hacktivist | Political, social or ideological motivation |
| Insider threat | Relationship to the organisation and access |
| APT | Capability, targeting and persistent campaign behaviour |
| Hacker-for-hire | Working on behalf of a paying client |
| Vigilante | Self-appointed enforcement motivation |

These labels are not mutually exclusive. For example, a hacktivist may also be an unauthorised actor, and an insider threat may involve a person who is negligent rather than deliberately malicious. An APT is a description of a threat campaign or group, not simply another name for a black-hat hacker.

### 12.5 Security Analyst Perspective

When investigating a potential threat, an analyst should avoid assigning a label based only on an alert or an assumption about motivation. Instead, analysts should examine authorised evidence and assess:

- What activity occurred and which systems or data were affected?
- Was the activity authorised and within an approved scope?
- What access did the account or person have?
- What evidence indicates malicious, negligent or compromised activity?
- What was the apparent objective, and how confident is that assessment?
- What containment, reporting and response procedures apply?

**Key lesson:** Classifying a threat actor helps structure risk assessment, but conclusions must be evidence-based. Authorisation, behaviour, capability and motivation are separate factors.
