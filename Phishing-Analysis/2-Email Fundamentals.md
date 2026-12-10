
# Email Fundamentals for Security Analysts

## 1. Introduction

Email is one of the most widely used communication methods in organizations. It is also a common attack vector used in phishing, social engineering, malware delivery, and business email compromise (BEC).

Understanding how email works is essential for security analysts because investigating suspicious emails often requires examining:

- How an email travels across the internet.
    
- Which servers handled the message.
    
- Where the message originated.
    
- Whether the sender information can be trusted.
    
- How email headers and message content are structured.
    

This document covers the fundamental components, protocols, and infrastructure involved in email communication.

---

## 2. How Email Works

Email communication relies primarily on the **Simple Mail Transfer Protocol (SMTP)** to transfer messages between mail systems.

Consider the following example:

- Bob uses Gmail.
    
- Alice uses Yahoo Mail.
    
- Bob sends an email to Alice.
    

### Email Delivery Process

1. Bob composes an email using an email client such as Gmail, Outlook, or Thunderbird.
    
2. His email client connects to Gmail's SMTP service.
    
3. The SMTP service authenticates Bob and verifies that he is authorized to send messages.
    
4. Gmail identifies the recipient's domain (`yahoo.com`).
    
5. The sending mail system uses DNS to identify the destination mail server.
    
6. The message is transferred to the recipient's mail server, potentially passing through multiple mail servers.
    
7. The receiving mail system accepts the message and delivers it to Alice's mailbox.
    
8. Alice accesses her mailbox using an email client, commonly through IMAP or POP3.
    

### Simplified Email Flow

```
Bob
 |
 v
Email Client (Gmail)
 |
 v
Gmail SMTP Server
 |
 v
DNS Lookup
 |
 v
Yahoo Mail Server
 |
 v
Alice's Mailbox
 |
 v
Alice's Email Client
```

**Important:** This is a simplified representation. Real email delivery may involve multiple mail servers, security gateways, filtering systems, and routing points.

---

## 3. Main Components of an Email

An email message consists of two primary components:

### 3.1 Email Headers

Email headers contain metadata describing the message, including information about its origin, routing, and handling.

Common headers include:

|Header|Description|
|---|---|
|`From`|Displays the sender's address.|
|`To`|Identifies the intended recipient.|
|`Subject`|Contains the email subject.|
|`Date`|Indicates when the message was created or sent.|
|`Reply-To`|Specifies the address to which replies should be sent.|
|`Received`|Records information about mail servers that handled the message.|
|`Message-ID`|Provides a unique identifier for the message.|
|`Return-Path`|Indicates the envelope return address recorded during delivery.|
|`Content-Type`|Describes the format of the message content.|

Email clients usually display only a small selection of headers. Viewing the complete message source reveals additional metadata that can be useful during an investigation.

**Security consideration:**

Some email header fields can be forged or manipulated by attackers. Therefore, an analyst should not automatically trust the information displayed in the email client.

For example, the visible `From` address alone does not prove that the message originated from the claimed sender.

### 3.2 Email Body

The email body contains the actual message content.

It can include:

- Plain text.
    
- HTML content.
    
- Hyperlinks.
    
- Embedded images.
    
- Formatting and styling.
    
- Attachments and multimedia content.
    

HTML emails can contain elements that look like legitimate buttons, links, or company branding.

However, the rendered appearance does not necessarily reveal the actual destination of a link or the underlying HTML structure.

**Security consideration:**

During phishing investigations, analysts should inspect the actual message content rather than relying only on its visual appearance.

Relevant checks include:

- Actual hyperlink destinations.
    
- Suspicious HTML elements.
    
- Unexpected attachments.
    
- Embedded images and external resources.
    
- Mismatches between displayed text and actual URLs.
    

---

## 4. Email Address Structure

An email address consists of several parts.

Example:

```
bob.smith@example.com
```

### 4.1 Local Part

```
bob.smith
```

The local part identifies the mailbox or account within a domain.

It may represent:

- A person's name.
    
- A username.
    
- A department.
    
- A functional mailbox, such as `finance` or `support`.
    

### 4.2 Domain Part

```
example.com
```

The domain identifies the email domain responsible for receiving messages for that address.

Examples:

```
gmail.com
yahoo.com
company.com
```

### 4.3 Top-Level Domain (TLD)

```
.com
```

The TLD is the final part of the domain name.

Examples:

- `.com`
    
- `.org`
    
- `.net`
    
- `.uk`
    

**Security relevance:**

Attackers may register domains that resemble legitimate organizations.

For example:

```
legitimate-company.com
legitimate-c0mpany.com
```

Small differences in domain names can be used to deceive recipients.

---

## 5. DNS and MX Records

The Domain Name System (DNS) helps mail servers locate the destination mail infrastructure.

When a message is sent to another domain, the sending mail system needs to determine which mail server accepts email for that domain.

### MX Records

**Mail Exchange (MX) records** identify the mail servers responsible for receiving email for a domain.

Example:

```
example.com.    MX    10 mail.example.com.
```

The number `10` represents the MX priority. Lower values indicate higher preference.

The mail server hostname can then be resolved to an IP address using an A or AAAA DNS record.

### Basic Lookup Process

```
Recipient: alice@example.com
        |
        v
DNS MX Lookup
        |
        v
mail.example.com
        |
        v
DNS A / AAAA Lookup
        |
        v
Mail Server IP Address
```

**Important distinction:**

- MX records identify the mail exchanger for a domain.
    
- A records resolve a hostname to an IPv4 address.
    
- AAAA records resolve a hostname to an IPv6 address.
    

---

## 6. Email Protocols

Email communication uses different protocols depending on whether a message is being sent or retrieved.

The three fundamental protocols are SMTP, POP3, and IMAP.

### 6.1 SMTP — Simple Mail Transfer Protocol

SMTP is responsible for sending and transferring outgoing email messages.

It is used when:

- A user sends an email through an email client.
    
- A mail server transfers a message to another mail server.
    
- Mail systems relay messages toward their destinations.
    

Common SMTP ports:

|Port|Purpose|
|---|---|
|`25`|Commonly used for server-to-server SMTP relay.|
|`587`|Commonly used for authenticated message submission, typically with STARTTLS.|
|`465`|SMTP submission using implicit TLS.|

**Security relevance:**

SMTP is primarily a message-transfer protocol. It should not be confused with protocols used to retrieve messages from a mailbox.

### 6.2 POP3 — Post Office Protocol Version 3

POP3 is used by email clients to retrieve messages from a mail server.

Its traditional behavior is to download messages to the user's device. Depending on client and server configuration, downloaded messages may be deleted from the server or retained.

Common POP3 ports:

|Port|Purpose|
|---|---|
|`110`|Standard POP3.|
|`995`|POP3 over implicit TLS (POP3S).|

POP3 is generally associated with simpler mailbox retrieval and is less suitable for synchronized access across multiple devices.

### 6.3 IMAP — Internet Message Access Protocol

IMAP is another protocol used to retrieve and manage email messages.

Unlike traditional POP3 usage, IMAP keeps messages on the mail server and synchronizes mailbox changes between the server and connected clients.

For example:

- A user reads an email on a laptop.
    
- The message status is synchronized.
    
- The user opens the same mailbox on a mobile device.
    
- The updated message state is available there as well.
    

Common IMAP ports:

|Port|Purpose|
|---|---|
|`143`|Standard IMAP, commonly upgraded using STARTTLS.|
|`993`|IMAP over implicit TLS (IMAPS).|

### 6.4 Protocol Comparison

|Protocol|Main Function|Common Ports|
|---|---|---|
|SMTP|Sending and transferring email|25, 465, 587|
|POP3|Retrieving email|110, 995|
|IMAP|Retrieving and synchronizing email|143, 993|

**Quick way to remember:**

- SMTP = Send.
    
- POP3 = Download.
    
- IMAP = Synchronize.
    

---

## 7. Email Infrastructure Components

Email systems consist of several components that work together to send, transfer, and deliver messages.

### 7.1 MUA — Mail User Agent

A Mail User Agent is the application used by a person to interact with email.

Examples:

- Microsoft Outlook.
    
- Mozilla Thunderbird.
    
- Gmail.
    
- Apple Mail.
    

Main responsibilities:

- Composing messages.
    
- Sending and receiving email.
    
- Reading messages.
    
- Organizing mailboxes.
    
- Managing drafts and filters.
    

The MUA provides the user interface for interacting with the email system.

### 7.2 MTA — Mail Transfer Agent

A Mail Transfer Agent is responsible for routing and transferring email messages between mail servers.

Main responsibilities:

- Accepting messages for transfer.
    
- Identifying destination domains.
    
- Determining delivery routes.
    
- Relaying messages between mail servers.
    

An email may pass through multiple MTAs before reaching its destination.

### 7.3 MDA — Mail Delivery Agent

A Mail Delivery Agent is responsible for accepting incoming messages from an MTA and delivering them to the recipient's mailbox.

Its responsibilities may include:

- Delivering messages to the appropriate mailbox.
    
- Applying delivery rules.
    
- Sorting messages into folders.
    
- Performing mailbox-level delivery operations.
    

### 7.4 MSA — Mail Submission Agent

A Mail Submission Agent handles message submission from email clients or other sending applications into the mail system.

It commonly performs submission-related checks and works with authenticated SMTP submission.

### 7.5 MRA — Mail Retrieval Agent

A Mail Retrieval Agent is a term used for the retrieval side of email systems.

The exact terminology and architectural separation can vary between implementations.

### Component Comparison

|Component|Main Responsibility|
|---|---|
|MUA|User interaction with email.|
|MTA|Transferring and routing email between servers.|
|MDA|Delivering incoming email to mailboxes.|
|MSA|Accepting submitted outgoing messages.|
|MRA|Retrieving messages from mail systems.|

---

## 8. Email Routing and Received Headers

An email does not always travel directly from the sender's mail server to the recipient's mail server.

It may pass through multiple Mail Transfer Agents (MTAs).

Each participating mail server can add a `Received` header to record information about the message transfer.

### Example

```
Received: from mail3.example.net
    by mail4.example.org
    with ESMTP
    id ABC123;

Received: from mail2.example.com
    by mail3.example.net
    with ESMTP
    id XYZ456;

Received: from mail1.example.com
    by mail2.example.com
    with ESMTP
    id DEF789;
```

### Understanding the Routing Path

Each `Received` header describes a transfer between mail systems.

In normal email processing:

- A receiving server adds its own `Received` header.
    
- New entries are generally prepended to the existing header block.
    
- Consequently, the newest trusted entry is usually at the top.
    
- The routing history is commonly reconstructed from bottom to top.
    

### Why This Matters for Security Analysts

Received headers can help investigators understand:

- Which mail servers handled the message.
    
- The apparent routing path.
    
- The infrastructure involved in delivery.
    
- Whether the message passed through unexpected systems.
    

**Important security consideration:**

Not every `Received` header should automatically be trusted.

An attacker may insert forged header text before sending an email. Analysts should identify the trusted mail infrastructure and evaluate the headers added by trusted receiving systems.

The routing information must be interpreted in context rather than treated as unquestionable proof of origin.

---


## 10. Key Security Concepts

|Concept|Explanation|
|---|---|
|Phishing|An attempt to deceive users into revealing information or performing unsafe actions.|
|Email Spoofing|Forging sender-related email information to make a message appear to come from another source.|
|Sender Attribution|Investigating the apparent origin and infrastructure involved in sending a message.|
|Email Headers|Metadata containing sender, recipient, routing, and message-handling information.|
|Received Headers|Records added by mail servers during message transfer.|
|MX Record|DNS record identifying mail servers responsible for receiving email for a domain.|
|MTA|Component responsible for transferring email between mail servers.|
|MUA|Application used by users to interact with email.|
|MDA|Component responsible for delivering incoming messages to mailboxes.|

---

## 11. Quick Revision

- SMTP is responsible for sending and transferring email.
    
- POP3 and IMAP are used to retrieve email.
    
- Email messages contain headers and a body.
    
- Headers provide metadata about the message and its routing.
    
- The body contains the actual message content.
    
- DNS MX records identify the mail servers responsible for receiving email.
    
- A and AAAA records resolve hostnames to IP addresses.
    
- MUA is the user's email application.
    
- MTA transfers messages between mail servers.
    
- MDA delivers messages to recipient mailboxes.
    
- Multiple MTAs may handle a single email.
    
- `Received` headers help reconstruct the message's routing path.
    
- Header information must be evaluated carefully because some fields can be forged.
    

---
