# Day 04 — Historical Attacks, Social Engineering & Incident Response

## Learning Overview

Today's learning focused on how major cybersecurity incidents shaped the security industry, how attackers exploit people and systems, and how organizations should respond to data breaches.

## 1. Historical Cybersecurity Incidents

### LoveLetter (ILOVEYOU) — 2000

- LoveLetter was a widely spread email-based malware incident that used social engineering.
- The message used an appealing subject and attachment to encourage recipients to open it.
- Once activated, it could send copies of itself to contacts in the victim's address book and perform other malicious actions.
- **Key lesson:** Human curiosity and trust can be exploited to spread malware. Users should verify unexpected attachments and organizations should use email security controls and awareness training.

### Equifax Data Breach — 2017

- Attackers accessed sensitive personal information belonging to millions of people.
- Exposed information included personally identifiable information (PII), such as names, dates of birth, addresses and other sensitive records.
- A failure to address a known software vulnerability was among the factors associated with the incident.
- The breach led to major legal, regulatory and financial consequences.
- **Key lesson:** Timely patch management, vulnerability management, monitoring and protection of PII are essential.

### Morris Worm — 1988

- The Morris worm demonstrated how quickly malicious software could spread across interconnected systems and disrupt services.
- The incident helped highlight the need for coordinated incident handling.
- It contributed to the development of dedicated computer emergency response capabilities, including CERT/CSIRT teams.
- **Key lesson:** Organizations need prepared teams and processes to detect, coordinate and respond to security incidents.

## 2. Social Engineering

**Social engineering** is the use of manipulation to exploit human behaviour and mistakes in order to obtain information, access or other benefits.

### Common Social Engineering Techniques

| Technique | Meaning |
|---|---|
| Phishing | Deceptive digital messages designed to steal information or deliver malware. |
| Business Email Compromise (BEC) | Fraud using email impersonation or compromised accounts to manipulate business processes, often involving payments or sensitive information. |
| Spear Phishing | A targeted phishing attempt aimed at a particular person or group. |
| Whaling | Spear phishing that specifically targets senior executives or other high-profile individuals. |
| Vishing | Phishing conducted through voice calls. |
| Smishing | Phishing conducted through SMS or text messages. |
| Social Media Phishing | Using information from social platforms to make deceptive approaches more convincing. |
| Watering Hole Attack | Compromising a website that members of a target group commonly visit. |
| USB Baiting | Using an enticing removable drive to persuade someone to connect it to a device. |
| Physical Social Engineering | Impersonating an authorized person or using deception to gain physical access. |

### Psychological Principles Used by Attackers

- **Authority:** Pretending to be someone powerful or senior.
- **Intimidation:** Creating fear of consequences.
- **Consensus / Social Proof:** Claiming that other people have already taken an action.
- **Scarcity:** Suggesting that an opportunity is limited.
- **Familiarity:** Pretending to be someone the target knows.
- **Trust:** Building confidence to lower suspicion.
- **Urgency:** Pressuring someone to act quickly without checking.

**Defensive lesson:** Pause before acting, verify requests through a separate trusted channel, and never disclose credentials or sensitive information just because a message sounds urgent or authoritative.

## 3. Types of Malware

| Malware | Description |
|---|---|
| Virus | Malicious code that attaches to a file or program and typically spreads when the infected host is executed. |
| Worm | Self-replicating malware that can spread between systems without requiring a user to manually transfer each copy. |
| Ransomware | Malware that denies access to data or systems, commonly by encrypting data, and demands payment. |
| Spyware | Software that secretly collects information about a user or device. |

**Important distinction:** A virus generally relies on an infected host file or program, while a worm can independently replicate and spread.

## 4. Data Breaches and Incident Response

A **data breach** occurs when information is accessed, disclosed, altered or taken by someone who is not authorized to do so.

### Example: Improperly Sanitized Used Server

A retired server was resold without its stored data being properly erased. The new owner discovered sensitive payment-card records on it.

This illustrates why organizations must securely sanitize storage devices before reuse, resale or disposal—and must manage the security practices of third-party service providers.

### Third-Party Risk Management

Organizations should:

- Assess vendors before sharing data or granting access.
- Define security and data-handling responsibilities in contracts.
- Verify secure data deletion and device-sanitization processes.
- Monitor vendor compliance and require incident reporting.
- Review risks throughout the vendor relationship.

### Incident Response Principles

1. **Stay calm:** Communicate clearly and avoid assumptions.
2. **Follow the incident response plan:** Use established roles, procedures and escalation paths.
3. **Contain the incident:** Limit further unauthorized access, damage or data loss.
4. **Investigate:** Determine what happened, which systems and data were affected, and how the incident occurred.
5. **Eradicate and recover:** Remove the cause, restore systems safely and validate their security.
6. **Learn:** Document lessons and improve controls to reduce future risk.

A common incident response lifecycle is:

- Preparation
- Detection and Analysis
- Containment, Eradication and Recovery
- Post-Incident Activity

**Important:** Shutting down a server or network is not automatically the right response. Authorized incident responders must choose containment actions based on the situation, business impact and need to preserve evidence.

## 5. Security Teams: CERT and CSIRT

- **CERT:** Computer Emergency Response Team.
- **CSIRT:** Computer Security Incident Response Team.

These teams coordinate the handling of cybersecurity incidents. Their work can include receiving reports, analyzing threats, coordinating containment, sharing guidance and helping organizations recover.

## 6. Key Terms Learned

- **PII:** Personally Identifiable Information—data that identifies or can help identify a person.
- **Phishing:** Deceptive communication intended to obtain sensitive information or cause harmful actions.
- **Vulnerability:** A weakness that could be exploited to affect a system or its data.
- **Patch Management:** Identifying, testing and applying software updates that fix bugs or security weaknesses.
- **Data Exfiltration:** Unauthorized transfer of data out of an organization or system.
- **Containment:** Actions taken to limit the impact and spread of an incident.
- **Incident Response:** The organized process for handling and recovering from security incidents.
- **Third-Party Risk:** Security risk introduced by suppliers, vendors or other external partners.

## 7. Key Takeaways

- Historical incidents help security professionals understand recurring weaknesses and improve defences.
- The Morris worm helped demonstrate the need for coordinated computer incident response teams.
- The LoveLetter incident showed how social engineering can help malware spread.
- The Equifax breach highlighted the importance of protecting PII, patching vulnerabilities and managing financial and reputational risk.
- Social engineering targets human behaviour, not simply technical weaknesses.
- Malware types differ in how they operate and spread.
- Incident response requires preparation, calm communication, containment, investigation, recovery and continuous improvement.
- Organizations remain responsible for managing data securely, including when third parties handle their systems or storage devices.

## Reflection

Today's lesson connected the human, technical and organizational sides of cybersecurity. A security professional must recognize suspicious behaviour, understand system weaknesses, protect sensitive information, and follow a structured response process when an incident occurs.

**Core principle:** Understand the threat, verify before trusting, protect sensitive data, and respond through a prepared incident management process.
