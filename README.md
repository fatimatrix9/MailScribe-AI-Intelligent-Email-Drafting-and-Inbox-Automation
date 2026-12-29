# MailScribe AI — Intelligent Email Drafting and Inbox Automation System

**Context-aware email assistance with human-controlled delivery**

![n8n](https://img.shields.io/badge/Automation-n8n-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/AI-GPT--4o--mini-412991?logo=openai&logoColor=white)
![Gmail](https://img.shields.io/badge/Email-Gmail-EA4335?logo=gmail&logoColor=white)
![OAuth2](https://img.shields.io/badge/Authentication-OAuth2-2563EB)
![JSON](https://img.shields.io/badge/Workflow-JSON-4B5563?logo=json&logoColor=white)

**Project maintainer:** Fatima Ali  
**University:** Middlesex University Dubai  
**Degree:** BSc Artificial Intelligence and Data Science

## Overview

MailScribe AI is an intelligent email productivity prototype that monitors unread Gmail messages and uses a language model to compose context-sensitive draft replies. It connects Gmail, the OpenAI GPT-4o-mini model and n8n workflow orchestration to reduce the repetitive effort involved in preparing routine correspondence.

The workflow retrieves a message's sender, subject, content and conversation identifiers. It passes the sender, subject and body to an AI agent instructed to match the formality of the incoming email and address its main points in concise, plain-text language. The generated response is saved in Gmail as a draft associated with the original conversation.

The important design distinction is that **the automation creates drafts rather than sending email automatically**. The account holder can inspect, edit or discard each proposed reply before deciding whether it should be sent.

This repository contains the importable workflow and two supplied demonstration screenshots. Gmail itself is the review interface; there is no separate web application or frontend code in the archive.

## Contents

- [Business problem](#business-problem)
- [Core functionality](#core-functionality)
- [System architecture](#system-architecture)
- [Workflow implementation](#workflow-implementation)
- [Data handling and reply generation](#data-handling-and-reply-generation)
- [Demonstration screenshots](#demonstration-screenshots)
- [Technology stack](#technology-stack)
- [Project structure](#project-structure)
- [Installation and configuration](#installation-and-configuration)
- [Testing and limitations](#testing-and-limitations)

## Business problem

Email remains a common communication channel for organizations, university teams and independent professionals. Preparing replies often involves repetitive work: identifying the sender's request, selecting an appropriate tone, summarizing the necessary points and writing a response within the same conversation.

Manual review remains valuable because messages may require contextual knowledge, careful interpretation or decisions that an AI model cannot reliably make.

MailScribe AI demonstrates a human-in-the-loop approach that automates initial drafting while leaving the final decision with the user. Possible use cases include enquiry handling, routine administrative replies, collaboration requests and professional correspondence. These are proposed use cases, not verified production deployments.

## Core functionality

- **Inbox monitoring:** The Gmail trigger is configured to poll every minute and filter for unread messages.
- **Message normalization:** Relevant fields are mapped to a consistent data structure before model processing.
- **Context-sensitive generation:** The AI agent uses the sender, subject and email body as the context for a proposed reply.
- **Tone adaptation:** The prompt requests friendly language for informal messages and polite, professional language for formal correspondence.
- **Plain-text drafting:** The model is instructed to produce concise text without Markdown or HTML formatting.
- **Conversation continuity:** The original thread identifier is passed to the Gmail draft operation.
- **Human approval:** The workflow does not contain a send-email node. A user must review and send the draft separately.
- **Portable automation:** The n8n workflow is provided as a single JSON export that can be imported into another compatible environment.

## System architecture

```mermaid
flowchart LR
    A[Gmail inbox] --> B[Unread email trigger]
    B --> C[Normalize email fields]
    C --> D[Generate draft response]
    E[OpenAI GPT-4o-mini] --> D
    D --> F[Create Gmail draft]
    F --> G[Human review in Gmail]
    G --> H{Approve?}
    H -->|Yes| I[Manually send]
    H -->|No| J[Edit or discard]
```

The first five functional nodes belong to the supplied n8n export, including the connected language model. Human review and the decision to send are external actions in Gmail, not automated steps.

## Workflow implementation

The export contains **five nodes** with four main-chain steps and one language-model connection.

| Node | Function |
| --- | --- |
| New Unread Email | Monitors Gmail for new unread messages |
| Workflow Configuration | Maps the retrieved message to named fields |
| Generate Draft Response | Supplies the email context and drafting instructions to the AI agent |
| OpenAI Chat Model | Provides GPT-4o-mini to the agent |
| Create Draft | Creates a Gmail draft using the generated text and original thread ID |

### 1. Inbox monitoring

The first node uses the Gmail Trigger integration with the unread-message filter and an every-minute polling schedule. The export requests the non-simplified message representation so subsequent expressions can access subject, sender and body fields.

This filter is a selection mechanism, not a policy-based classification system. It does not distinguish private correspondence, spam, automated notifications or messages that do not require a reply.

### 2. Message normalization

The Workflow Configuration node uses n8n's field mapping to make data available under consistent names.

| Field | Source | Purpose |
| --- | --- | --- |
| `emailSubject` | Incoming message subject | Draft subject and context |
| `emailFrom` | Parsed sender text | Recipient and context |
| `emailBody` | Plain-text body, falling back to HTML | Main context for reply generation |
| `emailId` | Gmail message ID | Retains the message identifier |
| `threadId` | Gmail conversation ID | Associates the draft with the conversation |

The message ID is retained in the field mapping but is not subsequently used as a separate reply header by the supplied draft node.

The body expression uses the text representation when available and falls back to the raw HTML representation. Users should consider preprocessing HTML, quoted history and unnecessary signature content before integrating this with a real inbox.

### 3. AI-assisted drafting

The Generate Draft Response node receives a prompt assembled from the normalized sender, subject and body. The OpenAI Chat Model node is attached as its language-model input and is configured with GPT-4o-mini.

The current prompt asks the model to:

1. Identify and address the main points in the message.
2. Use a modern, approachable style.
3. Match the formality of the incoming correspondence.
4. Keep the response short and clear.
5. Output plain text without formatting.

These are instructions to the model rather than deterministic checks. The model may misunderstand a request, generate unsupported claims or create commitments that the account holder did not authorize.

The supplied system prompt retains its existing inbox identity and sign-off, so customize those fields for your actual name or organization before enabling it. No changes have been made to the original prompt or executable workflow.

### 4. Create draft

The final Gmail node uses the draft resource. It assigns:

- Subject: `Re: ` followed by the original subject.
- Message: the generated agent output.
- Thread ID: the original Gmail conversation ID.
- Recipient: the original sender text.

The export does not implement a separate reply-to address check, recipient validation or subject-prefix normalization. Thread association and address parsing should be verified with real, controlled test messages after connecting an account.

The intended result is a draft in the original conversation, ready for manual review. The automation contains no send operation.

## Data handling and reply generation

The example below illustrates the shape of normalized data. It uses fictional names and messages; it is not a record from the included demonstration.

```json
{
  "emailSubject": "Meeting availability",
  "emailFrom": "Example Contact <contact@example.com>",
  "emailBody": "Hello, could we arrange a short meeting next week?",
  "emailId": "example-message-id",
  "threadId": "example-thread-id"
}
```

A possible draft response could be:

```text
Hello,

Thank you for reaching out. I'd be happy to arrange a short
meeting next week. Could you share a few suitable time slots?

Best regards
```

This is illustrative text, not captured model output. The actual workflow uses its configured system-message signature and can produce different responses.

The following decisions remain with the email account holder:

- Whether the incoming message warrants a reply.
- Whether the draft accurately reflects the intended meaning.
- Whether any proposed dates, commitments or statements are correct.
- Whether the recipient and thread are appropriate.
- Whether the response should be edited, discarded or manually sent.

## Demonstration screenshots

### Complete n8n workflow

![n8n workflow canvas illustrating inbox monitoring, field mapping, AI draft generation and Gmail draft creation](screenshots/workflow-overview-execution.png)

The supplied workflow capture illustrates the connected Gmail trigger, configuration, generation and draft creation steps.

### Generate Draft Response node

![AI agent node showing the email context, generation instructions and draft output](screenshots/generate-draft-response-node.png)

The screenshot illustrates the relationship between the incoming message, prompt configuration and generated text.

The supplied images are unchanged demonstration captures. Review them for email addresses, names, message content, account details and identifiers before publishing any public repository; the archive is not a redacted screenshot set.

## Technology stack

| Technology | Role in the project |
| --- | --- |
| n8n | Workflow orchestration, scheduling and integrations |
| Gmail | Incoming messages, conversation identifiers and draft storage |
| Gmail OAuth2 | Authenticated access through configured n8n credentials |
| OpenAI GPT-4o-mini | Natural-language response generation |
| n8n AI Agent integration | Prompt-based drafting with a connected chat model |
| JSON | Portable, importable workflow representation |

## Project structure

```text
MailScribe-AI-Intelligent-Email-Drafting-and-Inbox-Automation/
├── .gitignore
├── MailScribe-AI-workflow.json
├── README.md
└── screenshots/
    ├── generate-draft-response-node.png
    └── workflow-overview-execution.png
```

The supplied workflow JSON has been preserved byte-for-byte under a new external filename. The screenshot contents have also been preserved and organized into a dedicated directory. The ignore file includes additional exclusions for common local credential exports.

## Installation and configuration

### Prerequisites

- An n8n environment supporting the Gmail Trigger, Gmail, Set and AI Agent nodes in the export.
- A Gmail account that you are authorized to connect.
- Valid Gmail OAuth2 credentials with the scopes necessary for the intended operations.
- OpenAI API credentials and access to GPT-4o-mini or a deliberately selected compatible model.
- Permission to process the selected email content using the external model.

### Import the workflow

1. Open n8n and import `MailScribe-AI-workflow.json` from this repository.
2. Keep the workflow inactive while configuring and testing.
3. Open the **New Unread Email** and **Create Draft** nodes and connect your Gmail credentials.
4. Open the **OpenAI Chat Model** node and select your own OpenAI credentials.
5. Review the Gmail polling schedule and filters. For testing, restrict processing to controlled test messages or a dedicated test inbox.
6. Open **Generate Draft Response** and customize its system-message identity, sign-off, tone and content boundaries.
7. Test the workflow with a non-sensitive message and inspect the draft in Gmail.
8. Confirm that the recipient, subject, thread and contents are correct and that no email is sent automatically.
9. Activate only after reviewing privacy, access and operational safeguards.

The original export is inactive. Its credential association records contain identifiers and names associated with the previous environment, not transferable account access. Reconnect credentials through n8n rather than pasting secret values into JSON.

## Testing and limitations

The archive is a lightweight automation prototype, not a complete production email agent.

- Incoming emails contain untrusted text. They can include misleading instructions or attempts to influence the AI. The supplied workflow does not isolate instructions from message content or enforce output policy checks.
- Email contents, including the sender and subject, are submitted to the configured OpenAI model. Data-handling authorization, applicable privacy requirements and retention policies should be reviewed before using real accounts.
- The prompt does not provide verified organization knowledge or an authoritative calendar. AI-generated drafts may include invented information, commitments or inappropriate tone.
- The workflow does not classify which messages warrant a response or explicitly deduplicate generated drafts. Review polling behavior and repeated processing before continuous use.
- The HTML fallback does not implement a separate sanitization or preprocessing stage.
- The draft node uses sender text directly and preserves the existing thread ID. Test special cases such as aliases, reply-to headers, forwarded mail and subject changes.
- Cost and processing volume depend on inbox traffic, model usage and the n8n environment.
- The workflow's automatic action is draft creation only; reviewing a draft remains important even if it appears complete.

### Suggested validation checklist

| Test | Expected behavior |
| --- | --- |
| Formal synthetic message | A concise, professional draft is generated |
| Casual synthetic message | A friendly draft is generated |
| Missing plain-text body | HTML fallback is used, if supplied |
| Existing Gmail conversation | Draft is associated with the intended thread |
| Unread email filter | Test messages are selected as configured |
| Gmail draft operation | A draft appears without sending a message |
| Untrusted instructions in email | Review output carefully; current workflow has no dedicated defense |

These are manual validation scenarios, not completed integration-test results. Static verification of the delivered package covers JSON parsing, workflow connections, field-expression node references and image paths. Live Gmail and OpenAI execution has not been performed.

## Future development

Potential extensions include a dedicated approval dashboard, email categorization, recipient and reply-to validation, configurable response templates, duplicate-draft prevention, confidential-content filtering and more comprehensive prompt-injection safeguards. These additions are proposed rather than implemented in the current workflow.
