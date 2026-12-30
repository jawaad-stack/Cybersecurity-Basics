# Day 05 — Threat Actors, Security Attacks & CISSP Security Domains

**Date:** 2026-12-30  
**Learning Area:** Cybersecurity Fundamentals  
**Focus:** Threat actors, hacker categories, security attack concepts, and the eight CISSP security domains

## Learning Overview

Today I studied the people and groups behind cybersecurity threats, different categories of hackers, common security attack types, and how security responsibilities are organised across the eight CISSP domains. I also practised identifying the correct domain based on real-world security tasks.

## 1. Threat Actors

A **threat actor** is a person, group or organisation that carries out or may carry out actions that could harm systems, networks or data. Threat actors can have different motivations, resources and levels of technical skill.

### Advanced Persistent Threats (APTs)

- An APT is a sophisticated, persistent and usually targeted threat.
- APT activity may involve long-term access to an organisation's systems.
- Common motivations include espionage, intellectual-property theft and strategic disruption.
- APTs may be associated with nation-state interests, but not every advanced or persistent threat should automatically be described as nation-state activity.

**Defensive focus:** Monitor unusual activity, investigate alerts, apply least privilege, maintain visibility across systems and prepare incident-response procedures.

### Insider Threats

An insider threat involves risk originating from someone who has legitimate access to an organisation's systems or information.

Main categories:

- **Malicious insider:** Intentionally misuses access to cause harm or steal information.
- **Negligent insider:** Accidentally creates risk, for example by mishandling sensitive information.
- **Compromised insider:** An employee's account or device is taken over and misused by an outside attacker.

**Defensive focus:** Apply least privilege, review access regularly, provide security awareness training and monitor unusual access patterns.

### Hacktivists

Hacktivists use digital activity to promote political, social or ideological causes. Their motivations are generally different from those of financially motivated cybercriminals.

## 2. Hacker Categories

The term **hacker** describes someone with technical knowledge or skills used to explore, test or access computer systems. The legality and ethics of the activity depend on authorization, scope and behaviour.

- **Authorised / ethical hackers:** Work with permission to identify weaknesses and help improve security. Their work must stay within an agreed scope.
- **Semi-authorised security researchers:** May investigate or report vulnerabilities under responsible-disclosure or bug-bounty arrangements. Permission and program rules determine what testing is allowed.
- **Unauthorised / unethical hackers:** Access or interfere with systems without permission.

Other terms:

- **New or unskilled actors (sometimes called script kiddies):** People who rely heavily on tools or instructions created by others and may have limited understanding of the technology.
- **Hackers-for-hire:** Individuals or groups paid to conduct hacking-related activity. The legality depends on the authorization and purpose.
- **Vigilantes:** Individuals who take enforcement or retaliatory actions into their own hands, often without legal authority.

### White Hat, Grey Hat and Black Hat

- **White hat:** Works with authorization and follows agreed rules.
- **Grey hat:** May act without permission even when the stated intention is to expose a weakness; unauthorised access is still not automatically acceptable.
- **Black hat:** Uses hacking skills for malicious or unlawful purposes.

**Important distinction:** Threat-actor categories describe who may pose a threat and their motivations or position. Hacker categories describe how people use technical skills, particularly whether their actions are authorised and ethical.

## 3. Common Security Attack Categories

### Password Attacks

- **Brute-force attack:** Repeatedly attempts possible passwords or credentials. Defences include rate limiting, account lockout policies designed to avoid abuse, strong unique passwords and multi-factor authentication.
- **Rainbow-table attack:** Uses precomputed hash tables to try to match password hashes. Unique salts and modern password-hashing algorithms make this approach much less effective.

### Social Engineering

Social engineering manipulates people into disclosing information or taking unsafe actions. Examples include phishing, smishing, vishing, spear phishing, whaling and business email compromise.

**Defensive focus:** Verify unusual requests through a separate trusted channel, be cautious with unexpected links and attachments, and report suspicious messages.

### Physical and Supply-Chain Risks

- Physical security threats can involve attempts to misuse removable media, devices or access to facilities.
- A **supply-chain attack** targets an organisation through a supplier, service provider, software dependency or other trusted part of its supply chain.
- Organisations should assess suppliers, manage dependencies, review access and monitor third-party risk.

### Adversarial AI

Adversarial AI refers to attempts to manipulate or exploit AI and machine-learning systems. Examples at a conceptual level include misleading model inputs and tampering with training data.

**Defensive focus:** Validate data, monitor model behaviour, protect training pipelines and assess AI systems as part of the organisation's security risk management.

### Cryptographic Attacks

- **Collision:** Two different inputs produce the same hash output. A secure hash function should make finding such pairs computationally impractical.
- **Birthday attack:** Uses the birthday-paradox probability principle to search for a hash collision.
- **Downgrade attack:** Causes or persuades systems to use an older or weaker protocol or security option.

**Defensive focus:** Use modern, approved cryptographic protocols and algorithms, disable obsolete options and keep systems updated.

## 4. The Eight CISSP Security Domains

The CISSP framework groups broad information-security responsibilities into eight domains:

| Domain | Name | Main responsibility |
|---|---|---|
| 1 | Security and Risk Management | Security goals, policies, risk, compliance, ethics and business continuity |
| 2 | Asset Security | Classifying, handling, retaining and protecting information and other assets |
| 3 | Security Architecture and Engineering | Designing and implementing secure systems and technical controls |
| 4 | Communication and Network Security | Protecting networks, communications and network infrastructure |
| 5 | Identity and Access Management (IAM) | Managing identities, authentication, authorisation and access |
| 6 | Security Assessment and Testing | Auditing, assessing and testing security controls |
| 7 | Security Operations | Monitoring, investigating incidents, responding and maintaining security |
| 8 | Software Development Security | Integrating security into the software development lifecycle |

### Examples of Domain Responsibilities

- **Domain 1:** Defining security goals and objectives, compliance and business continuity.
- **Domain 3:** Ensuring effective security systems and processes are in place, and configuring technical controls such as firewalls.
- **Domain 6:** Conducting security audits, collecting and analysing assessment data, and auditing user permissions as an assessment activity.
- **Domain 7:** Investigating security alerts and incidents, monitoring activity and implementing preventive measures.

### Important Domain Distinctions

- Validating employee identities and managing access are primarily **Domain 5 — IAM**.
- Analysing user behaviour for suspicious activity is commonly part of **Domain 7 — Security Operations**.
- Securing network communications and wireless infrastructure is primarily **Domain 4 — Communication and Network Security**.
- Securing and classifying information assets is primarily **Domain 2 — Asset Security**.

A task can touch more than one domain. For exam questions, identify the main activity being performed: designing, managing access, auditing, monitoring or responding.

## 5. Applying the Domains: Short Scenarios

1. An organisation defines security objectives and establishes compliance requirements. **Domain 1 — Security and Risk Management.**
2. A security team designs a secure network architecture and implements firewall controls. **Domain 3 — Security Architecture and Engineering.**
3. An auditor reviews whether employees have appropriate permissions for payroll records. **Domain 6 — Security Assessment and Testing** because the activity is an audit.
4. An analyst investigates an alert about an unknown device on the internal network and follows the incident-response process. **Domain 7 — Security Operations.**
5. An organisation verifies employee identities before granting access. **Domain 5 — Identity and Access Management.**

## 6. Key Takeaways

- Threat actors include APTs, insiders and hacktivists, and their motivations and capabilities can differ.
- Insider threats may be malicious, negligent or caused by a compromised account.
- Authorisation is a central distinction between ethical security testing and unauthorised activity.
- Social engineering targets human behaviour, while technical attacks may target passwords, cryptographic protections, networks or software.
- Supply-chain security matters because trusted suppliers and dependencies can introduce risk.
- Cryptographic collision attacks concern two different inputs producing the same hash; birthday attacks use probability to search for collisions; downgrade attacks weaken negotiated security.
- The eight CISSP domains provide a framework for understanding and organising security responsibilities.
- Security Assessment and Testing focuses on evaluating controls; Security Operations focuses on monitoring, investigating and responding.
- A security analyst needs to understand both technical controls and the organisational processes that support them.

## Reflection

Today's learning connected threat actors and attack concepts with the security responsibilities used to protect an organisation. Recognising the type of threat is important, but it is equally important to know which security function should assess, prevent, investigate or respond to it.

**Core principle:** Understand the threat, confirm authorisation, apply the right security control and follow the organisation's security process.
