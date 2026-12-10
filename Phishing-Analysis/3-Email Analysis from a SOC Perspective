
Email analysis is an important part of security operations because phishing and malicious email campaigns are common initial access techniques.

A SOC analyst may receive a suspicious email reported by an employee or detected by an email security solution.

The investigation should examine both the message metadata and its actual content.

### Basic Investigation Workflow

#### Step 1: Examine the Sender

Review:

- `From`
    
- `Reply-To`
    
- `Return-Path`
    
- Sender domain
    
- Display name
    

Look for unexpected addresses, suspicious domains, and mismatches between sender-related fields.

#### Step 2: Inspect the Email Headers

Review the complete headers rather than relying only on the information displayed by the email client.

Pay attention to:

- `Received`
    
- `Message-ID`
    
- `Date`
    
- `From`
    
- `Reply-To`
    
- `Return-Path`
    

Determine whether the routing information is consistent with the claimed sender and the organization's trusted mail infrastructure.

#### Step 3: Analyze the Email Body

Inspect:

- Message wording.
    
- HTML content.
    
- Embedded links.
    
- External resources.
    
- Suspicious buttons.
    
- Unexpected requests for credentials or sensitive information.
    

Do not assume that a professional-looking email is legitimate.

#### Step 4: Inspect Links and Attachments

Check whether:

- The displayed link matches its actual destination.
    
- The destination domain is suspicious.
    
- The email contains unexpected attachments.
    
- The attachment type is consistent with the message.
    
- The message attempts to create urgency or pressure the recipient.
    

Suspicious files and URLs should be handled using approved security analysis procedures.

#### Step 5: Correlate with Other Security Data

Where available, correlate the email with:

- Email security gateway logs.
    
- SIEM events.
    
- Endpoint detection alerts.
    
- Proxy and DNS logs.
    
- Authentication logs.
    
- Reports from other users.
    

#### Step 6: Document the Findings

Record:

- Why the email was considered suspicious.
    
- Relevant sender and recipient information.
    
- Important header observations.
    
- Suspicious URLs or attachments.
    
- Related security events.
    
- Actions taken during the investigation.
    

---
