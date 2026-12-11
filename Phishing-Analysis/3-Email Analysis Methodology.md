# Email Analysis Methodology
## A Structured Approach to Phishing Email Investigation

## 1. Introduction

Email analysis is a fundamental activity in Security Operations Center (SOC) operations, particularly when investigating suspected phishing emails.

Effective email analysis requires a **structured and repeatable methodology** that can be applied across different situations, regardless of which tools are available.

The objective is to:

- Identify potentially malicious emails.
- Assess their threat level and potential impact.
- Investigate sender authenticity and email content.
- Analyze URLs and attachments.
- Determine whether the email is part of a broader campaign.
- Apply appropriate defensive measures.
- Document findings and communicate the investigation results.

A consistent methodology helps analysts make accurate decisions and ensures that investigations can be repeated and reviewed by other analysts.

---

# 2. Email Analysis Workflow

The methodology consists of the following stages:

1. Initial Triage
2. Email Header Examination
3. Sender Examination
4. Email Content Examination
5. URL and Web Artifact Analysis
6. Attachment Analysis
7. Holistic and Organizational Analysis
8. Defensive Measures
9. Documentation and Reporting

**Important:** Documentation should be maintained throughout the investigation, not only at the final stage.

---

# 3. Initial Triage

## 3.1 What Is Email Triage?

Initial triage is the first step when receiving a suspected phishing email.

Its purpose is to quickly assess the potential threat level and determine the appropriate priority for further investigation.

During triage, the analyst identifies important email attributes and suspicious indicators.

## 3.2 What Should Be Examined?

| Attribute | Description |
|---|---|
| Sender | Who sent the email? |
| Subject Line | Does the subject contain suspicious or urgent language? |
| Recipients | Who received the email? |
| Urgency Indicators | Does the message pressure the recipient to act quickly? |
| Attachments | Does the email contain unexpected files? |
| Embedded URLs | Does the email contain suspicious links? |
| Potential Impact | Could the email affect an individual or multiple employees? |

## 3.3 Prioritization

Triage helps determine:

- The potential impact of the email.
- The urgency of the investigation.
- The appropriate response level.
- How to allocate investigation resources.

### Example

Consider two reported emails:

**Email A:**
- Appears to be ordinary spam.
- Sent to one employee.
- Contains no obvious malicious attachment.

**Email B:**
- Contains a suspicious attachment.
- Sent to multiple executives.
- May represent a targeted phishing campaign.

Email B may require higher investigation priority because of its potential organizational impact.

**Key takeaway:** An analyst should prioritize investigations based on potential impact and risk, rather than treating every reported email equally.

---

# 4. Email Header Examination

## 4.1 What Is an Email Header?

An email header contains metadata that provides information about the message and its transmission.

It can help analysts investigate the email's origin, routing path, sender information, and authentication results.

## 4.2 What Should Be Examined?

| Header Information | Investigation Purpose |
|---|---|
| Received | Understand the email's routing path. |
| From | Identify the displayed sender address. |
| Return-Path | Examine the address used for handling delivery failures. |
| Reply-To | Identify where replies are directed. |
| Message-ID | Examine the message identifier and its domain. |
| Authentication-Results | Review SPF, DKIM, and DMARC results. |
| Received IP | Identify mail servers involved in message delivery. |

The exact headers available depend on the email service and message.

## 4.3 Email Routing Path

The `Received` headers can help reconstruct the path an email took through mail servers.

Analysts can examine:

- The servers that handled the message.
- The IP addresses involved.
- The order of message delivery.
- Unexpected or suspicious routing information.

Received headers are generally added by receiving mail servers. Analysts should interpret them carefully and prioritize headers added by trusted infrastructure.

## 4.4 Identifying Suspicious Header Information

Potential warning signs include:

- Unexpected sending infrastructure.
- Inconsistent sender information.
- Suspicious or unrelated domains.
- Unusual routing paths.
- Authentication failures.
- Possible sender spoofing.

**Important:** A suspicious-looking header does not automatically prove that an email is malicious. It must be evaluated alongside other evidence.

---

# 5. Sender Examination

## 5.1 Verifying Sender Identity

The purpose of sender examination is to determine whether the sender is legitimate and whether the email actually originated from the claimed organization.

For example:

An email claims to come from Microsoft.

The analyst should investigate whether:

- The sender domain belongs to Microsoft(Microsoft is an example).
- The sending infrastructure is consistent with the claimed organization.
- The email passed relevant authentication checks.
- The sender address contains suspicious modifications.

## 5.2 Domain Verification

Domain verification helps determine whether the sender is associated with the organization they claim to represent.

Possible investigation techniques include:

- Domain inspection.
- WHOIS lookups.
- DNS lookups.
- Reverse DNS lookups.
- Examination of sending IP addresses.
- Comparison with known legitimate infrastructure.

### Reverse DNS Lookup

Reverse DNS (rDNS) attempts to identify the hostname associated with an IP address.

It can provide additional context about the sending server.

However, reverse DNS alone does not establish that a server is trustworthy or owned by the claimed organization.

## 5.3 Email Authentication

Three important email authentication mechanisms are:

| Mechanism | Full Name | Purpose |
|---|---|---|
| SPF | Sender Policy Framework | Identifies authorized sending servers for a domain. |
| DKIM | DomainKeys Identified Mail | Uses a digital signature to verify message integrity and domain association. |
| DMARC | Domain-based Message Authentication, Reporting, and Conformance | Defines how receivers should handle messages that fail domain authentication alignment and provides reporting. |

These mechanisms help detect certain forms of email spoofing and domain abuse.

**Important:** Passing SPF, DKIM, or DMARC does not automatically mean an email is safe.

For example:
- An attacker may compromise a legitimate email account.
- A malicious email may originate from an authenticated domain.
- A legitimate sending service may be abused to distribute phishing messages.

Authentication results must always be considered alongside the message content, URLs, attachments, and organizational context.

---

# 6. Email Content Examination

## 6.1 What Is Content Examination?

Content examination involves analyzing the email body to identify suspicious language, social engineering techniques, and potentially malicious requests.

The goal is to determine whether the message attempts to manipulate the recipient into performing an unsafe action.

## 6.2 Common Warning Signs

| Indicator | Explanation |
|---|---|
| Grammatical Errors | Unusual grammar or spelling mistakes. |
| Generic Greetings | Greetings such as "Dear Customer" instead of the recipient's name. |
| Awkward Language | Unnatural or unusual wording. |
| Urgency | Pressure to act immediately. |
| Authority | Impersonation of executives or trusted organizations. |
| Trust | Attempts to establish false credibility. |
| Scarcity | Claims that an offer or opportunity is limited. |
| Sensitive Information Requests | Requests for passwords, financial details, or personal information. |
| Suspicious Call to Action | Instructions to click a link, open an attachment, or provide information. |

## 6.3 Social Engineering Techniques

Phishing emails commonly exploit psychological triggers.

### Urgency

The attacker creates pressure to make the victim act quickly.

Example:

"Your account will be suspended within 24 hours."

### Authority

The attacker impersonates a trusted authority figure.

Example:

"Your CEO requires you to complete this payment immediately."

### Trust

The attacker impersonates a familiar organization or service.

Example:

A message pretending to come from a company's IT department.

### Scarcity

The attacker creates a sense of limited availability.

Example:

"Your exclusive offer expires today."

## 6.4 Why Content Examination Is Not Enough

A phishing email may contain:

- Correct grammar.
- Professional formatting.
- A convincing company logo.
- A realistic signature.
- Legitimate-looking sender information.

Therefore, the absence of obvious warning signs does not prove that an email is legitimate.

**Key takeaway:** Content examination is one part of a broader investigation methodology.

---

# 7. URL and Web Artifact Analysis

## 7.1 Why Analyze URLs?

URLs embedded in suspicious emails must be investigated to determine:

- Whether the destination is legitimate.
- Whether the domain is suspicious.
- Whether the link redirects to another destination.
- Whether the URL is associated with phishing or malware.
- What risk may result from accessing the destination.

## 7.2 Common URL Investigation Techniques

### URL Parsing

URL parsing involves examining the individual components of a URL.

For example:

`https://login.example.com/account`

An analyst may examine:

- Protocol: HTTPS
- Hostname: login.example.com
- Domain: example.com
- Path: /account

The analyst should distinguish the actual registered domain from misleading subdomains.

### URL Detonation

URL detonation involves safely opening or executing a URL in an isolated analysis environment to observe its behavior.

It may reveal:

- Redirects.
- Suspicious downloads.
- Phishing pages.
- Credential-harvesting behavior.
- Connections to suspicious infrastructure.

### URL Scanning

URL scanning uses security services and analysis tools to evaluate URLs against known threats and suspicious indicators.

### Domain Reputation Checks

Domain reputation checks help determine whether a domain has previously been associated with:

- Phishing.
- Malware distribution.
- Spam.
- Other suspicious activities.

## 7.3 Shortened URLs

Shortened URLs hide the original destination.

For example:

`https://short.example/abc123`

The analyst should investigate the final destination before considering the link safe.

**Never access suspicious URLs directly from your normal workstation.** Use an appropriate isolated analysis environment.

---

# 8. Email Attachment Analysis

## 8.1 Why Analyze Attachments?

Email attachments may contain malicious files designed to execute malware, exploit vulnerabilities, or trick users into running harmful content.

Attachments should be investigated even when the email itself appears legitimate.

## 8.2 Common Attachment Analysis Techniques

### 1. File Signature Analysis

File signature analysis examines the actual file structure and identifying bytes.

It helps determine whether the file type matches its extension.

For example, a file named:

`invoice.pdf`

may not actually be a PDF file.

### 2. File Hashing

A file hash is a unique-looking value calculated from the file's contents.

Common hashing algorithms include:

- MD5
- SHA-1
- SHA-256

Hashes can be used to identify files and search malware databases for known samples.

Example:

```bash
sha256sum suspicious_file
```

### 3. Malware Database Lookup

After safely extracting a file hash, the analyst can search malware intelligence databases to determine whether the sample is already known.

A known malicious hash can provide useful evidence.

However, an unknown hash does not mean the file is safe.

### 4. Sandboxing

Sandboxing involves executing a suspicious file inside an isolated environment to observe its behavior.

A sandbox may reveal:

- Processes created by the file.
- Files created or modified.
- Registry modifications.
- Network connections.
- DNS requests.
- Other suspicious behavior.

### 5. Behavioral Analysis

Behavioral analysis focuses on what the file does when executed.

The analyst investigates whether the file performs suspicious activities such as:

- Creating unexpected processes.
- Modifying system configuration.
- Establishing network connections.
- Attempting persistence.
- Accessing sensitive information.

## 8.3 Manual and Automated Analysis

Attachment analysis can involve both manual and automated techniques.

| Analysis Type | Description |
|---|---|
| Manual Analysis | The analyst examines the file using specialized tools. |
| Automated Analysis | Security tools or sandboxes examine the file automatically. |

Both approaches can provide valuable evidence.

**Important:** Never execute suspicious attachments on a production workstation or your primary operating system.

---

# 9. Holistic and Organizational Analysis

## 9.1 What Is Holistic Analysis?

Holistic analysis means examining the suspected phishing email within the broader organizational security context.

The analyst should not investigate the email as an isolated event only.

Instead, they should determine whether the email is connected to other incidents or similar attempts across the organization.

## 9.2 What Should Be Investigated?

- Previous security incidents.
- Similar reported phishing emails.
- Recurring sender addresses.
- Repeated suspicious domains.
- Common URLs or attachments.
- Shared indicators of compromise (IOCs).
- Other employees who may have received the same message.

## 9.3 Ticket System Investigation

The analyst can search the organization's ticket management system for previously reported emails.

This may help identify:

- Repeated phishing campaigns.
- Similar attacker techniques.
- Previously identified malicious domains.
- Other affected employees.
- Existing defensive measures.

## 9.4 Threat Hunting

Threat hunting can be performed using the artifacts identified during the email investigation.

For example, if an analyst identifies a suspicious sender domain, they may search the organization's email system for other messages from that domain.

Other useful indicators include:

- Sender addresses.
- Sending IP addresses.
- URLs.
- File hashes.
- Attachment names.
- Suspicious subjects.

### Example

An employee reports an email containing a suspicious URL.

The analyst identifies the domain as malicious and searches the organization's email environment for other messages containing the same domain.

The investigation discovers that several employees received similar emails.

This changes the investigation from an individual email report into a broader organizational security incident.

## 9.5 Why This Stage Matters

Holistic analysis helps organizations:

- Determine the scope of an attack.
- Identify additional affected users.
- Detect recurring campaigns.
- Identify common attacker techniques.
- Improve defensive controls.
- Respond proactively to similar threats.

---

# 10. Defensive Measures

After identifying and assessing a phishing attempt, the organization should apply appropriate defensive measures.

The course divides these measures into two main categories:

1. Reactive Defense Measures
2. Proactive Defense Measures

## 10.1 Reactive Defense Measures

Reactive measures are actions taken in response to an identified security incident.

They may include:

- Initiating incident response procedures.
- Containing the affected account or system.
- Mitigating the impact.
- Remediating the incident.
- Reviewing account activity.
- Changing compromised credentials.
- Rotating compromised keys or tokens.
- Performing a full system scan.
- Reimaging a system when required by the investigation.

### Example: Successful Credential Phishing

An employee receives a phishing email and enters their credentials into a fake login page.

The SOC analyst should consider:

1. Initiating the incident response process.
2. Temporarily disabling or restricting the compromised account when appropriate.
3. Resetting the user's credentials.
4. Revoking active sessions and rotating exposed tokens or keys where applicable.
5. Reviewing login history and account activity.
6. Investigating possible unauthorized access.
7. Determining whether additional systems or accounts were affected.

The exact response depends on the investigation findings and the organization's incident response procedures.

## 10.2 Proactive Defense Measures

Proactive measures aim to reduce the likelihood and impact of future phishing attacks.

Examples include:

| Defensive Measure | Purpose |
|---|---|
| Email Filtering | Detect and block suspicious emails. |
| DNS Blacklisting | Prevent access to known malicious domains. |
| Endpoint Protection | Detect and prevent malicious activity on endpoints. |
| IOC-Based Blocking | Use identified indicators to improve detection and prevention. |
| User Awareness Training | Teach employees how to identify suspicious emails. |
| Reporting Guidelines | Help employees report suspected phishing quickly. |

## 10.3 Reactive vs. Proactive Defense

| Reactive Defense | Proactive Defense |
|---|---|
| Responds to an identified incident. | Reduces future risk. |
| Focuses on containment and remediation. | Focuses on prevention and preparation. |
| Example: Reset compromised credentials. | Example: Improve email filtering. |
| Example: Investigate unauthorized logins. | Example: Block known malicious domains. |

Both approaches are important for an effective security program.

---

# 11. Documentation and Reporting

## 11.1 Why Is Documentation Important?

Documentation is not simply the final step of an investigation.

It should be maintained throughout every stage.

Analysts should record:

- Investigation activities.
- Collected artifacts.
- Sender information.
- Header analysis findings.
- URL investigation results.
- Attachment analysis results.
- Identified IOCs.
- Defensive actions.
- Investigation decisions.
- Final verdict.

## 11.2 Ticket Management

As the investigation progresses, the analyst should continuously update the relevant ticket.

A ticket should provide enough information for another analyst to understand the investigation and reach the same conclusion.

## 11.3 Why Accurate Documentation Matters

Consider this situation:

Six months after an investigation, a stakeholder asks why the SOC blocked a particular domain or sender address.

The analyst should be able to review the ticket and explain:

- What was detected.
- Why it was considered suspicious.
- What evidence was collected.
- What actions were performed.
- Why those actions were justified.

Documentation also helps other analysts continue the investigation without repeating unnecessary work.

## 11.4 Closing the Investigation

Before closing the ticket, the analyst should:

1. Ensure the investigation findings are documented.
2. Record the final verdict.
3. Document defensive actions.
4. Update the ticket status.
5. Communicate the result to the reporting user when required.
6. Ensure that unresolved risks or follow-up actions are properly assigned.

---

# 12. Practical SOC Email Investigation Checklist

The following checklist summarizes the complete methodology.

## Stage 1: Initial Triage

- [ ] Identify the sender.
- [ ] Review the subject line.
- [ ] Identify recipients.
- [ ] Look for urgency indicators.
- [ ] Identify suspicious URLs.
- [ ] Identify attachments.
- [ ] Assess potential impact and prioritize the investigation.

## Stage 2: Header Examination

- [ ] Extract the email headers.
- [ ] Review the Received fields.
- [ ] Examine sending IP addresses.
- [ ] Review Message-ID.
- [ ] Examine Return-Path and Reply-To.
- [ ] Identify suspicious routing information.

## Stage 3: Sender Examination

- [ ] Verify the sender domain.
- [ ] Examine the sending infrastructure.
- [ ] Perform DNS or reverse DNS lookups where useful.
- [ ] Review SPF results.
- [ ] Review DKIM results.
- [ ] Review DMARC results.
- [ ] Investigate possible spoofing.

## Stage 4: Content Examination

- [ ] Review the email body.
- [ ] Identify grammatical or language anomalies.
- [ ] Look for generic greetings.
- [ ] Identify urgency or authority tactics.
- [ ] Identify requests for sensitive information.
- [ ] Examine suspicious calls to action.

## Stage 5: URL Analysis

- [ ] Extract all URLs.
- [ ] Parse URL components.
- [ ] Identify the actual destination domain.
- [ ] Investigate shortened URLs.
- [ ] Examine redirects safely.
- [ ] Check domain reputation.
- [ ] Record suspicious URLs as IOCs.

## Stage 6: Attachment Analysis

- [ ] Extract attachments safely.
- [ ] Verify file signatures.
- [ ] Calculate SHA-256 hashes.
- [ ] Search available malware databases.
- [ ] Perform static analysis where appropriate.
- [ ] Perform sandbox analysis when required.
- [ ] Record suspicious file hashes.

## Stage 7: Organizational Analysis

- [ ] Search for similar reported emails.
- [ ] Identify other affected recipients.
- [ ] Search for related IOCs.
- [ ] Investigate previous incidents.
- [ ] Determine the scope of the campaign.
- [ ] Consider threat hunting across the organization.

## Stage 8: Defensive Measures

- [ ] Initiate incident response if required.
- [ ] Contain compromised accounts or systems.
- [ ] Reset exposed credentials.
- [ ] Revoke sessions or rotate exposed secrets where necessary.
- [ ] Block confirmed malicious indicators.
- [ ] Improve detection and prevention controls.
- [ ] Notify or educate affected users.

## Stage 9: Documentation

- [ ] Record all findings.
- [ ] Record collected IOCs.
- [ ] Document investigation decisions.
- [ ] Document defensive actions.
- [ ] Update the ticket.
- [ ] Communicate the final verdict.
- [ ] Close the ticket when appropriate.

---

# 13. Important Terms and Definitions

| Term | Definition |
|---|---|
| Email Triage | Initial assessment and prioritization of a reported email. |
| Email Header | Metadata containing information about an email and its transmission. |
| Email Spoofing | Forging or manipulating sender information to impersonate another identity or domain. |
| SPF | Mechanism that identifies authorized sending servers for a domain. |
| DKIM | Email authentication mechanism based on cryptographic signatures. |
| DMARC | Policy and reporting mechanism built around SPF/DKIM authentication and domain alignment. |
| Reverse DNS | Resolving an IP address to an associated hostname. |
| URL Parsing | Breaking a URL into its individual components for examination. |
| URL Detonation | Safely opening a URL in an isolated environment to observe its behavior. |
| Domain Reputation | Information about a domain's historical trustworthiness or suspicious activity. |
| File Signature | Identifying byte patterns that help determine a file's actual format. |
| File Hash | A value calculated from file contents to identify or compare files. |
| Sandboxing | Executing suspicious files in an isolated environment for analysis. |
| Behavioral Analysis | Observing what a program does during execution. |
| IOC | Indicator of Compromise; an artifact that may indicate malicious activity. |
| Threat Hunting | Proactively searching for threats within an organization's environment. |
| Incident Response | The organized process of handling and managing security incidents. |
| Containment | Limiting the spread or impact of an incident. |
| Mitigation | Reducing the severity or consequences of a security issue. |
| Remediation | Removing the cause of an incident and restoring a secure state. |

---

# 14. Key Takeaways

1. Email analysis should follow a structured and repeatable methodology.
2. Initial triage helps prioritize investigations based on potential impact.
3. Email headers provide valuable metadata about message routing and authentication.
4. Sender identity must be investigated rather than trusted based on the displayed address.
5. SPF, DKIM, and DMARC results are useful evidence, but they do not guarantee that an email is safe.
6. Email content should be examined for social engineering techniques and suspicious requests.
7. URLs should be investigated safely before accessing their destinations.
8. Attachments require file signature, hash, static, or behavioral analysis as appropriate.
9. An investigation should consider the broader organizational context, not only the reported email.
10. Reactive defenses handle identified incidents, while proactive defenses reduce future risks.
11. Documentation must be maintained throughout the investigation.
12. A good SOC investigation should be understandable and reproducible by another analyst.

---

# 15. Interview Preparation — Core Questions

### Q1. What is email triage?

Email triage is the initial assessment of a reported email to determine its potential threat level and prioritize the investigation.

### Q2. Why are email headers important?

Email headers contain metadata that helps analysts investigate message routing, sender information, sending IP addresses, and authentication results.

### Q3. What is the difference between SPF, DKIM, and DMARC?

SPF identifies authorized sending servers, DKIM verifies a cryptographic signature, and DMARC defines how receivers should handle authentication failures based on domain alignment and reporting.

### Q4. Does passing SPF and DKIM mean an email is safe?

No. An attacker may use a compromised legitimate account or send malicious content through authenticated infrastructure.

### Q5. What should you examine in a suspicious email?

I would examine the sender, subject, recipients, headers, message body, embedded URLs, and attachments. I would also assess the potential organizational impact.

### Q6. How would you investigate a suspicious URL?

I would extract and parse the URL, identify its actual destination, examine redirects, check domain reputation, and use an isolated environment for further analysis when necessary.

### Q7. How would you analyze a suspicious attachment?

I would safely extract the attachment, verify its file signature, calculate its hash, check available malware databases, and perform static or sandbox analysis depending on the risk.

### Q8. What is the difference between static and behavioral analysis?

Static analysis examines a file without executing it, while behavioral analysis observes its actions during execution in a controlled environment.

### Q9. Why is organizational context important during email analysis?

Because the same phishing campaign may target multiple employees. Searching for similar messages and shared IOCs helps determine the scope of the attack.

### Q10. What is the difference between reactive and proactive defense?

Reactive defense responds to an identified incident through containment and remediation. Proactive defense reduces future risks through controls such as email filtering, DNS blocking, endpoint protection, and user awareness.

### Q11. Why is documentation important in a SOC investigation?

Documentation provides an accurate investigation history, justifies defensive actions, supports communication, and allows other analysts to understand and reproduce the findings.

### Q12. When should an email investigation ticket be closed?

After the investigation findings and actions are documented, the verdict is established, required communication is completed, and outstanding tasks are appropriately assigned or resolved.

---

# 16. Investigation Mindset

A SOC analyst should avoid making decisions based on a single indicator.

For example:

- A suspicious sender address alone does not establish that an email is malicious.
- A failed SPF result alone does not establish that an email is phishing.
- A successful SPF result does not establish that an email is safe.
- A file with an unfamiliar hash is not necessarily malicious.
- A professional-looking email is not necessarily legitimate.

The analyst should correlate multiple pieces of evidence, assess the potential impact, and document the reasoning behind the final verdict.

**The objective is not simply to identify suspicious emails. It is to investigate them systematically, understand their impact, and help protect the organization.**
