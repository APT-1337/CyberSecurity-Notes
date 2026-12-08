
---

# Table of Contents

1. Introduction to Security Operations Centers
2. The Three Pillars of a SOC
3. SOC Operating Models
4. SOC Roles and Responsibilities
5. Information Security Fundamentals
6. Security Controls and Risk Management
7. Security Policies
8. Logs and Security Events
9. Event Management and Incident Management
10. Alert Triage and Investigation
11. SOC Metrics and SLAs
12. SIEM — Security Information and Event Management
13. SOAR — Security Orchestration, Automation, and Response
14. Security Monitoring Technologies
15. Threat Intelligence
16. Vulnerability Management
17. Digital Forensics
18. Malware Analysis
19. Common Cybersecurity Threats
20. Practical SOC Investigation Workflow
21. Essential SOC Glossary
22. Tier 1 Analyst Knowledge Checklist

---

# 1. Introduction to Security Operations Centers

## 1.1 What Is a SOC?

A **Security Operations Center (SOC)** is a centralized security function responsible for monitoring, detecting, analyzing, and responding to cybersecurity threats and incidents within an organization.

The main purpose of a SOC is to protect an organization's digital assets, infrastructure, systems, and information from cyber threats.

A SOC continuously monitors security-related activity to identify suspicious behavior and investigate potential security incidents.

### Main Responsibilities

- Monitor networks, endpoints, applications, and systems.
- Detect suspicious activities and potential threats.
- Analyze security alerts.
- Investigate cybersecurity incidents.
- Identify Indicators of Compromise (IOCs).
- Coordinate incident response activities.
- Maintain security visibility across the organization.
- Improve security detection and prevention capabilities.

## 1.2 Why Do Organizations Need a SOC?

Organizations depend on technology and digital information. This creates opportunities for attackers to compromise systems, steal information, disrupt services, or gain unauthorized access.

A SOC helps organizations:

- Detect attacks earlier.
- Reduce the impact of security incidents.
- Protect sensitive information.
- Maintain business continuity.
- Improve visibility into security activity.
- Coordinate incident investigations.
- Support regulatory and compliance requirements.

A SOC also provides a structured approach to security operations rather than relying on individual IT administrators to identify and investigate every threat.

## 1.3 The SOC Workflow

A simplified SOC workflow consists of five major stages:

1. **Monitoring:** Collect and observe security-related activity.
2. **Detection:** Identify suspicious behavior using security tools and detection rules.
3. **Analysis:** Investigate alerts and determine whether malicious activity occurred.
4. **Response:** Contain threats and coordinate remediation.
5. **Improvement:** Review incidents and improve security controls and detection capabilities.

### Example

An employee receives a suspicious email containing a malicious attachment.

1. Email security detects the suspicious attachment.
2. SIEM generates an alert.
3. A Tier 1 analyst investigates the alert.
4. The analyst reviews the email, sender, attachment, and related endpoint activity.
5. If malicious activity is confirmed, the incident is escalated.
6. The incident response team coordinates containment and remediation.

---

# 2. The Three Pillars of a SOC

A SOC depends on three essential components:

- People
- Processes
- Technology

These components must work together to create an effective security operation.

## 2.1 People

People are responsible for operating the SOC, investigating alerts, responding to incidents, maintaining security technologies, and improving detection capabilities.

Examples include:

- SOC Analysts
- Incident Responders
- Threat Hunters
- Threat Intelligence Analysts
- Security Engineers
- Digital Forensics Analysts
- SOC Managers

## 2.2 Processes

Processes define how security operations are performed.

They provide consistency and ensure analysts follow established procedures.

Examples:

- Alert triage procedures.
- Incident response procedures.
- Escalation procedures.
- Evidence collection procedures.
- Incident classification.
- Security reporting.
- Investigation documentation.

### Playbooks

A **Playbook** is a documented set of procedures that guides analysts through investigating or responding to a specific type of security event.

Example: A phishing investigation playbook may contain:

1. Identify the sender.
2. Examine email headers.
3. Extract URLs and attachments.
4. Analyze suspicious indicators.
5. Identify affected recipients.
6. Check whether users interacted with the message.
7. Escalate if compromise is suspected.

Playbooks improve consistency, but analysts should still apply judgment when unexpected evidence appears.

## 2.3 Technology

Technology provides the tools required to perform security operations.

Common technologies include:

- SIEM
- SOAR
- EDR
- IDS/IPS
- Firewalls
- WAF
- UEBA
- Threat Intelligence Platforms
- Network Security Monitoring Tools
- Digital Forensics Tools

**Important principle:** Understanding the methodology behind a security tool is more important than memorizing its interface.

---

# 3. SOC Operating Models

Organizations can implement SOC capabilities using different operating models.

## 3.1 Internal SOC

An Internal SOC is operated and maintained by the organization itself.

### Advantages

- Greater control over security operations.
- Direct access to internal systems and information.
- Better understanding of the organization's infrastructure.
- Direct communication with internal departments.

### Disadvantages

- High initial investment.
- Requires skilled personnel.
- Requires security infrastructure and continuous maintenance.
- Requires ongoing training.

## 3.2 Managed SOC

A Managed SOC is operated by an external cybersecurity service provider.

It may also be called:

- Managed Security Operations Center.
- Managed Security Service Provider (MSSP).
- SOC as a Service (SOCaaS).

Managed SOC providers may deliver:

- 24/7 monitoring.
- Alert triage.
- Threat detection.
- SIEM management.
- Incident response support.
- Security reporting.

An organization may outsource all or only part of its security operations.

### Advantages

- Access to experienced security professionals.
- Reduced infrastructure costs.
- Access to established monitoring capabilities.
- Potentially continuous security monitoring.

### Disadvantages

- Less direct control.
- Shared visibility across different customers.
- Dependence on the provider.
- Possible limitations in understanding the customer's business environment.

## 3.3 Hybrid SOC

A Hybrid SOC combines internal security personnel with an external security provider.

For example:

- The external provider performs continuous monitoring.
- Internal analysts investigate complex incidents.
- Internal IT teams perform remediation.
- Management coordinates business decisions.

## 3.4 Comparison

| Model | Description | Main Consideration |
|---|---|---|
| Internal SOC | Operated internally | More control, higher operating costs |
| Managed SOC | Operated by a provider | External expertise, shared responsibility |
| Hybrid SOC | Internal and external teams | Combines internal context with external capabilities |

---

# 4. SOC Roles and Responsibilities

SOC teams commonly use a tiered structure.

However, responsibilities vary between organizations.

## 4.1 Tier 1 — SOC Analyst

Tier 1 is commonly the entry-level position in a SOC.

The main responsibility is **Alert Monitoring and Initial Triage**.

### Responsibilities

- Monitor security dashboards.
- Review incoming alerts.
- Perform initial alert investigation.
- Analyze security logs.
- Identify suspicious activity.
- Collect relevant evidence.
- Identify possible IOCs.
- Determine initial severity and priority.
- Document investigation findings.
- Escalate suspicious or complex incidents.

### Important Skills

- Understanding of networking fundamentals.
- Windows and Linux fundamentals.
- Log analysis.
- SIEM investigation.
- Basic security knowledge.
- Incident classification.
- Communication and documentation.

A Tier 1 analyst should understand when an incident requires escalation rather than attempting to handle everything independently.

## 4.2 Tier 2 — Security Analyst / Incident Responder

Tier 2 handles more complex investigations.

### Responsibilities

- Perform advanced alert investigations.
- Correlate events from multiple sources.
- Determine incident scope.
- Investigate compromised systems.
- Coordinate containment.
- Support eradication and recovery.
- Work with IT and security engineering teams.

## 4.3 Tier 3 — Senior Analyst / Threat Hunter

Tier 3 typically handles advanced security investigations and proactive detection.

### Responsibilities

- Advanced threat hunting.
- Complex incident investigation.
- Detection engineering.
- Malware and adversary behavior analysis.
- Identifying detection gaps.
- Improving security monitoring.
- Supporting advanced incident response.

## 4.4 Threat Hunter

A Threat Hunter proactively searches for threats that may not have generated security alerts.

Instead of waiting for an alert, threat hunters investigate suspicious patterns and develop hypotheses.

Example:

A threat hunter suspects that an attacker may be abusing PowerShell for persistence.

They investigate:

- PowerShell execution logs.
- Unusual command-line arguments.
- Suspicious process relationships.
- Scheduled tasks.
- Registry modifications.
- Network connections.

## 4.5 Threat Intelligence Analyst

A Threat Intelligence Analyst collects, analyzes, and distributes information about cyber threats.

Responsibilities include:

- Researching threat actors.
- Tracking malware campaigns.
- Collecting IOCs.
- Studying attacker TTPs.
- Producing threat intelligence reports.
- Supporting threat hunting and detection engineering.

Sources include OSINT, commercial intelligence feeds, government sources, and information-sharing communities.

## 4.6 Security Engineer

A Security Engineer designs, implements, and maintains security technologies.

Responsibilities:

- Configure firewalls.
- Deploy IDS/IPS.
- Maintain SIEM infrastructure.
- Configure endpoint security.
- Improve security architecture.
- Tune detection rules.
- Perform security assessments.

## 4.7 Digital Forensics Analyst

A Digital Forensics Analyst collects and examines digital evidence.

Areas include:

- Disk forensics.
- Memory forensics.
- Windows Registry analysis.
- File system analysis.
- Network forensics.
- Timeline reconstruction.

## 4.8 Malware Analyst

A Malware Analyst investigates malicious software to understand its functionality and behavior.

Activities include:

- Static analysis.
- Dynamic analysis.
- Reverse engineering.
- Behavioral analysis.
- Identifying persistence mechanisms.
- Identifying network communication.
- Extracting IOCs.

## 4.9 SOC Manager

A SOC Manager oversees SOC operations.

Responsibilities include:

- Managing analysts.
- Defining operational procedures.
- Monitoring performance.
- Managing resources.
- Reviewing security reports.
- Improving SOC capabilities.

---

# 5. Information Security Fundamentals

## 5.1 CIA Triad

The CIA Triad is a foundational information security model.

It consists of:

1. Confidentiality
2. Integrity
3. Availability

### Confidentiality

Ensures that information is accessible only to authorized users and systems.

Examples:

- Encryption.
- Access control.
- Authentication.
- Data classification.

### Integrity

Ensures that information remains accurate, complete, and protected against unauthorized modification.

Examples:

- Hashing.
- Digital signatures.
- File integrity monitoring.
- Change management.

### Availability

Ensures that systems and information remain accessible when required.

Examples:

- Backups.
- Redundant infrastructure.
- Disaster recovery.
- DDoS protection.

### Example: Ransomware

Ransomware can affect:

- Confidentiality, if attackers steal sensitive information.
- Integrity, if files are modified or corrupted.
- Availability, if files become inaccessible.

## 5.2 Asset

An Asset is anything valuable to an organization.

Examples:

- Servers.
- Workstations.
- Databases.
- Applications.
- User accounts.
- Intellectual property.
- Customer information.

## 5.3 Threat

A Threat is an event, condition, or actor with the potential to cause harm.

Examples:

- Cybercriminals.
- Malware.
- Insider threats.
- Natural disasters.
- Hardware failures.
- Human errors.

## 5.4 Vulnerability

A Vulnerability is a weakness that could be exploited or triggered to compromise a system.

Examples:

- Unpatched software.
- Weak passwords.
- Misconfigured services.
- Coding vulnerabilities.
- Excessive permissions.
- Insecure network configurations.

## 5.5 Exploit

An Exploit is a method or piece of code that takes advantage of a vulnerability.

## 5.6 Risk

Risk represents the potential for loss or damage when threats affect valuable assets.

A simplified relationship:

**Threat + Vulnerability + Asset = Risk**

Risk is commonly evaluated using:

- Likelihood.
- Impact.

A vulnerability does not automatically mean a system has been compromised.

## 5.7 Event, Alert, and Incident

These terms are especially important for SOC analysts.

### Event

An observable occurrence within a system or network.

Examples:

- User login.
- Process creation.
- File modification.
- Network connection.
- Service installation.

### Alert

A notification generated by a security system when activity matches a detection condition.

Examples:

- Multiple failed login attempts.
- Suspicious PowerShell execution.
- Malware detection.
- Unusual network communication.

### Incident

An event or collection of events that represents an actual or suspected security violation requiring investigation and coordinated handling.

**Remember:**

- Every alert is based on some event or detection condition.
- Not every event is suspicious.
- Not every alert represents a real incident.

## 5.8 Indicator of Compromise (IOC)

An IOC is an observable artifact that may indicate malicious activity or compromise.

Examples:

- Malicious IP address.
- Suspicious domain.
- Malicious URL.
- File hash.
- Suspicious file path.
- Registry persistence entry.
- Known malware executable.

IOCs are useful for detection and investigation, but an IOC match must be evaluated in context.

## 5.9 Tactics, Techniques, and Procedures (TTPs)

TTPs describe how threat actors conduct attacks.

- **Tactic:** The attacker's objective.
- **Technique:** The method used to achieve the objective.
- **Procedure:** The specific implementation of that method.

Example:

- Tactic: Credential Access.
- Technique: Credential Dumping.
- Procedure: A particular tool or sequence used to extract credentials.

TTPs are particularly useful because attackers can change their IP addresses and file hashes while continuing to use similar techniques.

---

# 6. Security Controls and Risk Management

## 6.1 Defense in Depth

Defense in Depth is a security strategy that uses multiple layers of protection.

Instead of relying on one security control, organizations implement complementary controls.

Examples:

- Firewalls.
- Endpoint protection.
- MFA.
- Network segmentation.
- Email security.
- IDS/IPS.
- SIEM monitoring.
- Backups.
- Security policies.

If one security layer fails, another may still prevent, detect, or limit the attack.

## 6.2 Types of Security Controls

### Preventive Controls

Designed to prevent incidents.

Examples:

- MFA.
- Access restrictions.
- Firewalls.
- Security awareness training.

### Detective Controls

Designed to identify suspicious activity.

Examples:

- IDS.
- SIEM alerts.
- EDR detections.
- File integrity monitoring.

### Corrective Controls

Designed to correct problems and restore secure operations.

Examples:

- Removing malware.
- Restoring backups.
- Patching vulnerabilities.
- Resetting compromised credentials.

### Deterrent Controls

Designed to discourage unwanted behavior.

Examples:

- Warning banners.
- Security policies.
- Disciplinary procedures.

### Compensating Controls

Alternative safeguards used when the preferred security control cannot be implemented.

Example:

If a legacy application cannot support MFA, an organization may restrict access through a VPN, network segmentation, and additional monitoring.

## 6.3 Risk Treatment

Organizations generally use four approaches to manage risk.

### Risk Mitigation

Reduce the likelihood or impact of risk.

Example: Patch a vulnerable server.

### Risk Transfer

Transfer some financial or operational responsibility to another party.

Example: Cybersecurity insurance.

Risk transfer does not eliminate the underlying threat.

### Risk Acceptance

Acknowledge and tolerate a risk.

Example: Accepting a minor operational risk because the cost of eliminating it is disproportionate.

### Risk Avoidance

Eliminate the activity that creates the risk.

Example: Discontinue an insecure service that is no longer required.

---

# 7. Security Policies

Security policies establish organizational requirements for protecting information and systems.

Common examples:

| Policy | Purpose |
|---|---|
| Acceptable Use Policy | Defines acceptable use of organizational resources |
| BYOD Policy | Defines requirements for personal devices |
| Password Policy | Establishes password requirements |
| Access Control Policy | Defines access permissions |
| Data Classification Policy | Defines information sensitivity levels |
| Incident Response Policy | Establishes incident handling requirements |
| Backup Policy | Defines backup and recovery requirements |

A policy describes what must be achieved. Procedures explain how to achieve it.

---

# 8. Logs and Security Events

## 8.1 What Are Logs?

Logs are records generated by operating systems, applications, network devices, and security tools.

They provide information about activities occurring within an environment.

Logs are essential for:

- Security monitoring.
- Incident investigation.
- Threat detection.
- Troubleshooting.
- Auditing.
- Forensic analysis.

## 8.2 Common Log Sources

### Operating Systems

- Windows Event Logs.
- Linux system logs.
- Authentication logs.
- Process execution logs.

### Network Devices

- Firewalls.
- Routers.
- Switches.
- VPN gateways.
- DNS servers.

### Security Products

- Antivirus.
- EDR.
- IDS/IPS.
- Email security gateways.
- WAF.

### Applications

- Web server logs.
- Database logs.
- Authentication logs.
- Application error logs.

### Cloud Services

- Cloud authentication logs.
- Cloud audit logs.
- API activity.
- Storage access logs.

## 8.3 Common Log Fields

A security event may contain:

| Field | Description |
|---|---|
| Timestamp | When the event occurred |
| Source IP | Originating IP address |
| Destination IP | Target IP address |
| Source Port | Originating port |
| Destination Port | Target port |
| Protocol | TCP, UDP, ICMP, etc. |
| Username | Associated account |
| Hostname | Device generating the event |
| Event ID | Event identifier |
| Severity | Importance of the event |
| Description | Explanation of the event |
| Process | Associated process, when available |

## 8.4 Log Collection

Organizations collect logs from multiple systems and send them to centralized platforms.

Common methods:

- Agents.
- Forwarders.
- APIs.
- Syslog.

### Agent

Software installed on an endpoint to collect or monitor system activity.

### Forwarder

A component responsible for transmitting collected data to another system.

### Syslog

A standard and protocol family commonly used for sending log messages from network devices and Unix-like systems.

## 8.5 Log Normalization

Different systems may use different formats and field names.

Example:

One device may record:

`src_ip`

Another may record:

`sourceAddress`

Normalization maps both fields into a common format.

This makes it easier to search, compare, and correlate events from different sources.

## 8.6 Log Enrichment

Enrichment adds additional information to collected events.

Examples:

- Asset criticality.
- User department.
- Geographic information.
- Threat intelligence.
- Known malicious indicators.

## 8.7 Log Correlation

Correlation connects related events from multiple sources to identify suspicious patterns.

Example:

1. Multiple failed logins.
2. Successful login from an unusual location.
3. Access to sensitive files.
4. Unusual outbound network traffic.

Individually, these events may not prove an attack. Together, they may indicate account compromise.

## 8.8 Time Synchronization

Accurate timestamps are essential for investigations.

Organizations commonly use Network Time Protocol (NTP) to synchronize system clocks.

Analysts should also understand time zones and differences between event time and log ingestion time.

---

# 9. Event Management and Incident Management

## 9.1 Event Management

Event management involves collecting, processing, monitoring, and analyzing events from different systems.

Its purpose is to identify suspicious activity and operational issues.

## 9.2 Incident Management Lifecycle

A common incident response lifecycle includes:

### 1. Identification

Identify a possible security incident.

Sources:

- SIEM alerts.
- EDR alerts.
- IDS/IPS.
- User reports.
- Threat intelligence.

### 2. Classification

Determine the incident type and severity.

Examples:

- Malware infection.
- Phishing.
- Account compromise.
- Data breach.
- DDoS.

### 3. Investigation

Collect evidence and determine:

- What happened?
- When did it happen?
- Which systems are affected?
- Which accounts are involved?
- Is the attacker still active?
- What is the potential impact?

### 4. Containment

Limit the spread and impact of the incident.

Examples:

- Isolate an endpoint.
- Disable a compromised account.
- Block malicious network traffic.
- Restrict access to affected systems.

### 5. Eradication

Remove the threat and its underlying cause.

Examples:

- Remove malware.
- Eliminate persistence.
- Patch vulnerabilities.
- Remove malicious accounts or configurations.

### 6. Recovery

Restore systems and services to normal operation.

Examples:

- Restore clean backups.
- Rebuild compromised systems.
- Re-enable services.
- Monitor for recurring activity.

### 7. Lessons Learned

Review the incident and identify improvements.

Questions:

- How did the attacker gain access?
- Why was the activity not detected earlier?
- Were the response procedures effective?
- What security controls should be improved?

---

# 10. Alert Triage and Investigation

Alert triage is one of the most important Tier 1 responsibilities.

It involves reviewing alerts, validating their context, identifying potential threats, and determining the appropriate next action.

## 10.1 Basic Alert Triage Workflow

### Step 1: Review the Alert

Understand:

- Alert name.
- Description.
- Severity.
- Detection rule.
- Timestamp.
- Affected host.
- Affected user.

### Step 2: Validate the Details

Check:

- Source IP.
- Destination IP.
- Username.
- Hostname.
- Process name.
- File hash.
- Network protocol.
- Event ID.

### Step 3: Understand the Detection

Determine why the security tool generated the alert.

Questions:

- What behavior triggered the rule?
- What condition was detected?
- Is the activity known to be suspicious?
- Could it be legitimate administrative activity?

### Step 4: Collect Context

Review relevant logs and telemetry.

Examples:

- Windows Event Logs.
- Authentication logs.
- EDR telemetry.
- Firewall logs.
- DNS logs.
- Network traffic.
- Process execution information.

### Step 5: Correlate Events

Search for related activity involving:

- The same user.
- The same endpoint.
- The same IP address.
- The same domain.
- The same hash.
- Related processes.

### Step 6: Build a Timeline

Determine the sequence of events.

Example:

| Time | Event |
|---|---|
| 09:00 | Suspicious email received |
| 09:05 | User clicks a URL |
| 09:06 | Browser launches a suspicious process |
| 09:08 | Unusual PowerShell execution |
| 09:10 | EDR generates an alert |

### Step 7: Assess Impact

Identify:

- Affected systems.
- Affected accounts.
- Potential data exposure.
- Possible lateral movement.
- Whether activity is ongoing.

### Step 8: Classify and Escalate

Follow organizational procedures.

If the activity is suspicious, confirmed malicious, or outside Tier 1 authority, escalate it.

### Step 9: Document Findings

Record:

- Alert details.
- Investigation steps.
- Evidence.
- Relevant timestamps.
- Queries performed.
- Conclusions.
- Actions taken.
- Escalation details.

## 10.2 Questions Every SOC Analyst Should Ask

1. What happened?
2. When did it happen?
3. Where did it happen?
4. Which user was involved?
5. Which system was affected?
6. What triggered the alert?
7. Is the activity expected?
8. Are there related events?
9. What is the potential impact?
10. Does the incident require escalation?

## 10.3 True Positive and False Positive

Detection systems do not always produce accurate results.

There are four possible outcomes.

| Outcome | Meaning |
|---|---|
| True Positive | Malicious activity correctly detected |
| False Positive | Benign activity incorrectly detected as malicious |
| True Negative | Benign activity correctly identified as benign |
| False Negative | Malicious activity not detected |

### True Positive Example

An EDR detects and alerts on a confirmed malicious executable.

### False Positive Example

An administrator runs a legitimate script that triggers a suspicious PowerShell detection rule.

### True Negative Example

A firewall allows legitimate traffic without generating an incorrect security alert.

### False Negative Example

An attacker compromises a server without triggering any security detection.

## 10.4 Alert Fatigue

Alert Fatigue occurs when analysts receive excessive alerts, especially repetitive or low-value notifications.

Consequences:

- Reduced attention.
- Slower investigations.
- Missed security incidents.
- Increased analyst workload.
- Poor investigation quality.

Solutions include:

- Detection rule tuning.
- Alert prioritization.
- Better event enrichment.
- Automation.
- Continuous detection improvement.

## 10.5 Escalation

Escalation means transferring an investigation to a more appropriate team or analyst.

Escalate when:

- Malicious activity is confirmed.
- Critical assets are affected.
- The scope is unclear.
- The incident is beyond Tier 1 authority.
- Containment requires additional permissions.
- The incident meets defined severity thresholds.

A good escalation should contain a clear summary, evidence, timeline, affected assets, actions already taken, and outstanding concerns.

---

# 11. SOC Metrics and SLAs

SOC metrics help measure operational performance and security effectiveness.

## 11.1 MTTD — Mean Time to Detect

The average time required to detect a security incident after it begins.

Lower MTTD generally indicates faster detection.

## 11.2 MTTR — Mean Time to Resolve

The course uses MTTR to describe Mean Time to Resolution.

It represents the average time required to resolve an incident.

**Important:** MTTR has multiple meanings in the industry, including Mean Time to Respond and Mean Time to Repair. Always verify the organization's definition.

## 11.3 MTTANA — Mean Time to Attend and Analyze

Measures the average time between alert generation and an analyst beginning to investigate it.

The precise measurement boundaries depend on the organization's metrics definitions.

## 11.4 Incident Detection Rate

Measures the proportion of relevant security incidents detected by the organization.

Example:

If 90 out of 100 known incidents were detected:

Detection Rate = 90%

## 11.5 Other Useful Metrics

- Alert volume.
- False-positive rate.
- Escalation rate.
- SLA compliance.
- Open alert backlog.
- Time to containment.
- Incident resolution time.

Metrics should encourage accurate investigations, not merely fast alert closure.

## 11.6 SLA — Service Level Agreement

An SLA is a formal agreement defining the expected level of service between a service provider and customer.

It may define:

- Monitoring availability.
- Response times.
- Acknowledgement times.
- Incident severity levels.
- Escalation requirements.
- Reporting requirements.

Example:

A critical alert must be acknowledged and investigated within 15 minutes.

Acknowledging an alert does not necessarily mean the incident has been fully resolved.

---

# 12. SIEM — Security Information and Event Management

## 12.1 What Is SIEM?

SIEM is a security platform that collects, normalizes, stores, correlates, and analyzes security event data from multiple sources.

It provides centralized visibility into an organization's security environment.

## 12.2 Main SIEM Functions

### Log Collection

Collects data from:

- Endpoints.
- Servers.
- Firewalls.
- IDS/IPS.
- Applications.
- Authentication systems.
- Cloud platforms.

### Log Normalization

Converts different log formats into consistent fields.

### Event Correlation

Connects related events to identify suspicious patterns.

### Alert Generation

Generates alerts when detection rules or analytics identify potentially malicious behavior.

### Dashboards and Reporting

Provides visual information about security events and SOC performance.

### Threat Intelligence Integration

Enriches events with information about known malicious indicators.

### Historical Investigation

Allows analysts to search historical logs and reconstruct activity.

## 12.3 SIEM Investigation Example

Suppose an account experiences:

1. Multiple failed authentication attempts.
2. A successful login from an unusual location.
3. Access to sensitive files.
4. Unusual outbound network traffic.

The SIEM can correlate these events and generate an alert indicating potential account compromise.

## 12.4 SIEM Limitations

A SIEM is not automatically capable of identifying every attack.

Its effectiveness depends on:

- Log quality.
- Data source coverage.
- Correct parsing.
- Normalization.
- Time synchronization.
- Detection rules.
- Continuous tuning.
- Analyst investigation.

## 12.5 SIEM Platforms

Examples discussed in the course include:

- Splunk.
- IBM QRadar.
- LogRhythm.
- Elastic Security.
- Graylog.
- SolarWinds security and log management products.

The platforms differ in features and implementation, but the core concepts remain similar.

---

# 13. SOAR — Security Orchestration, Automation, and Response

SOAR platforms automate and coordinate security operations.

## 13.1 Main Functions

### Orchestration

Connects multiple security technologies and coordinates their operations.

### Automation

Automates repetitive tasks.

### Response

Supports predefined incident response actions.

## 13.2 Example SOAR Workflow

A SIEM generates an alert for a suspicious IP address.

A SOAR workflow may:

1. Receive the alert.
2. Extract the IP address.
3. Check threat intelligence sources.
4. Search for related activity.
5. Create an incident ticket.
6. Notify the analyst.
7. Request approval for blocking the IP.
8. Execute the approved action.

## 13.3 SIEM vs SOAR

| SIEM | SOAR |
|---|---|
| Collects and analyzes security events | Coordinates and automates workflows |
| Detects suspicious activity | Automates repetitive investigation and response tasks |
| Generates alerts | Executes predefined actions |
| Provides security visibility | Improves operational efficiency |

SIEM and SOAR are complementary technologies.

Automation must include appropriate safeguards and authorization.

---

# 14. Security Monitoring Technologies

## 14.1 IDS — Intrusion Detection System

An IDS monitors network or system activity to identify suspicious behavior.

It generates alerts when potentially malicious activity is detected.

Common detection approaches:

- Signature-based detection.
- Anomaly-based detection.
- Protocol-based detection.

An IDS is generally passive and does not automatically block traffic.

## 14.2 IPS — Intrusion Prevention System

An IPS monitors activity and can actively block or prevent suspicious traffic.

### IDS vs IPS

| IDS | IPS |
|---|---|
| Detects suspicious activity | Detects and can block suspicious activity |
| Primarily generates alerts | Can take preventive action |
| Usually passive | Usually deployed inline or through an enforcement mechanism |

Examples of related technologies include Snort and Suricata, depending on their deployment and configuration.

## 14.3 EDR — Endpoint Detection and Response

EDR focuses on monitoring and protecting endpoint devices.

Examples:

- Windows workstations.
- Linux servers.
- Employee laptops.
- Corporate endpoints.

EDR collects endpoint telemetry such as:

- Process creation.
- Process relationships.
- File modifications.
- Registry changes.
- Network connections.
- User activity.
- Suspicious execution behavior.

EDR may support:

- Endpoint isolation.
- Process termination.
- File quarantine.
- Threat investigation.
- Incident response.

### Example

An employee opens an attachment.

The attachment launches an unusual child process, which executes PowerShell and establishes an external network connection.

EDR can record this process activity and generate an alert.

## 14.4 UEBA — User and Entity Behavior Analytics

UEBA analyzes normal behavior patterns associated with users and devices.

It identifies unusual behavior that may indicate compromise.

Examples:

- A user logs in at an unusual time.
- A service account accesses unexpected resources.
- An endpoint communicates with unusual destinations.
- An account downloads an unusually large amount of data.

An unusual event does not automatically indicate malicious activity.

## 14.5 NSM — Network Security Monitoring

NSM focuses on collecting and analyzing network activity to identify threats.

Capabilities include:

- Packet capture.
- Network traffic analysis.
- Protocol analysis.
- Behavioral analysis.
- Anomaly detection.
- Signature-based detection.

Tools mentioned in the course include:

- Wireshark.
- Zeek.
- Snort.
- Suricata.

Network monitoring can be integrated with SIEM for centralized correlation.

## 14.6 Firewalls

A firewall controls network traffic according to security rules.

### Traditional Network Firewall

May filter traffic using:

- Source IP.
- Destination IP.
- Ports.
- Protocols.
- Connection state.

### Next-Generation Firewall (NGFW)

May provide:

- Application awareness.
- User awareness.
- Advanced traffic inspection.
- Integrated threat prevention.

### WAF — Web Application Firewall

A WAF protects web applications by inspecting HTTP and HTTPS traffic.

It can help detect or block:

- SQL Injection.
- Cross-Site Scripting (XSS).
- Malicious HTTP requests.
- Other application-layer attacks.

A WAF complements secure application development; it does not replace it.

---

# 15. Threat Intelligence

## 15.1 What Is Threat Intelligence?

Threat Intelligence is analyzed information about cyber threats that helps organizations make informed security decisions.

It can provide information about:

- Threat actors.
- Malware.
- Attack campaigns.
- IOCs.
- TTPs.
- Malicious infrastructure.
- Emerging vulnerabilities.

## 15.2 Threat Intelligence Sources

### OSINT

Open-Source Intelligence collected from publicly available information.

Examples:

- Security research.
- Public reports.
- Security blogs.
- Public malware repositories.
- Community threat feeds.

### Commercial Intelligence

Information provided by paid cybersecurity intelligence providers.

### Government Intelligence

Threat information shared by government agencies.

### Information-Sharing Communities

Organizations and security professionals exchange threat information to improve collective defense.

## 15.3 IOC Enrichment

Enrichment adds additional context to indicators.

Example:

An analyst discovers a suspicious IP address in firewall logs.

They investigate it using threat intelligence sources to determine whether it is associated with:

- Known malware.
- Command-and-control infrastructure.
- Malicious campaigns.
- Suspicious hosting activity.

An IOC match must still be validated.

## 15.4 Threat Intelligence Platforms

Platforms aggregate, organize, analyze, and distribute threat intelligence.

Examples mentioned in the course:

- MISP.
- OpenCTI.
- Maltego.
- Recorded Future.

## 15.5 MITRE ATT&CK

MITRE ATT&CK is a knowledge base describing adversary tactics and techniques based on observed behavior.

It helps SOC teams:

- Understand attacker behavior.
- Map observed activity to techniques.
- Develop detection rules.
- Identify monitoring gaps.
- Support threat hunting.
- Improve security coverage.

ATT&CK is a knowledge framework, not a SIEM or detection product.

---

# 16. Vulnerability Management

Vulnerability Management is the ongoing process of identifying, assessing, prioritizing, and addressing security weaknesses.

## Main Stages

1. Asset discovery.
2. Vulnerability scanning.
3. Finding validation.
4. Risk assessment.
5. Prioritization.
6. Remediation.
7. Verification.
8. Continuous monitoring.

### Example

A vulnerability scanner identifies an outdated service running on a public-facing server.

The security team evaluates:

- Vulnerability severity.
- Exploit availability.
- Internet exposure.
- Asset importance.
- Potential business impact.

The team then prioritizes remediation.

A vulnerability score alone does not determine the organization's actual risk.

---

# 17. Digital Forensics

## 17.1 What Is Digital Forensics?

Digital Forensics involves collecting, preserving, analyzing, and interpreting digital evidence.

It helps investigators understand what happened during a security incident.

## 17.2 Common Forensic Areas

### Disk Forensics

Examines storage devices and file systems.

Investigators may analyze:

- Files.
- Metadata.
- Deleted files.
- File timestamps.
- Application artifacts.

### Memory Forensics

Examines RAM to identify:

- Running processes.
- Loaded modules.
- Network connections.
- Injected code.
- Suspicious memory regions.

### Windows Registry Forensics

Examines Windows Registry artifacts for:

- User activity.
- System configuration.
- Persistence mechanisms.
- Application execution evidence.

### Network Forensics

Examines network traffic and communication records.

Examples:

- Packet captures.
- DNS requests.
- HTTP connections.
- Network logs.

### Timeline Analysis

Correlates timestamps and artifacts to reconstruct the sequence of events.

## 17.3 Chain of Custody

Chain of Custody is the documented history of evidence handling.

It records:

- Who collected the evidence.
- When it was collected.
- Who accessed it.
- Where it was stored.
- Whether it was transferred.
- What actions were performed.

Evidence integrity is essential.

Hashing can help verify that forensic evidence has not changed.

## 17.4 Forensics Tools

Examples mentioned in the course:

- Autopsy.
- Volatility.
- EnCase.
- KAPE.
- Wireshark.

---

# 18. Malware Analysis

## 18.1 What Is Malware Analysis?

Malware Analysis is the process of examining malicious software to understand its functionality, behavior, and impact.

It helps analysts identify:

- Malware capabilities.
- Persistence mechanisms.
- Network communication.
- File modifications.
- System modifications.
- IOCs.

## 18.2 Static Analysis

Static analysis examines a file without executing it.

Common activities:

- File identification.
- Hash calculation.
- String extraction.
- Metadata inspection.
- Import analysis.
- PE header inspection.
- Code analysis.

## 18.3 Dynamic Analysis

Dynamic analysis observes a malware sample while it executes in a controlled environment.

Analysts monitor:

- Process creation.
- File changes.
- Registry modifications.
- Network activity.
- DNS requests.
- Persistence.
- Memory behavior.

## 18.4 Malware Analysis Safety

Unknown malware samples must only be handled in controlled and isolated environments.

Never execute suspicious malware on a personal or production system.

Use appropriate isolation, snapshots, and network restrictions.

---

# 19. Common Cybersecurity Threats

## 19.1 Social Engineering

Social Engineering manipulates people into revealing information, providing access, or performing actions that compromise security.

Example:

An attacker impersonates an IT employee and requests a user's credentials.

## 19.2 Phishing

Phishing uses deceptive communications to trick users into:

- Revealing credentials.
- Opening malicious attachments.
- Visiting malicious websites.
- Executing malicious files.

### Common Types

**Spear Phishing:** Targeted phishing aimed at specific individuals.

**Whaling:** Phishing targeting executives or senior employees.

**Vishing:** Voice-based phishing.

**Smishing:** SMS-based phishing.

**Quishing:** Phishing using malicious QR codes.

### Phishing Investigation Artifacts

A SOC analyst may collect:

- Sender address.
- Recipient address.
- Email headers.
- Sender domain.
- URLs.
- Attachments.
- File hashes.
- Mailbox information.
- User interaction details.

## 19.3 Worms

A Worm is malware capable of self-replication and spreading between systems.

Unlike a typical Trojan, a worm can spread without requiring the same level of user interaction.

Examples discussed in the course:

- Stuxnet.
- Blaster.
- WannaCry.

WannaCry combined ransomware functionality with worm-like propagation.

## 19.4 Spyware

Spyware secretly monitors users or systems and collects information.

Examples of activities:

- Keylogging.
- Screen capture.
- Browser monitoring.
- Information collection.
- Data transmission.

## 19.5 Adware

Adware displays unwanted advertisements.

Some adware is merely intrusive, while other forms may create security and privacy risks.

## 19.6 Trojan

A Trojan disguises itself as legitimate software to trick users into executing it.

It may:

- Install additional malware.
- Steal information.
- Create unauthorized access.
- Modify system settings.

### RAT — Remote Access Trojan

A RAT provides remote access or control over an infected system.

## 19.7 Ransomware

Ransomware denies access to data or systems, commonly through encryption, and demands payment.

Typical attack stages:

1. Initial access.
2. Execution.
3. System discovery.
4. Data collection or exfiltration.
5. File encryption or disruption.
6. Ransom demand.

Paying a ransom does not guarantee recovery.

### Defensive Measures

- Regular backups.
- MFA.
- Endpoint monitoring.
- Network segmentation.
- Patch management.
- Least privilege.
- Incident response planning.

## 19.8 Botnets

A Botnet is a collection of compromised devices controlled by an attacker.

Compromised devices are often called bots or zombies.

Botnets may be used for:

- DDoS attacks.
- Spam distribution.
- Malware delivery.
- Credential attacks.
- Cryptocurrency mining.

## 19.9 Fileless Malware

Fileless Malware primarily uses memory, scripts, or legitimate system tools rather than relying on traditional malicious files stored on disk.

Examples of abused technologies:

- PowerShell.
- Windows Management Instrumentation (WMI).
- Legitimate administrative utilities.
- In-memory code execution.

### Living off the Land (LotL)

Living off the Land refers to abusing legitimate tools already available within an operating system.

This can make detection more difficult because the tools themselves may be legitimate.

Fileless malware can still leave evidence in memory, logs, process activity, and network telemetry.

## 19.10 Identity Theft and Account Compromise

Identity theft involves unauthorized use of someone's identity information or credentials.

Common techniques:

- Phishing.
- Password guessing.
- Credential stuffing.
- Social engineering.
- Information-stealing malware.

### Credential Stuffing

Credential stuffing uses credentials obtained from one breach to attempt access to other services.

It is especially effective when users reuse passwords.

### Possible Indicators

- Unusual login locations.
- Multiple failed login attempts.
- Successful login after repeated failures.
- New MFA configurations.
- Suspicious mailbox rules.
- Unexpected account permissions.
- Unusual data access.

## 19.11 Insider Threats

An Insider Threat involves risk from someone with legitimate organizational access.

Types:

**Malicious Insider:** Intentionally abuses access.

**Careless Insider:** Accidentally exposes information or creates security weaknesses.

**Compromised Insider:** An attacker abuses a legitimate user's compromised account.

## 19.12 Advanced Persistent Threats (APTs)

An Advanced Persistent Threat generally refers to a capable and organized threat actor or campaign that performs targeted operations and may maintain access over an extended period.

Common characteristics:

- Advanced capabilities.
- Targeted attacks.
- Persistence.
- Strategic objectives.
- Long-term access attempts.

Potential objectives:

- Espionage.
- Intellectual property theft.
- Data theft.
- Disruption.

MITRE ATT&CK can help analysts understand the techniques associated with reported threat groups.

## 19.13 DoS and DDoS

### DoS — Denial of Service

Attempts to make a service unavailable by exhausting resources or disrupting normal operation.

### DDoS — Distributed Denial of Service

Uses multiple sources or compromised devices to overwhelm a target.

The main difference is the distributed nature of the attack.

## 19.14 Data Breach

A Data Breach occurs when sensitive or confidential information is accessed, disclosed, or stolen without authorization.

Possible causes:

- Cyberattacks.
- Insider threats.
- Misconfigured cloud storage.
- Human error.
- Weak access controls.

Consequences may include financial loss, regulatory penalties, and reputational damage.

## 19.15 Zero-Day Vulnerabilities

A Zero-Day Vulnerability is a software weakness for which an effective vendor fix is not yet available when it is exploited or becomes known.

Organizations may use temporary compensating controls until a patch is available.

Examples of major vulnerabilities discussed in the course include:

- Heartbleed.
- Shellshock.
- Log4Shell.

The exact classification of these historical vulnerabilities as zero-days depends on the timeline and context.

## 19.16 Supply Chain Attacks

A Supply Chain Attack compromises a trusted supplier, software component, service provider, or update mechanism to affect downstream customers.

These attacks are difficult to detect because the compromised component may appear legitimate.

Defensive measures:

- Vendor risk assessment.
- Software inventory.
- Secure update procedures.
- Code signing validation.
- Least privilege.
- Continuous monitoring.

---

# 20. Practical SOC Investigation Workflow

This section connects the previous concepts into a realistic Tier 1 investigation.

## Scenario: Suspicious Email and PowerShell Execution

An employee receives a suspicious email.

Shortly afterward:

- An unusual login occurs.
- EDR detects suspicious PowerShell execution.
- The endpoint establishes an unexpected network connection.
- SIEM generates an alert.

### Investigation

**Step 1 — Email Investigation**

Collect:

- Sender.
- Recipient.
- Subject.
- Email headers.
- URLs.
- Attachments.
- File hashes.

**Step 2 — Authentication Investigation**

Review:

- Login time.
- Source IP.
- Geographic information.
- Authentication method.
- MFA result.
- Failed login attempts.
- Account changes.

**Step 3 — Endpoint Investigation**

Review:

- Process tree.
- Parent process.
- Child processes.
- Command-line arguments.
- File modifications.
- Registry changes.
- Network connections.

**Step 4 — SIEM Correlation**

Search for related events involving:

- The affected user.
- The affected host.
- Suspicious IP addresses.
- Domains.
- File hashes.
- Process names.

**Step 5 — Build a Timeline**

Determine the sequence of events and identify whether the activity is connected.

**Step 6 — Assess Scope**

Determine:

- Whether the account is compromised.
- Whether the endpoint is infected.
- Whether other systems are affected.
- Whether data may have been accessed or exfiltrated.

**Step 7 — Escalation**

If compromise is suspected or confirmed, escalate according to the organization's procedures.

**Step 8 — Documentation**

Record evidence, findings, timestamps, investigation steps, and recommended next actions.

---

# 21. Essential SOC Glossary

| Abbreviation | Full Term |
|---|---|
| SOC | Security Operations Center |
| SIEM | Security Information and Event Management |
| SOAR | Security Orchestration, Automation, and Response |
| EDR | Endpoint Detection and Response |
| IDS | Intrusion Detection System |
| IPS | Intrusion Prevention System |
| NSM | Network Security Monitoring |
| WAF | Web Application Firewall |
| UEBA | User and Entity Behavior Analytics |
| IOC | Indicator of Compromise |
| TTP | Tactics, Techniques, and Procedures |
| OSINT | Open-Source Intelligence |
| APT | Advanced Persistent Threat |
| DoS | Denial of Service |
| DDoS | Distributed Denial of Service |
| RAT | Remote Access Trojan |
| MFA | Multi-Factor Authentication |
| SLA | Service Level Agreement |
| MTTD | Mean Time to Detect |
| MTTR | Mean Time to Resolve/Repair/Respond |
| MTTANA | Mean Time to Attend and Analyze |
| FP | False Positive |
| FN | False Negative |
| TP | True Positive |
| TN | True Negative |
| LotL | Living off the Land |
| WMI | Windows Management Instrumentation |
| NTP | Network Time Protocol |
| MSSP | Managed Security Service Provider |

---

# 22. Tier 1 SOC Analyst — Study Checklist

Use this checklist to evaluate your understanding.

## SOC Fundamentals

- [ ] Explain what a SOC is.
- [ ] Explain why organizations need a SOC.
- [ ] Describe the three pillars of a SOC.
- [ ] Compare Internal, Managed, and Hybrid SOC models.
- [ ] Explain Tier 1, Tier 2, and Tier 3 responsibilities.
- [ ] Describe the responsibilities of a Threat Hunter.
- [ ] Explain the role of a Threat Intelligence Analyst.

## Security Fundamentals

- [ ] Explain the CIA Triad.
- [ ] Distinguish an asset, threat, vulnerability, exploit, and risk.
- [ ] Distinguish an event, alert, and incident.
- [ ] Explain what an IOC is.
- [ ] Explain TTPs.
- [ ] Describe Defense in Depth.
- [ ] Explain security control categories.
- [ ] Describe the four risk treatment strategies.

## Logs and Monitoring

- [ ] Identify common log sources.
- [ ] Explain common log fields.
- [ ] Explain log collection.
- [ ] Understand agents and forwarders.
- [ ] Explain Syslog.
- [ ] Understand normalization.
- [ ] Understand enrichment.
- [ ] Explain event correlation.
- [ ] Understand the importance of time synchronization.

## Incident Response

- [ ] Explain the incident response lifecycle.
- [ ] Distinguish severity from priority.
- [ ] Explain the alert triage workflow.
- [ ] Identify evidence needed during investigations.
- [ ] Understand true positives and false positives.
- [ ] Explain true negatives and false negatives.
- [ ] Understand alert fatigue.
- [ ] Know when to escalate.
- [ ] Document investigation findings.

## SOC Technologies

- [ ] Explain SIEM.
- [ ] Explain SOAR.
- [ ] Distinguish SIEM from SOAR.
- [ ] Distinguish IDS from IPS.
- [ ] Explain EDR.
- [ ] Explain UEBA.
- [ ] Understand Network Security Monitoring.
- [ ] Explain firewalls and WAF.
- [ ] Understand threat intelligence platforms.

## Advanced Security Concepts

- [ ] Explain vulnerability management.
- [ ] Understand digital forensics.
- [ ] Explain chain of custody.
- [ ] Distinguish static from dynamic malware analysis.
- [ ] Understand common malware categories.
- [ ] Explain phishing investigation.
- [ ] Understand account compromise.
- [ ] Explain insider threats.
- [ ] Understand APTs and TTPs.
- [ ] Explain MITRE ATT&CK.

---

# 23. Recommended Approach to Studying This Material

Do not memorize every definition without understanding its practical meaning.

For each topic, use this learning sequence:

### 1. Understand

Read the topic and understand what it means.

### 2. Explain

Close the notes and explain the concept in your own words.

### 3. Apply

Think of a practical SOC example.

### 4. Investigate

Ask yourself what evidence a SOC analyst would collect.

### 5. Communicate

Explain your findings as if you were reporting to a senior analyst.

### 6. Review

Revisit the topic later without looking at the notes.

## A Useful SOC Investigation Answer Structure

When explaining how you would investigate an alert, use this structure:

1. Identify the alert and understand its detection logic.
2. Validate the affected user, host, and timestamp.
3. Collect relevant logs and telemetry.
4. Correlate related events.
5. Build a timeline.
6. Assess scope and impact.
7. Document findings.
8. Escalate or take authorized action.

### Example Interview Answer

"If I receive a suspicious security alert, I would first validate the alert and identify the affected user and system. Then I would review the relevant logs and endpoint or network telemetry to understand what happened. I would correlate related events, assess the potential impact, document my findings, and escalate the incident if necessary according to the organization's procedures."

---

**Final Study Principle**

A good SOC Analyst does not simply identify suspicious alerts. A good analyst understands the evidence, investigates the context, explains the findings, recognizes limitations, and knows when to escalate.

The objective is to develop investigation skills and security reasoning, not just familiarity with security tools.
