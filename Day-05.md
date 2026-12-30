# Day 05 — Cybersecurity Threats, Vulnerabilities & CISSP Security Domains

**Date:** 2026-12-30  
**Learning area:** Cybersecurity Fundamentals  
**Focus:** Historical cyberattacks, social engineering, vulnerability management, and all eight CISSP Security Domains

## Learning Overview

Today I explored how cybersecurity attacks have evolved, why historical incidents still matter, how social engineering targets people, and how organisations manage vulnerabilities. I completed all eight CISSP security domains, reviewed their responsibilities through practical scenarios, and connected the framework to cloud security.

## 1. Why Historical Cyberattacks Matter

Cybersecurity is constantly evolving, but many modern attacks build on older techniques. Studying earlier incidents helps security professionals recognise recurring patterns, understand how weaknesses are exploited, and improve prevention, detection and response.

### Brain Virus (1986)

- The Brain virus is widely recognised as one of the earliest PC viruses.
- It demonstrated how malicious code could spread through infected floppy disks and affect other computers.
- It helped draw attention to the need for malware awareness and antivirus protection.

### Morris Worm (1988)

- The Morris worm was an early, significant internet worm.
- Unlike a virus that typically attaches to a host file, a worm can spread independently across connected systems.
- The incident exposed how rapidly a self-propagating program could affect networked computers.
- It helped motivate stronger coordination in incident response, including the development of the Computer Emergency Response Team (CERT) at Carnegie Mellon University.

### LoveLetter / ILOVEYOU (2000)

- The LoveLetter incident spread through email and relied on recipients opening a seemingly attractive attachment.
- It demonstrated how attackers can combine malicious code with social engineering.
- It highlighted the importance of user awareness, email security, safe attachment handling and timely incident response.

### Equifax Data Breach (2017)

- The Equifax breach demonstrated the serious consequences of failing to address a known software vulnerability.
- It exposed sensitive personal information and showed how weaknesses in an organisation's systems can affect large numbers of people.
- Key lessons include maintaining an accurate asset inventory, applying security updates promptly, monitoring systems, and having effective vulnerability-management processes.

### Lessons from Historical Incidents

- Old attack techniques can reappear in modified forms.
- Human behaviour can be as important as technical weaknesses.
- Known vulnerabilities need to be identified, prioritised and remediated.
- Organisations need monitoring, incident-response plans and clear communication.
- Security is an ongoing process, not a one-time installation of protective software.

## 2. Social Engineering

**Social engineering** is the use of manipulation or deception to persuade people to reveal information, grant access or perform an action that creates a security risk.

Instead of directly defeating a technical control, an attacker may try to exploit trust, urgency, fear, curiosity or a person's willingness to help.

### Common Forms

- **Phishing:** Deceptive messages designed to trick people into revealing information or taking an unsafe action.
- **Spear phishing:** Phishing tailored to a particular person or organisation.
- **Whaling:** Targeted social engineering aimed at senior or high-value individuals.
- **Smishing:** Phishing delivered through SMS or text messages.
- **Vishing:** Social engineering conducted through voice calls.
- **Business Email Compromise (BEC):** Fraud that abuses or impersonates business email accounts and trusted business relationships.

### Warning Signs

- Unexpected requests for passwords, verification codes or sensitive information.
- Messages that create unusual urgency or pressure.
- Unexpected attachments or links.
- Sender addresses or domains that do not match the claimed organisation.
- Requests to bypass normal approval or payment procedures.
- A message that seems unusual for the person or organisation supposedly sending it.

### Defensive Practices

- Verify unusual requests using a separate, trusted communication channel.
- Do not share passwords or one-time verification codes.
- Check sender details and unexpected links carefully.
- Report suspicious messages through the organisation's approved process.
- Use multi-factor authentication and email security controls.
- Provide regular security-awareness training.

**Analyst perspective:** When investigating a suspected phishing incident, preserve the relevant message and report details, identify affected accounts or devices, review available security logs, and follow the organisation's incident-response procedure.

## 3. Vulnerability Management

A **vulnerability** is a weakness in software, hardware, configuration or a process that could be exploited and affect the confidentiality, integrity or availability of systems and information.

**Vulnerability management** is the continuous process of identifying, assessing, prioritising, addressing and verifying vulnerabilities.

### Main Stages

1. **Identify assets:** Maintain an inventory of devices, applications, services and systems.
2. **Discover vulnerabilities:** Use approved vulnerability assessments, security advisories, configuration reviews and other sources.
3. **Assess risk:** Consider severity, exploitability, exposure, business importance and the sensitivity of affected data.
4. **Prioritise remediation:** Address the most significant risks first rather than treating every finding as equally urgent.
5. **Remediate or mitigate:** Apply patches, correct configurations, upgrade software, restrict exposure or use compensating controls.
6. **Verify:** Confirm that the weakness has been addressed and that the fix has not introduced new problems.
7. **Document and monitor:** Record decisions, exceptions, owners and deadlines, and continue monitoring for new vulnerabilities.

### Patching

A **patch** is an update intended to fix a software issue, including a security vulnerability.

Patching matters because attackers may exploit publicly known weaknesses in systems that have not been updated. Organisations should test and deploy updates according to risk and operational requirements.

If immediate patching is not possible, temporary mitigations may include limiting access, isolating affected systems, disabling an exposed feature or increasing monitoring. These measures reduce exposure but do not replace a permanent fix.

### Important Terms

- **Threat:** Something capable of causing harm.
- **Vulnerability:** A weakness that may be exploited.
- **Exploit:** A method or code that takes advantage of a vulnerability.
- **Risk:** The possibility and impact of harm when a threat acts on a vulnerability.
- **Patch:** An update that fixes a software issue.
- **Mitigation:** A measure that reduces risk or impact.

## 4. The CISSP Security Domains

The CISSP Common Body of Knowledge organises information-security work into eight domains. I completed all eight domains and reviewed how each contributes to protecting an organisation.

### Domain 1 — Security and Risk Management

This domain establishes the organisational foundation for security. It includes:

- Security goals, policies and governance.
- Risk identification, assessment and treatment.
- Legal, regulatory and contractual compliance.
- Professional ethics and security responsibilities.
- Business continuity and disaster recovery planning.

**Example:** A healthcare organisation defines policies for protecting patient records, assesses risks to its services, and establishes procedures to maintain essential operations during a disruption.

**Analyst perspective:** Understand the organisation's policies and risk priorities, document findings clearly, and escalate risks through the correct process.

**Cloud connection:** Cloud governance, shared-responsibility decisions, risk assessments, compliance requirements and organisational security policies.

### Domain 2 — Asset Security

This domain concerns identifying, classifying, handling and protecting information and other valuable assets throughout their lifecycle.

Key concepts:

- **Asset ownership:** Assigning responsibility for an asset and its protection.
- **Data classification:** Categorising information according to sensitivity and business value.
- **Data handling:** Applying appropriate rules for storing, accessing, transmitting and sharing information.
- **Data lifecycle:** Managing information from creation and use through storage, retention and secure disposal.
- **Data protection:** Using appropriate safeguards based on the asset's classification and risk.

**Example:** A university may classify student records as sensitive, restrict access to authorised staff, protect stored and transmitted records, and dispose of records according to retention requirements.

**Analyst perspective:** Identify what information is affected by an incident, determine its sensitivity and ownership, and ensure that handling follows policy.

**Cloud connection:** Protecting objects in Amazon S3, applying suitable access permissions and encryption, classifying stored information, and enforcing retention and deletion policies.

### Domain 3 — Security Architecture and Engineering

This domain focuses on designing, building and maintaining systems with security incorporated into their architecture.

Key concepts:

- **Security by design:** Considering security from the beginning rather than adding it only after a system is built.
- **Defence in depth:** Using multiple layers of protection so that one failed control does not expose the entire system.
- **Firewalls:** Enforcing rules about permitted and blocked network traffic.
- **Encryption:** Protecting information by making it unreadable to unauthorised parties without the appropriate key.
- **Secure configuration:** Reducing unnecessary services, permissions and exposure.
- **Security controls:** Combining technical and architectural safeguards to reduce risk.

**Example:** An organisation protects an application using network restrictions, authentication, encryption, secure configuration and monitoring rather than relying on a single firewall.

**Analyst perspective:** Understand how controls are intended to work together, review configurations and help identify gaps in the system's security design.

**Cloud connection:** Secure cloud architecture, network security groups, encryption services, hardened virtual machines and layered controls around cloud workloads.

### Domain 4 — Communication and Network Security

This domain focuses on protecting networks, communication channels and the information transmitted through them.

Key concepts:

- **Network segmentation:** Dividing a network into separate sections to limit unnecessary communication and reduce the spread of incidents.
- **VPN:** A virtual private network that creates a protected communication channel over another network.
- **Wireless security:** Protecting Wi-Fi networks through appropriate authentication, encryption and configuration.
- **Network monitoring:** Observing network activity to identify suspicious or abnormal behaviour.
- **IDS:** An intrusion detection system that identifies and alerts on potentially malicious activity.
- **IPS:** An intrusion prevention system that can take action to block or prevent detected activity.
- **Secure communication:** Protecting data as it travels between systems.

**Example:** A company separates guest Wi-Fi from internal business systems so that visitors do not have direct access to sensitive corporate resources.

**Analyst perspective:** Investigate unusual network traffic, review relevant alerts and logs, and understand whether communication paths expose sensitive systems.

**Cloud connection:** Amazon VPC, subnets, route tables, security groups, network access control lists, VPN connectivity and cloud network monitoring.

## 5. Domain 5 — Identity and Access Management (IAM)

This domain focuses on ensuring that the right individuals and systems receive the appropriate access to resources, for the right reasons and for an appropriate period.

Key concepts:

- **Identification:** A user or system claims an identity.
- **Authentication:** The identity is verified, for example with a password or multi-factor authentication.
- **Authorisation:** The system determines what an authenticated identity is allowed to do.
- **Least privilege:** Grant only the permissions needed to perform a task.
- **Access review:** Regularly check whether permissions remain appropriate.

**Example:** Before an employee can access payroll records, the organisation verifies their identity and checks that their role is authorised to access the information.

**Analyst perspective:** Review access alerts and permission assignments, investigate unusual sign-ins, and identify excessive or inappropriate privileges.

**Cloud connection:** AWS IAM users, roles, policies, permission boundaries and multi-factor authentication.

## 6. Domain 6 — Security Assessment and Testing

This domain evaluates whether security controls are correctly designed, implemented and operating effectively. It includes assessments, audits and testing.

Key concepts:

- **Security audit:** Reviews systems, processes or permissions against requirements and policies.
- **Security assessment:** Identifies weaknesses and evaluates the effectiveness of controls.
- **Testing:** Checks whether safeguards work as intended.
- **Evidence and reporting:** Records findings clearly so that issues can be prioritised and addressed.

**Example:** A supervisor asks an auditor to review user permissions for payroll data and determine whether unauthorised employees have access. The main activity is auditing controls, so this is Domain 6, even though the payroll information itself is an asset.

**Analyst perspective:** Collect reliable evidence, document findings, distinguish confirmed issues from assumptions and communicate remediation recommendations.

**Cloud connection:** Reviewing cloud configurations and permissions, assessing security controls, and conducting authorised vulnerability assessments and compliance audits.

## 7. Domain 7 — Security Operations

This domain covers the ongoing activities required to operate and maintain an organisation's security, including monitoring, investigating alerts, responding to incidents and applying preventive measures.

Key concepts:

- **Monitoring:** Observing systems, networks and security events for unusual activity.
- **Alert investigation:** Examining an alert to determine whether it represents a real security issue.
- **Incident response:** Following defined procedures to handle and recover from security incidents.
- **Preventive measures:** Applying appropriate controls to reduce the chance of similar incidents.
- **Documentation:** Recording actions, evidence and outcomes.

**Example:** An analyst investigates an alert about an unknown device connected to the internal network and then follows company policies to implement preventive measures. This is Domain 7 because the main work is operational investigation and response.

**Analyst perspective:** Validate alerts, correlate relevant logs, follow escalation procedures, preserve evidence and document the investigation.

**Cloud connection:** Monitoring cloud activity and logs, investigating alerts, and using services such as AWS CloudTrail and GuardDuty as part of a broader security-operations process.

## 8. Domain 8 — Software Development Security

This domain focuses on integrating security into the software development lifecycle so that applications are designed, built, tested and maintained securely.

Key concepts:

- **Secure development practices:** Consider security requirements throughout development.
- **Code review:** Examine code for defects and security weaknesses.
- **Security testing:** Test applications for vulnerabilities before and after release.
- **Dependency management:** Keep third-party libraries and components under review and updated.
- **Secure maintenance:** Address reported vulnerabilities and update applications over time.

**Example:** A development team reviews code, checks third-party dependencies and performs security testing before releasing an application.

**Analyst perspective:** Work with developers to communicate security findings, understand application risks and support remediation throughout the development lifecycle.

**Cloud connection:** Secure application deployment, protecting development pipelines and secrets, scanning dependencies, and applying DevSecOps practices.

## 9. Understanding the Eight Domains Together

The eight CISSP domains are:

1. Security and Risk Management
2. Asset Security
3. Security Architecture and Engineering
4. Communication and Network Security
5. Identity and Access Management
6. Security Assessment and Testing
7. Security Operations
8. Software Development Security

A real security task can involve several domains. For example, protecting a sensitive cloud application may require risk decisions (Domain 1), data classification (Domain 2), secure architecture (Domain 3), network protection (Domain 4), access management (Domain 5), testing (Domain 6), monitoring and incident response (Domain 7), and secure coding practices (Domain 8).

## 10. Practical Domain Recognition

- Defining security goals, policies and compliance requirements: **Domain 1**.
- Classifying sensitive information and deciding how it should be handled: **Domain 2**.
- Designing secure systems or configuring a firewall as an engineering control: **Domain 3**.
- Protecting network communications and wireless infrastructure: **Domain 4**.
- Validating employee identities and managing permissions: **Domain 5**.
- Conducting security audits and assessing controls: **Domain 6**.
- Investigating an unknown-device alert and responding to an incident: **Domain 7**.
- Integrating security into the software development lifecycle: **Domain 8**.

For scenario-based questions, focus on the main activity: managing risk, protecting assets, engineering controls, securing communications, managing identities, testing controls, operating security or developing secure software.

## 11. Cloud Security Connections

The concepts studied today map directly to cloud security responsibilities:

- **IAM:** Controls who can access cloud resources and what actions they can perform.
- **VPC:** Provides an isolated cloud network environment where network access can be structured and restricted.
- **CloudTrail:** Records account activity and API events in AWS, supporting auditing and investigations.
- **GuardDuty:** Helps detect potentially suspicious activity and threats in an AWS environment.
- **S3:** Stores objects and data; access permissions, encryption, logging and data-protection settings are important.
- **Patching:** Cloud-hosted operating systems and applications still require vulnerability assessment and timely updates. Using cloud services does not automatically remove the customer's security responsibilities.

## 12. Key Takeaways

- Historical incidents such as Brain, Morris worm, LoveLetter and Equifax show how malware, human manipulation and unpatched weaknesses can affect organisations.
- Understanding previous attacks helps analysts recognise patterns and strengthen defensive measures.
- Social engineering targets people and trusted processes, so verification and awareness are important security controls.
- Vulnerability management is continuous: identify, assess, prioritise, remediate, verify and monitor.
- Patching reduces exposure to known software weaknesses, while temporary mitigations can help when an immediate fix is not possible.
- All eight CISSP domains cover security governance and risk, asset protection, secure architecture, network security, identity and access, assessment and testing, security operations, and secure software development.
- Cloud environments still require careful identity, data, network, logging and vulnerability management.
- Effective security combines people, processes, technology and continuous improvement.

## Reflection

Today's learning showed that cybersecurity is not limited to stopping malware or configuring technical tools. It involves understanding people, protecting valuable information, managing vulnerabilities, designing secure systems, protecting communications, managing identities, testing controls, operating security and developing secure software. Historical incidents provide lessons, while the eight CISSP domains organise the broad responsibilities needed to protect modern organisations and cloud environments.

**Core principle:** Know the assets, understand the threats and vulnerabilities, prioritise risk, apply layered controls and verify that protections are working.
