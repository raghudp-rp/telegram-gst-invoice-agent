# Nattu Kaka

**An AI-assisted GST invoice generation workflow built with n8n, Telegram, OpenAI, Google Docs and Google Drive.**

Nattu Kaka accepts invoice requests through Telegram in text or voice form, extracts order details, prepares structured invoice data, populates a Google Docs template, exports the completed document as a PDF, and sends the PDF back to the originating Telegram chat.

## Project Information

| Attribute | Details |
|---|---|
| Project Name | Nattu Kaka |
| Project Version | 1.0 |
| Project Type | AI-assisted Telegram GST Invoice Automation |
| Project Sponsor | Raghavendra Pawar |
| Project Director | Raghavendra Pawar |
| Project Manager | Raghavendra Pawar |
| Product Owner | Raghavendra Pawar |
| Primary Author | Raghavendra Pawar |
| Documentation Support | ChatGPT (AI-assisted drafting and review) GPT-6 |
| AI/ML Engineering | Hybrid: Project Owner, AI assistance and human specialists where required |
| DevOps Engineering | Hybrid: Project Owner, AI assistance and human specialists where required |
| Quality Assurance | Project Owner, supported by AI-assisted test design |
| Orchestration Platform | n8n Cloud |
| Source Repository | Private GitHub repository: `telegram-gst-invoice-agent` |

### Roles and accountability

The Project Sponsor, Project Director, Project Manager and Product Owner responsibilities are currently held by Raghavendra Pawar. This consolidated arrangement reflects the project's current owner-led delivery model. Responsibilities may be delegated as the project grows.

Raghavendra Pawar is the primary author and remains accountable for project direction, requirements, technical decisions, validation, approvals and releases.

ChatGPT acts as an **AI Solution Architect and Technical Copilot**. It provides AI-assisted architecture guidance, implementation support, code and workflow review, troubleshooting, test design and documentation drafting. ChatGPT is an AI assistant, not a human employee or formally accountable project officer.

AI/ML engineering and DevOps activities follow a hybrid model: the Project Owner performs and validates implementation, AI assistance supports design and execution, and human specialists may be involved where needed.

## 1. What it does

The v1.0 workflow supports two input paths:

- **Text:** A Telegram text message is passed to the invoice data extraction stage.
- **Voice:** A Telegram voice message is downloaded, its binary filename metadata is normalised to OGG, and the audio is transcribed before invoice data extraction.

The extracted order is passed to the **Nattu Kaka** billing agent. The agent prepares structured invoice information using the configured business instructions, product/price list, GST rule and calculator tool. The workflow then creates a copy of a Google Docs invoice template, replaces template placeholders, exports the completed document as PDF, corrects the PDF binary metadata, and sends the document to Telegram.

## 2. Main capabilities

- Telegram message intake.
- Text and voice input branching.
- Voice-file metadata correction before transcription.
- Audio transcription.
- Order extraction in Hindi, English and Hinglish, as described in the agent instructions.
- Structured invoice output using an output parser.
- Invoice calculations with a calculator tool.
- Google Docs template population.
- Google Drive PDF export.
- PDF filename and MIME metadata correction.
- Telegram PDF delivery.

The configured example business, product catalogue and customer details in this v1.0 export are test data. Replace them with approved business configuration before using the workflow for real transactions.

## 3. High-level workflow

1. Telegram Trigger receives a message.
2. An IF node checks whether the message contains a voice attachment.
3. Voice messages follow the download, filename-correction and transcription path.
4. Text messages go directly to the invoice data engine.
5. The Invoice Data Engine extracts and structures the order.
6. Nattu Kaka prepares the invoice data using its instructions, chat model, memory, calculator and structured output parser.
7. The `toHTML` Code node creates newline-separated values for the invoice template placeholders.
8. Google Drive copies the configured Google Docs template.
9. Google Docs replaces the invoice placeholders with generated values.
10. Google Drive exports the completed document as PDF.
11. The PDF metadata Code node ensures the binary filename ends in `.pdf` and sets the MIME type to `application/pdf`.
12. Telegram sends the PDF to the originating chat.

See [`documentation/architecture.md`](documentation/architecture.md) and [`documentation/workflow-explanation.md`](documentation/workflow-explanation.md) for details.

## 4. Repository layout

```text
telegram-gst-invoice-agent/
├── README.md
├── CHANGELOG.md
├── .gitignore
├── workflows/
│   ├── v1.0/
│   └── v2.0/
├── documentation/
│   ├── architecture.md
│   ├── workflow-explanation.md
│   ├── setup-guide.md
│   ├── testing-strategy.md
│   └── project-charter.md
├── src/
├── test-data/
└── releases/
```

## 5. Prerequisites

- n8n Cloud.
- Telegram Bot credentials and a Telegram bot.
- OpenAI credentials for transcription and chat-model nodes.
- Google Drive credentials.
- Google Docs access to an invoice template.
- A configured Google Docs template whose placeholders match the fields used by the workflow.

## 6. Security and privacy

- Never commit API keys, bot tokens, OAuth secrets, credential exports or `.env` files.
- Do not commit real customer invoices, personal data or production customer lists.
- Keep production credentials inside n8n's credential store.
- Keep the real Google Docs template URL and private configuration out of Git.
- The sanitised workflow is intended as a source-controlled reference. Reconnect credentials and configure environment-specific values after import.
- A private GitHub repository reduces exposure but does not replace secret management.

## 7. Known v1.0 boundaries

- v1.0 is an n8n workflow export, not a standalone application.
- The workflow relies on externally configured n8n credentials and a Google Docs template.
- Business details and the product catalogue are embedded in the AI Agent instructions as test configuration.
- AI-generated invoice data must be validated before use for actual accounting or tax compliance.
- The exported workflow does not provide a complete automated CI/CD pipeline.
- Failure handling, retries, delivery-status reconciliation and human approval paths are candidates for future versions and must be designed and tested before production use.

## 8. Versioning approach

- **v1.0:** Working baseline. Export and upload manually.
- **v2.0:** A separate n8n workflow. Introduce GitHub Actions for automated validation and n8n API-based deployment after the deployment process is designed and tested.

See [`CHANGELOG.md`](CHANGELOG.md) for release history and [`documentation/project-charter.md`](documentation/project-charter.md) for project governance.
