## 1. Introduction to Phishing

Phishing is a form of social engineering in which attackers use deception and impersonation to manipulate individuals into performing actions that benefit the attacker.

These actions may include:

- Revealing sensitive information.
    
- Submitting usernames and passwords.
    
- Downloading or executing malicious files.
    
- Transferring money.
    
- Visiting malicious websites.
    
- Providing information that can support future attacks.
    

Phishing attacks commonly exploit human emotions such as:

- **Urgency:** Creating pressure to act immediately.
    
- **Fear:** Claiming that an account has been compromised.
    
- **Curiosity:** Encouraging users to open unexpected content.
    
- **Trust:** Impersonating colleagues, executives, or trusted organizations.
    
- **Authority:** Pretending to represent IT, HR, banks, or government agencies.
    

From a SOC perspective, understanding phishing categories and techniques helps analysts identify suspicious messages, investigate indicators of compromise (IOCs), and determine the potential impact on an organization.

---

# 2. Types of Phishing Attacks

Phishing attacks can be categorized according to their objectives and delivery methods.

## 2.1 Information Gathering Attacks

Information gathering attacks are designed to collect information about potential victims before launching more targeted attacks.

Unlike traditional phishing attacks, these messages may not contain malicious links, attachments, or direct requests for sensitive information.

Their primary objectives include:

- Determining whether an email address is active.
    
- Identifying whether a recipient opens emails.
    
- Collecting information about employees.
    
- Preparing for future targeted phishing campaigns.
    

### Information Collection Methods

**1. Email Bounce Messages**

Attackers may send messages to different email addresses to determine whether mailboxes exist.

If an address does not exist, the mail server may return an automated bounce-back message.

This response can reveal whether the targeted mailbox is valid.

**2. Email Tracking Pixels**

A tracking pixel is a tiny image, often 1×1 pixel, embedded in an email.

When the email client loads the image, it sends an HTTP request to the server hosting the pixel.

The attacker may collect:

- Recipient IP address.
    
- Email opening timestamps.
    
- Number of email opens.
    
- User-Agent information.
    
- Email client and software details.
    
- Operating system information.
    
- Approximate geographical location.
    

A tracking pixel can therefore provide reconnaissance information without requiring the recipient to click a link.

**3. Email Signatures**

An attacker may collect information from email replies and signatures, including:

- Employee names.
    
- Job titles.
    
- Department names.
    
- Phone numbers.
    
- Company information.
    
- Organizational relationships.
    

This information can be used to construct more convincing spear-phishing campaigns.

### SOC Investigation Considerations

When investigating suspicious information-gathering emails, examine:

- Sender reputation and domain age.
    
- Whether the message requests an unusual response.
    
- Embedded external images.
    
- Unexpected tracking URLs.
    
- HTTP requests associated with email rendering.
    
- Whether similar messages were sent to multiple employees.
    

**Important:** Email opening events are not definitive proof that a human opened the message. Security gateways, email proxies, and privacy features may automatically retrieve remote images.

---

## 2.2 Credential Harvesting Attacks

Credential harvesting phishing attempts to trick users into submitting sensitive information through fraudulent websites.

Common targets include:

- Usernames.
    
- Passwords.
    
- Corporate email credentials.
    
- Banking information.
    
- Credit card details.
    
- Personally Identifiable Information (PII).
    

### How It Works

1. The victim receives a phishing email.
    
2. The email contains a malicious URL or call-to-action button.
    
3. The victim visits a fraudulent website.
    
4. The website impersonates a legitimate service.
    
5. The victim submits their credentials.
    
6. The information is transmitted to infrastructure controlled by the attacker.
    
7. The attacker may use the stolen credentials to access legitimate services.
    

### Common Impersonation Targets

- Microsoft 365.
    
- Google Workspace.
    
- Banking services.
    
- Cloud platforms.
    
- Corporate VPN portals.
    
- Internal authentication systems.
    

### Common Social Engineering Indicators

A phishing email may claim:

- Unusual sign-in activity was detected.
    
- Your account will be suspended.
    
- Your password has expired.
    
- Your mailbox requires verification.
    
- Immediate action is required.
    

### SOC Investigation Considerations

Inspect:

- Sender email address.
    
- Sender domain.
    
- Reply-To address.
    
- Email authentication results.
    
- Displayed URL versus actual URL.
    
- Domain registration and reputation.
    
- Redirect chains.
    
- Website certificates and hosting infrastructure.
    
- HTTP requests and submitted credentials, if available through authorized telemetry.
    

**Important:** HTTPS and a valid TLS certificate do not establish that a website is legitimate. Malicious websites can also use valid certificates.

---

## 2.3 Malware Delivery Attacks

Malware delivery phishing uses malicious attachments or links to deliver malware to a victim's device.

The attacker typically disguises malicious content as legitimate business documents.

### Common Attachment Types

- PDF documents.
    
- Microsoft Office documents.
    
- Excel spreadsheets.
    
- Executable files.
    
- ISO disk images.
    
- ZIP and other archive files.
    
- Script files.
    

### Common Malware Delivery Methods

**1. Malicious Attachments**

An attachment may contain malware directly or exploit a vulnerability when opened.

**2. Malicious Office Macros**

Office documents may contain malicious macro code designed to execute unwanted actions.

**3. Embedded URLs**

A seemingly harmless document may contain a link to download a malicious payload.

**4. ISO Files**

An ISO file is a disk image that represents the contents of an optical disk or another storage medium.

Attackers may abuse ISO attachments to distribute malicious files.

**5. Drive-by Downloads**

A drive-by download occurs when malware is downloaded or delivered to a victim's system through interaction with a compromised or malicious website.

Depending on the technique, exploitation may occur without the victim knowingly initiating a download.

### Potential Consequences

- Ransomware infection.
    
- Remote Access Trojan (RAT) installation.
    
- Credential theft.
    
- Data exfiltration.
    
- Persistence establishment.
    
- Initial access to corporate networks.
    

### SOC Investigation Considerations

When analyzing suspicious attachments, examine:

- File extension and actual file type.
    
- File hashes (SHA-256).
    
- File metadata.
    
- Digital signatures.
    
- Embedded URLs.
    
- Macros and scripts.
    
- Archive contents.
    
- Antivirus and EDR detections.
    
- Process creation and execution events.
    
- Network connections generated after execution.
    

**Important:** Never execute suspicious attachments directly on your normal workstation. Use an isolated malware-analysis environment.

---

## 2.4 Spear Phishing

Spear phishing is a targeted phishing attack directed at a specific individual or group.

Unlike generic phishing campaigns, spear-phishing emails are customized using information about their targets.

Attackers may research:

- Employee names and positions.
    
- Departments.
    
- Business relationships.
    
- Current projects.
    
- Internal communication styles.
    
- Suppliers and customers.
    

### Example

An employee receives an email that appears to come from a known supplier, referencing a real business transaction and requesting that they review an attached invoice.

The personalized context makes the message more convincing.

### SOC Indicators

- Highly personalized email content.
    
- Familiar names or business references.
    
- Unexpected requests.
    
- Unusual attachments.
    
- Slightly modified sender domains.
    
- Requests involving sensitive business information.
    

---

## 2.5 Whaling

Whaling is a specialized form of spear phishing targeting high-profile individuals within an organization.

Typical targets include:

- CEOs.
    
- CFOs.
    
- Executives.
    
- Senior managers.
    
- Individuals with privileged access.
    

### Common Objectives

- Financial fraud.
    
- Unauthorized wire transfers.
    
- Business information theft.
    
- Privileged account compromise.
    
- Corporate espionage.
    

### Key Difference

|Attack|Target|
|---|---|
|Phishing|Broad group of users|
|Spear phishing|Specific individuals or groups|
|Whaling|High-profile executives and senior personnel|

---

## 2.6 Vishing

Vishing stands for **Voice Phishing**.

It involves using telephone calls or voice communication to manipulate victims into revealing sensitive information.

Attackers may impersonate:

- Bank employees.
    
- Government representatives.
    
- Technical support staff.
    
- IT administrators.
    
- Corporate executives.
    

### Common Techniques

- Caller ID spoofing.
    
- Fake technical support scenarios.
    
- Password reset requests.
    
- Requests for MFA verification codes.
    
- Financial fraud.
    

### SOC Investigation Considerations

- Verify the caller through official communication channels.
    
- Review available call records.
    
- Investigate reported MFA approval requests.
    
- Correlate suspicious calls with authentication events.
    
- Look for unusual account activity following the call.
    

---

## 2.7 Smishing

Smishing is a combination of SMS and phishing.

It involves sending deceptive text messages to victims.

### Common Characteristics

- Suspicious delivery notifications.
    
- Fake banking alerts.
    
- Account suspension warnings.
    
- Unexpected payment requests.
    
- Malicious URLs.
    
- Requests for personal information.
    

### SOC Investigation Considerations

- Inspect the destination URL.
    
- Identify suspicious sender numbers.
    
- Examine URL redirects.
    
- Check whether the URL appears in threat intelligence sources.
    
- Investigate potential mobile device compromise.
    

---

## 2.8 Quishing

Quishing stands for **QR Code Phishing**.

It uses malicious QR codes to redirect victims to fraudulent websites or malicious content.

### How It Works

1. The attacker generates a QR code containing a malicious URL.
    
2. The QR code is distributed through an email, document, or physical material.
    
3. The victim scans it using a mobile device.
    
4. The device opens the embedded URL.
    
5. The victim may be redirected to a credential-harvesting page or malicious content.
    

### Why Quishing Is Effective

- The destination URL is not immediately visible.
    
- Users may trust QR codes.
    
- Mobile devices may have different security visibility.
    
- Traditional email inspection may not identify the destination without decoding the QR code.
    

### SOC Investigation Considerations

- Extract QR codes from suspicious attachments or images.
    
- Decode the embedded URL safely.
    
- Inspect redirects.
    
- Analyze destination domains.
    
- Correlate mobile authentication events with phishing reports.
    

---

## 2.9 Business Email Compromise (BEC)

Business Email Compromise is a financially motivated attack in which an attacker impersonates or compromises a trusted business email account.

It is sometimes associated with CEO Fraud and email account compromise.

### Common Attack Scenarios

**1. CEO Fraud**

An attacker impersonates an executive and requests an urgent financial transaction.

**2. Invoice Fraud**

An attacker impersonates a supplier and sends modified payment instructions.

**3. Account Compromise**

An attacker gains access to a legitimate business email account and uses it to send fraudulent requests.

**4. Gift Card Scams**

An attacker impersonates a manager and asks an employee to purchase gift cards and provide their redemption codes.

### Common Characteristics

- Urgent financial requests.
    
- Changes to payment information.
    
- Unusual communication patterns.
    
- Requests to bypass normal procedures.
    
- Slightly modified email addresses.
    
- Unexpected requests for confidential information.
    

### SOC Investigation Considerations

- Analyze email headers.
    
- Check SPF, DKIM, and DMARC results.
    
- Compare sender addresses with known contacts.
    
- Review mailbox sign-in activity.
    
- Inspect mailbox forwarding rules.
    
- Investigate suspicious inbox rules.
    
- Review sent messages and account activity.
    
- Verify financial requests through independent communication channels.
    

**Important:** BEC can occur through a genuinely compromised account. Therefore, a legitimate sender domain does not automatically make a message trustworthy.

---

## 2.10 Spam

Spam refers to unsolicited bulk messages sent to large numbers of recipients.

Spam is not necessarily malicious.

### Common Examples

- Advertising.
    
- Marketing campaigns.
    
- Unsolicited promotions.
    
- Suspicious commercial offers.
    
- Fraudulent schemes.
    

### Spam vs. Phishing

|Spam|Phishing|
|---|---|
|Usually unsolicited bulk communication|Designed to deceive or manipulate|
|Often commercial in nature|Often targets credentials, money, or access|
|Not necessarily malicious|Malicious intent is central|
|May contain unwanted advertisements|May contain malicious URLs or attachments|

**Important:** Spam can still contain phishing links or be used for reconnaissance.

---

# 3. Common Phishing Techniques

Understanding phishing attack types is not enough. SOC analysts must also recognize the techniques attackers use to make their messages appear legitimate.

## 3.1 Pretexting

Pretexting is a social engineering technique in which an attacker creates a fabricated scenario to gain the victim's trust and cooperation.

The attacker establishes a believable story and uses it to justify a request.

### Common Examples

- An attacker impersonates HR and requests employee banking information.
    
- An attacker pretends to be IT support and requests authentication details.
    
- An attacker claims to be a supplier asking an employee to review an invoice.
    

### Psychological Factors

- Trust.
    
- Authority.
    
- Curiosity.
    
- Fear.
    
- Willingness to help.
    
- Urgency.
    

### SOC Indicators

- Requests inconsistent with normal business procedures.
    
- Unexpected requests for confidential information.
    
- Unusual urgency.
    
- Impersonation of internal departments.
    

---

## 3.2 Email Spoofing and Impersonation

Spoofing is the manipulation of identifying information to make communication appear to originate from a trusted source.

### A. Email Address Spoofing

The attacker manipulates the sender address to make the email appear to come from a legitimate individual or organization.

Example:

A message appears to originate from:

`ceo@company.com`

However, the actual sending infrastructure may belong to an attacker.

### B. Domain Spoofing

The attacker uses a domain that resembles or impersonates a legitimate organization's domain.

Example:

- Legitimate: `company.com`
    
- Malicious: `company-security.com`
    

### Important Email Authentication Protocols

**SPF (Sender Policy Framework)**

A DNS-based mechanism that identifies which mail servers are authorized to send email for a domain.

**DKIM (DomainKeys Identified Mail)**

A mechanism that uses cryptographic signatures to help verify that an email was authorized by the signing domain and that signed content has not been modified.

**DMARC (Domain-based Message Authentication, Reporting, and Conformance)**

A protocol that builds on SPF and DKIM alignment and allows domain owners to specify how receiving systems should handle authentication failures.

### Important Distinction

SPF, DKIM, and DMARC help protect against certain forms of email spoofing, but they do not guarantee that an email is safe.

A compromised legitimate account can still send malicious emails that pass authentication checks.

---

# 4. URL Manipulation Techniques

Attackers frequently manipulate URLs to hide malicious destinations and deceive users.

SOC analysts should inspect the actual destination rather than trusting the displayed text.

## 4.1 URL Shortening

URL shortening converts a long URL into a shorter address.

Legitimate services include:

- Bitly.
    
- TinyURL.
    
- Short.io.
    

Attackers may abuse these services to hide malicious destinations.

### Example

A shortened URL may appear harmless:

`https://bit.ly/example`

But redirect to an unrelated malicious website.

### SOC Analysis

- Expand shortened URLs using approved analysis tools.
    
- Inspect the final destination.
    
- Identify every redirect in the chain.
    
- Check domain reputation.
    
- Avoid opening suspicious links directly on a production workstation.
    

---

## 4.2 Subdomain Spoofing

Subdomain spoofing uses a misleading subdomain to make a malicious domain appear associated with a trusted organization.

### Example

`https://facebook.loginsystems.example/`

The presence of the word Facebook does not mean that the website belongs to Facebook.

The actual registered domain is:

`loginsystems.example`

### How to Identify the Real Domain

Read the hostname from right to left, identifying the registered domain rather than focusing on familiar words appearing earlier in the URL.

Example:

`login.microsoft.com.attacker.example`

The registered domain is:

`attacker.example`

Not Microsoft.

---

## 4.3 Homograph Attacks (IDN Homograph Attacks)

A homograph attack uses visually similar characters from different writing systems to create deceptive domain names.

For example, an attacker may replace a Latin character with a visually similar Cyrillic or Greek character.

The resulting domain may look almost identical to a legitimate domain.

### IDN

IDN stands for **Internationalized Domain Name**.

It allows domain names to contain characters outside the traditional ASCII character set.

### Punycode

Punycode is an encoding system used to represent internationalized domain names in ASCII-compatible form.

Some IDNs are displayed in their Unicode form, while others may appear as Punycode beginning with:

`xn--`

### SOC Investigation

- Inspect suspicious domain names carefully.
    
- Compare Unicode and ASCII representations.
    
- Check Punycode.
    
- Verify the registered domain.
    
- Investigate domain reputation and registration information.
    

---

## 4.4 Typosquatting

Typosquatting is a technique in which attackers register domain names that resemble legitimate domains, often by exploiting common typing mistakes.

### Common Variations

|Technique|Description|
|---|---|
|Character omission|Removing a character|
|Character addition|Adding an extra character|
|Character substitution|Replacing a character|
|Character transposition|Reversing adjacent characters|
|Homoglyph substitution|Replacing a character with a visually similar one|

### Example

Legitimate:

`linkedin.com`

Potentially malicious variations may include:

- `linkedln.com`
    
- `linkdin.com`
    
- `linkedin-security.example`
    

### DNS Twist

DNS Twist is a tool used to generate and investigate potential phishing and typosquatting domain variations.

It can help security teams identify suspicious lookalike domains and support proactive domain monitoring.

### Defensive Applications

- Monitor lookalike domains.
    
- Identify newly registered suspicious domains.
    
- Investigate potential brand impersonation.
    
- Support domain protection strategies.
    

---

# 5. Encoding and Obfuscation

Attackers may encode email content to make malicious URLs or instructions less visible to users and automated detection systems.

Encoding is not inherently malicious. It is also commonly used for legitimate data representation and transmission.

## 5.1 Base64 Encoding

Base64 represents binary data using a set of 64 printable characters.

It is frequently used in email messages and MIME content.

### Why Attackers Use It

- Hide URLs in raw email source.
    
- Obfuscate malicious content.
    
- Make simple automated inspection more difficult.
    
- Conceal strings until decoded.
    

### Example

An email may display a normal hyperlink when rendered in an email client, while its raw source contains encoded content.

### Linux Analysis

Decode a Base64 string:

```
echo 'BASE64_STRING' | base64 --decode
```

Alternative:

```
printf '%s' 'BASE64_STRING' | base64 -d
```

Encode text:

```
echo -n 'Hello World' | base64
```

**Important:** Decoding Base64 does not execute the decoded content. However, the decoded output may contain dangerous URLs, scripts, or commands. Analyze it safely.

---

## 5.2 URL Encoding

URL encoding represents certain characters using percent-encoded hexadecimal values.

Example:

```
%20 = Space
%3A = :
%2F = /
%40 = @
```

Attackers may use URL encoding to obscure suspicious strings.

SOC analysts should inspect both the original and decoded URL.

---

## 5.3 HTML Encoding

HTML encoding represents special characters using HTML entities.

Examples:

```
&lt;  = <
&gt;  = >
&amp; = &
&quot; = "
```

It may be used to represent HTML content or obscure strings within email source.

### SOC Analysis

When inspecting suspicious emails:

- Examine the raw MIME source.
    
- Inspect HTML content.
    
- Decode relevant encoded strings.
    
- Extract embedded URLs.
    
- Identify hidden or obfuscated elements.
    

---

# 6. Abuse of Legitimate Services

Attackers do not always use their own infrastructure to host malicious content.

They may abuse legitimate file-sharing and collaboration services to distribute phishing content.

### Common Platforms

- Google Drive.
    
- Google Docs.
    
- Dropbox.
    
- Microsoft OneDrive.
    
- Other cloud-sharing platforms.
    

### Attack Workflow

1. The attacker uploads malicious content to a legitimate platform.
    
2. The attacker generates a public sharing link.
    
3. The link is included in a phishing email.
    
4. The victim accesses the shared content.
    
5. The victim is redirected or encouraged to download malicious content.
    

### Why This Technique Works

- The hosting domain has a legitimate reputation.
    
- Security filters may trust popular cloud services.
    
- Shared links may bypass some traditional URL-based detection.
    
- Password-protected archives can make automated inspection harder.
    

### SOC Investigation Considerations

- Do not trust a URL solely because it belongs to a known cloud provider.
    
- Inspect the shared file and its metadata.
    
- Analyze redirects.
    
- Identify the actual content destination.
    
- Review download and endpoint telemetry.
    
- Investigate whether the shared file is associated with malicious campaigns.
    

**Important:** A legitimate hosting provider does not mean that the content hosted on it is legitimate.

---

# 7. Pharming

Pharming is an attack technique that redirects users from legitimate websites to fraudulent destinations.

Unlike traditional phishing, which often relies on deceptive messages and links, pharming manipulates the resolution or routing process to redirect users.

### How It Works

A victim attempts to visit a legitimate website but is redirected to an attacker-controlled destination.

The victim may believe they are accessing the genuine service.

### 7.1 Malware-Based Pharming

Malware may modify local system configurations or interfere with network traffic to redirect users.

Potential targets include:

- Local hosts file.
    
- DNS settings.
    
- Browser configurations.
    
- Network traffic.
    

### 7.2 DNS Poisoning

DNS poisoning involves manipulating DNS records or cached DNS information so that a domain resolves to an incorrect IP address.

Instead of reaching the legitimate server, the victim may reach an attacker-controlled server.

### Common Targets

- DNS caches.
    
- DNS servers.
    
- Local hosts files.
    
- DNS configurations.
    

### SOC Investigation Considerations

- Inspect DNS query and response logs.
    
- Identify unexpected domain-to-IP mappings.
    
- Review local hosts file modifications.
    
- Investigate unauthorized DNS configuration changes.
    
- Compare DNS responses with trusted sources.
    
- Correlate suspicious redirects with endpoint activity.
    

---

# 8. Quick Comparison: Phishing Types and Techniques

|Type / Technique|Main Objective|
|---|---|
|Information Gathering|Collect information about potential victims|
|Credential Harvesting|Steal credentials and sensitive information|
|Malware Delivery|Deliver malicious files or payloads|
|Spear Phishing|Target specific individuals or groups|
|Whaling|Target executives and high-profile individuals|
|Vishing|Phishing through voice calls|
|Smishing|Phishing through SMS|
|Quishing|Phishing through QR codes|
|BEC|Commit financial fraud or exploit trusted business communication|
|Spam|Distribute unsolicited bulk messages|
|Pretexting|Manipulate victims through fabricated scenarios|
|Email Spoofing|Impersonate trusted senders|
|URL Shortening|Hide the actual destination|
|Subdomain Spoofing|Mislead users using deceptive hostnames|
|Homograph Attack|Create visually similar domain names|
|Typosquatting|Exploit typing mistakes in domain names|
|Encoding|Obfuscate content|
|Abuse of Legitimate Services|Host malicious content on trusted platforms|
|Pharming|Redirect users to fraudulent destinations|

---

# 9. SOC Analyst Phishing Investigation Checklist

When a suspicious email is reported, follow a structured investigation process.

## Step 1: Initial Email Inspection

Collect:

- Sender address.
    
- Recipient address.
    
- Subject.
    
- Date and timestamp.
    
- Reply-To address.
    
- Message body.
    
- Attachments.
    
- Embedded URLs.
    

## Step 2: Email Header Analysis

Inspect important headers:

|Header|Purpose|
|---|---|
|From|Displays the sender identity|
|Return-Path|Identifies the envelope sender address|
|Reply-To|Specifies where replies are directed|
|Received|Shows the email's transfer path|
|Message-ID|Identifies the message|
|Authentication-Results|Contains authentication evaluation results|
|X-Originating-IP|May provide originating IP information, if present|

Review:

- SPF results.
    
- DKIM results.
    
- DMARC results.
    
- Sending infrastructure.
    
- Header inconsistencies.
    
- Suspicious routing information.
    

## Step 3: URL Analysis

For each URL:

1. Extract the actual hyperlink.
    
2. Compare the displayed text with the destination.
    
3. Identify the registered domain.
    
4. Expand shortened URLs using safe analysis methods.
    
5. Inspect redirect chains.
    
6. Check domain reputation.
    
7. Identify possible typosquatting or homograph attacks.
    
8. Check for credential-harvesting behavior.
    

## Step 4: Attachment Analysis

Collect:

- Filename.
    
- File extension.
    
- Actual file type.
    
- File size.
    
- SHA-256 hash.
    
- Digital signature.
    
- Embedded URLs.
    
- Macros or scripts.
    

Use approved tools and an isolated environment.

## Step 5: Threat Intelligence Enrichment

Depending on organizational policy, use:

- VirusTotal.
    
- URLhaus.
    
- PhishTank.
    
- AbuseIPDB.
    
- WHOIS and RDAP.
    
- DNS analysis.
    
- Domain reputation services.
    

Treat external intelligence results as supporting evidence, not definitive proof.

## Step 6: Endpoint Investigation

If the user interacted with the message, investigate:

- Process creation.
    
- File creation.
    
- Browser activity.
    
- Network connections.
    
- DNS queries.
    
- EDR alerts.
    
- Authentication events.
    
- Persistence indicators.
    
- Suspicious PowerShell or script execution.
    

## Step 7: Determine Impact

Establish whether the recipient:

- Opened the email.
    
- Clicked a URL.
    
- Downloaded an attachment.
    
- Executed a file.
    
- Submitted credentials.
    
- Approved an MFA request.
    
- Experienced suspicious account activity.
    

## Step 8: Response and Containment

Depending on the findings and incident response procedures:

- Quarantine or remove malicious emails.
    
- Block malicious URLs and domains.
    
- Block malicious file hashes where appropriate.
    
- Isolate compromised endpoints.
    
- Reset compromised credentials.
    
- Revoke active sessions.
    
- Investigate mailbox rules and forwarding.
    
- Notify affected users.
    
- Escalate confirmed incidents.
    

## Step 9: Documentation

Document:

- Incident summary.
    
- Affected users.
    
- Indicators of compromise.
    
- Evidence collected.
    
- Investigation timeline.
    
- Actions performed.
    
- Impact assessment.
    
- Final classification.
    
- Recommendations.
    

---

# 10. Important Concepts to Remember

|Term|Definition|
|---|---|
|Phishing|Social engineering through deceptive communication|
|Reconnaissance|Collecting information about potential targets|
|Tracking Pixel|Tiny embedded image used to track email interactions|
|Credential Harvesting|Collecting usernames, passwords, or other sensitive information|
|Call to Action (CTA)|A message element encouraging the recipient to perform an action|
|Malware|Software designed to perform unauthorized or harmful actions|
|RAT|Remote Access Trojan|
|Ransomware|Malware that encrypts or otherwise denies access to data and demands payment|
|Drive-by Download|Malware delivery through visiting a malicious or compromised website|
|Spear Phishing|Targeted phishing|
|Whaling|Phishing targeting executives|
|Vishing|Voice phishing|
|Smishing|SMS phishing|
|Quishing|QR code phishing|
|BEC|Business Email Compromise|
|Spoofing|Falsifying identifying information|
|Pretexting|Creating a fabricated scenario to manipulate a victim|
|Typosquatting|Registering domains resembling legitimate domains|
|Homograph Attack|Using visually similar characters to deceive users|
|Punycode|ASCII-compatible encoding for internationalized domain names|
|Pharming|Redirecting users to fraudulent destinations|
|DNS Poisoning|Manipulating DNS information to redirect traffic|
|IOC|Indicator of Compromise|
|MIME|Multipurpose Internet Mail Extensions|
|User-Agent|Identifies information about a client making an HTTP request|

---

# 11. Key Takeaways

1. Phishing is not limited to malicious links and attachments. Some attacks focus on reconnaissance and information gathering.
    
2. Credential harvesting attempts to steal sensitive information through fraudulent websites.
    
3. Malware delivery can involve attachments, macros, scripts, ISO files, and malicious downloads.
    
4. Spear phishing is personalized, while whaling specifically targets high-profile individuals.
    
5. Vishing, smishing, and quishing represent different phishing delivery channels.
    
6. BEC is particularly dangerous because it exploits trusted business communication and can involve legitimate compromised accounts.
    
7. URL manipulation techniques can make malicious destinations appear trustworthy.
    
8. Base64, URL encoding, and HTML encoding can conceal content in raw email messages.
    
9. Legitimate cloud services can be abused to host or distribute malicious content.
    
10. Pharming manipulates the destination resolution or routing process rather than relying exclusively on deceptive email links.
    
11. Email authentication protocols help detect certain spoofing attempts but do not guarantee that a message is safe.
    
12. A SOC investigation must correlate email, identity, endpoint, and network telemetry before determining the full impact.
    

**Core SOC Principle:** Never judge an email based on its appearance alone. Investigate the sender, headers, URLs, attachments, authentication activity, and endpoint behavior to establish whether the message is malicious.
