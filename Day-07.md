# Day 07 — Tools of the Trade

**Date:** 2 January 2027  
**Learning area:** Google Cybersecurity Professional Certificate — Module 4  
**Status:** Learning summary  
**Focus covered:** Security tools, logs, SIEM tools, SIEM dashboards and hosting options, playbooks, network protocol analyzers, digital forensics, chain of custody, evidence preservation, and order of volatility.

> **Scope note:** This summary records the Module 4 introduction, the lesson on commonly used security tools, and the reading "An entry-level analyst's toolkit" covered today. It does not mark the entire module or course as completed.

---

## 1. Introduction to Module 4 — Tools of the Trade

Module 4 introduces tools and programming languages commonly used in the security field. These tools help security professionals monitor an organisation's security and improve efficiency, particularly by automating tasks.

The module introduces:

- Security Information and Event Management (SIEM) tools.
- Playbooks.
- Network protocol analyzers.
- The Linux operating system.
- Security-related tasks using programming languages such as SQL and Python.

The course provides foundational knowledge first, with opportunities for hands-on practice later in the certificate programme. Organisations may use different tools and provide their own training, so an analyst should understand common tools and be able to learn similar tools used in a workplace.

### 1.1 Why tools and automation matter

Security teams handle information from many systems and perform recurring monitoring and response tasks. Tools can help them:

- Monitor systems and security activity.
- Organise and analyse large amounts of data.
- Identify suspicious events and patterns.
- Investigate security incidents.
- Automate repetitive tasks and improve efficiency.

Automation supports security work, but analysts still need to interpret results and make appropriate decisions.

### 1.2 Programming languages introduced

- **SQL:** Used to explore data sources and query information stored in databases. Security teams can use it to analyse data and identify trends.
- **Python:** Used for security-related tasks and automation. The course introduces it here and develops practical use later.

Linux is also introduced as an operating system used in security-related work.

---

## 2. Logs

A **log** is a record of events that occur within an organisation's systems.

Examples of security-related log records include:

- Employees signing in to their computers.
- Employees accessing web-based services.
- Other activities recorded by organisational systems.

### 2.1 Why logs matter

Logs provide information that security professionals can review to identify vulnerabilities and potential security breaches. They are an important source of data for tools such as SIEM platforms.

**Remember:** Logs record events; tools help collect, organise, filter, and analyse the information in those records.

---

## 3. Security Information and Event Management (SIEM)

A **Security Information and Event Management (SIEM) tool** is an application that collects and analyses log data to monitor critical activities in an organisation.

The course notes that SIEM may be pronounced "sim" or "seem"; this programme uses "sim".

### 3.1 Main functions of SIEM tools

SIEM tools can:

1. Collect log data from multiple sources.
2. Analyse and filter the collected data.
3. Monitor critical organisational activities.
4. Provide alerts for specific types of risks and threats.
5. Help analysts identify potential security breaches as events happen through real-time information.

**Real-time** means information is available or processed as events occur, rather than only after a long delay.

### 3.2 Why SIEM tools are useful

An organisation can generate large volumes of logs. Manually reading pages of log entries to find threats could take hours or days.

SIEM tools reduce the amount of data an analyst must manually review by filtering information and providing alerts about specific risks and threats. This helps security teams investigate and respond more quickly.

### 3.3 Examples of SIEM tools

#### Splunk

**Splunk** is a data analysis platform. Splunk Enterprise provides SIEM solutions.

The lesson describes **Splunk Enterprise** as a self-hosted tool used to:

- Retain an organisation's log data.
- Analyse log data.
- Search log data.

#### Google Chronicle

**Chronicle** is described in the course as a cloud-native SIEM tool that stores security data for search and analysis.

The lesson explains that its cloud-native approach allows for fast delivery of new features.

### 3.4 How security analysts use SIEM tools

An analyst may use a SIEM tool to:

- Analyse filtered events and patterns.
- Perform incident analysis.
- Proactively search for threats.

SIEM products and configurations can differ according to an organisation's setup and risk focus. Their overall purpose is to help organisations mitigate risk and respond to potential threats.

---

## 4. SIEM Dashboards and Hosting Options

The reading expands on SIEM tools by explaining dashboards and hosting choices.

### 4.1 SIEM dashboards

SIEM tools provide dashboards that visually organise data into categories. Analysts can select the data they want to examine.

Dashboard types differ between SIEM tools and display the information available to the user.

Examples of information that may be organised on dashboards include:

- Login activity.
- Failed authentication attempts.
- Security events and alerts.
- Network events.
- Suspicious activity.

Dashboards make it easier to navigate and review relevant information instead of manually filtering every raw log entry.

### 4.2 SIEM hosting options

The reading identifies two hosting options:

**On-premise:** The SIEM solution is hosted within the organisation's own environment. The organisation has responsibility for managing the relevant infrastructure and requires the expertise to set up and maintain it.

**Cloud-hosted:** The SIEM solution is hosted using cloud infrastructure. The reading explains that a cloud-hosted version tends to be easier to set up, use, and maintain than an on-premise version. A less experienced security team may therefore choose cloud hosting.

An organisation chooses a hosting option based on its security needs and factors such as the security team's expertise.

| On-premise SIEM | Cloud-hosted SIEM |
|---|---|
| Hosted within the organisation's environment. | Hosted using cloud infrastructure. |
| Requires capability to manage the hosting environment. | Tends to be easier to set up, use, and maintain. |
| May suit an organisation that wants to manage its own infrastructure. | May suit a team with less experience managing on-premise infrastructure. |

---

## 5. Playbooks

A **playbook** is a manual that provides details about operational actions, such as how to respond to a security incident.

Organisations usually have multiple playbooks documenting processes and procedures for their teams. Although playbooks vary between organisations, they share a purpose: guiding analysts through a series of steps to complete specific security-related tasks.

Playbooks can guide analysts:

- Before an incident.
- During an incident.
- After an incident.

They may also cover security reviews, compliance reviews, access management, and other organisational tasks that require a documented process from beginning to end.

### 5.1 Why playbooks matter

Documented procedures help analysts follow the organisation's approved process rather than improvising during important security work. They also help ensure that required protocols and procedures are followed.

---

## 6. Network Protocol Analyzers (Packet Sniffers)

A **network protocol analyzer**, also called a **packet sniffer**, is a tool designed to capture and analyse data traffic within a network.

The reading describes it as keeping a record of the data that a computer within an organisation's network encounters.

Network protocol analyzers help security professionals inspect network communication and investigate network-related activity.

Examples introduced in the course:

- **Wireshark**
- **tcpdump**

Both are network protocol analyzer tools. The course indicates that learners will have opportunities to practise with common tools later in the programme.

---

## 7. Digital Forensics and the Use of Playbooks

The reading introduces a scenario involving a small medical practice that has suffered a security breach.

An analyst works for an incident response firm and is asked to assist with the forensic investigation. The analyst must provide evidence to a cybersecurity insurance company, which will use the investigative findings when determining whether the medical practice receives an insurance payout.

In this scenario, playbooks outline the actions required to conduct the investigation and help ensure that proper protocols and procedures are followed.

The reading introduces two playbooks that may be used in this type of forensic case:

1. Chain of custody playbook.
2. Protecting and preserving evidence playbook.

---

## 8. Chain of Custody

**Chain of custody** is the process of documenting evidence possession and control during an incident lifecycle.

In a digital forensic investigation, analysts and forensic team members work with computer data related to a breach. They need to document who has the evidence, what was collected, where it is, and why it is being held or handled.

### 8.1 What must be documented?

The reading highlights four questions:

- **Who?** Who collected or possesses the evidence?
- **What?** What evidence was collected or transferred?
- **Where?** Where is the evidence located?
- **Why?** Why is the evidence being collected or handled?

### 8.2 Important chain-of-custody requirements

According to the reading:

- Evidence is the responsibility of the person while it is in their possession.
- Evidence must be kept safe.
- Evidence must be tracked.
- Every time evidence is moved, the movement should be reported.
- All parties involved should be able to know where the evidence is at all times.

The purpose is to maintain a documented record of evidence possession and control throughout the incident lifecycle.

---

## 9. Protecting and Preserving Evidence

**Protecting and preserving evidence** is the process of properly working with fragile and volatile digital evidence.

Understanding these types of evidence and why a preservation procedure is needed is important in forensic investigations.

### 9.1 Fragile digital evidence

The reading identifies fragile digital evidence as evidence that requires careful handling. Improper management during an investigation can compromise or alter digital evidence.

The central lesson is that investigation activities must not unnecessarily change or damage the evidence.

### 9.2 Volatile data

**Volatile data** is data that may be lost if the device in question powers off, regardless of the reason.

This makes volatile data time-sensitive: investigators need to consider the possibility that it will no longer be available after power is lost.

### 9.3 Order of volatility

The **order of volatility** is a sequence outlining the order of data that must be preserved, from first to last.

It prioritises volatile data because that data may be lost if a device powers off.

The reading introduces the definition and purpose of the order of volatility but does not provide a complete technical sequence of data types. The key point covered is that volatile information receives preservation priority.

### 9.4 Why evidence preservation is critical

Improper management of digital evidence can compromise or alter it. If evidence is improperly managed during an investigation, it may no longer be usable.

For this reason, the first priority in an investigation is to preserve data properly.

The reading describes one way to help preserve evidence:

- Make copies of the data.
- Conduct the investigation using those copies.

This helps avoid unnecessary changes to the original evidence during analysis. The copying and preservation process must itself follow appropriate procedures.

---

## 10. Comparing the Two Forensic Playbooks

| Chain of custody playbook | Protecting and preserving evidence playbook |
|---|---|
| Documents evidence possession and control. | Focuses on properly handling fragile and volatile digital evidence. |
| Records who has evidence and where it is. | Prioritises data that may be lost or altered. |
| Evidence movement should be reported. | Uses the order of volatility to prioritise preservation. |
| Supports accountability throughout the incident lifecycle. | Helps maintain evidence integrity and availability. |

**Easy way to remember:**

- **Chain of custody:** Who handled the evidence, and where was it?
- **Evidence preservation:** How can the evidence be protected from loss or alteration?

---

## 11. Digital Forensics as a Security Practice

The reading explains that chain of custody and protecting and preserving evidence are only two procedures that occur at the beginning of a forensic investigation.

The certificate programme will not cover every forensic component in full, although some forensic concepts will appear in later courses.

Learners interested in forensic investigations are encouraged to explore the career path and security practice further, including forensic tools that may be useful in their toolkit.

---

## 12. Additional Learning Resources

The reading provides two resources for further exploration:

1. **Google Cybersecurity Action Team — Threat Horizon Reports:** Provides strategic intelligence for dealing with threats to cloud enterprise.  
   https://services.google.com/fh/files/blogs/gcat_threathorizons_full_sept2022.pdf

2. **Cybersecurity & Infrastructure Security Agency (CISA) — Free Cybersecurity Services and Tools:** A list of free cybersecurity services and tools, including open-source cybersecurity tools.  
   https://www.cisa.gov/free-cybersecurity-services-and-tools

---

## 13. Key Takeaways

- Logs are records of events within organisational systems and provide data for security monitoring.
- SIEM tools collect and analyse log data, filter information, and provide alerts about specific risks and threats.
- Splunk Enterprise is described as a self-hosted SIEM solution; Google Chronicle is described as a cloud-native SIEM tool.
- SIEM dashboards visually organise security data into categories.
- SIEM hosting options discussed are on-premise and cloud-hosted.
- Playbooks document operational procedures and guide analysts through security-related tasks.
- Network protocol analyzers, also called packet sniffers, capture and analyse network traffic. Wireshark and tcpdump are examples.
- Chain of custody documents evidence possession and control, including evidence movement.
- Volatile data may be lost if a device powers off.
- The order of volatility prioritises the sequence in which data should be preserved.
- Evidence should be properly preserved; the reading recommends making copies and investigating those copies.

---

## 14. Important Terminology

| Term | Definition |
|---|---|
| Log | A record of events occurring within an organisation's systems. |
| SIEM | Security Information and Event Management; an application that collects and analyses log data. |
| Real-time information | Information available or processed as events happen. |
| SIEM dashboard | A visual organisation of SIEM data into categories. |
| On-premise | Hosted within an organisation's own environment. |
| Cloud-hosted | Hosted using cloud infrastructure. |
| Self-hosted | A tool hosted and operated by the organisation. |
| Cloud-native | Designed to operate using cloud infrastructure and services. |
| Playbook | A manual documenting operational actions and procedures. |
| Packet sniffer | Another name for a network protocol analyzer. |
| Network protocol analyzer | A tool for capturing and analysing network traffic. |
| Chain of custody | Documentation of evidence possession and control during an incident lifecycle. |
| Volatile data | Data that may be lost if a device powers off. |
| Order of volatility | A sequence that prioritises the order in which data must be preserved. |
| Digital forensics | The investigation and handling of digital evidence related to incidents. |

---

## 15. Learning Scope and Next Steps

**Module:** 4 — Tools of the Trade  
**Lessons/readings covered today:**
- Module 4 introduction.
- Commonly used security tools: logs, SIEM, playbooks, and network protocol analyzers.
- An entry-level analyst's toolkit: SIEM dashboards and hosting options, chain of custody, evidence preservation, and order of volatility.

**Next topics introduced by the module but not yet studied in detail:**
- Linux operating system.
- SQL.
- Python.
- Further hands-on practice with security tools.

This is a record of the material covered so far on Day 07. Additional topics should be added only after they have actually been studied.
