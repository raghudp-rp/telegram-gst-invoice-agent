# Nattu Kaka - Project Charter

| Document Attribute | Details |
|---|---|
| Project | Nattu Kaka |
| Baseline Version | 1.0 |
| Charter Status | Initial project charter |
| Project Sponsor | Raghavendra Pawar |
| Project Director | Raghavendra Pawar |
| Project Manager | Raghavendra Pawar |
| Primary Author | Raghavendra Pawar |
| AI Technical Advisor | ChatGPT (AI Solution Architect and Technical Copilot) |
|Model powering ChatGPT responses |	GPT-6 |
| Platform | n8n Cloud |
| Repository | `telegram-gst-invoice-agent` (private GitHub repository) |

## 1. Project Purpose

Nattu Kaka is an AI-assisted invoice automation project. Its initial objective is to accept invoice requests through Telegram, interpret text and voice messages, extract order details, prepare structured invoice information, generate a GST invoice using a Google Docs template, export the document as PDF and return the PDF through Telegram.

The project also establishes a disciplined software delivery approach using documentation, Git version control, GitHub and a staged CI/CD roadmap.

## 2. Project Objectives

1. Provide a simple Telegram-based interface for invoice requests.
2. Support both text and voice-based order input.
3. Extract customer, product, quantity and pricing information from user messages.
4. Prepare structured invoice data and calculate invoice amounts according to configured business rules.
5. Generate an invoice document using a Google Docs template.
6. Export the invoice as PDF and deliver it to the originating Telegram chat.
7. Maintain versioned workflow exports and project documentation in a private GitHub repository.
8. Introduce automated validation and API-based deployment as part of Version 2.0.

## 3. Project Scope

### In scope for v1.0

- Telegram message trigger.
- Text and voice input routing.
- Voice-file download, metadata correction and transcription.
- AI-assisted order extraction.
- AI-assisted invoice preparation.
- Structured output parsing and calculator-tool integration.
- Google Docs template copy and placeholder replacement.
- Google Drive PDF export.
- PDF filename and MIME metadata correction.
- Telegram PDF delivery.
- Manual workflow export and source control.
- Initial technical and operational documentation.

### Planned for v2.0

The following are candidates for Version 2.0 and require detailed design and approval before implementation:

- A separate n8n workflow for v2.0.
- GitHub Actions-based continuous integration.
- Automated workflow JSON validation and code tests.
- Controlled deployment using the n8n API.
- Release approvals and deployment safeguards.
- Improved error handling, retry policy and human-in-the-loop exception handling.
- More maintainable configuration and reusable components.

### Out of scope unless separately approved

- Direct integration with accounting or ERP systems.
- Automatic filing of GST returns.
- Legal or tax advisory decisions.
- Production use with real customer information before business, tax and security validation.
- Unreviewed autonomous changes to the production workflow.

## 4. Project Organisation and Governance

The project currently follows an owner-led structure. One person holds the Project Sponsor, Project Director, Project Manager and Product Owner responsibilities. This is intentional for the current project scale; responsibilities may be delegated as the project grows.

| Role | Assigned to | Key responsibilities |
|---|---|---|
| Project Sponsor | Raghavendra Pawar | Owns the business purpose, provides direction, approves scope and authorises releases. |
| Project Director | Raghavendra Pawar | Provides overall project oversight, resolves priorities and ensures alignment with project objectives. |
| Project Manager | Raghavendra Pawar | Plans and coordinates work, manages milestones, tracks risks and dependencies, and maintains project documentation. |
| Product Owner | Raghavendra Pawar | Defines user needs, prioritises features and accepts delivered functionality. |
| Primary Author | Raghavendra Pawar | Owns the project artefacts and is accountable for their accuracy and approval. |
| AI/ML Engineering | Hybrid: Project Owner, AI assistance and human specialists where required | Designs and validates agent behaviour, prompts, model integration, structured outputs and AI-related controls. |
| DevOps Engineering | Hybrid: Project Owner, AI assistance and human specialists where required | Manages Git/GitHub practices, workflow packaging, CI/CD design, deployment automation and operational safeguards. |
| Quality Assurance | Project Owner, supported by AI-assisted test design and human specialists where required | Defines tests, validates outcomes, records defects and confirms release acceptance. |
| AI Solution Architect and Technical Copilot | ChatGPT - GPT-6| Provides architecture guidance, technical explanations, implementation assistance, code/workflow review, troubleshooting, test design and documentation drafting. |

### Accountability

The Project Sponsor and designated human project owner retain final accountability for requirements, business decisions, security, validation, production approval and release decisions.

ChatGPT is an AI assistant. It is not a human employee, project officer, independent approver or accountable owner. Its outputs must be reviewed and validated by the Project Owner.

## 5. Delivery Approach

The project will use an incremental delivery approach.

### Version 1.0 - Baseline

- Preserve the working n8n workflow.
- Export and sanitise the workflow JSON for source control.
- Create project documentation.
- Upload the baseline manually to the private GitHub repository.
- Record the initial release and known limitations.

### Version 2.0 - Controlled automation

- Develop in a separate n8n workflow.
- Maintain changes through Git and GitHub.
- Use GitHub Actions for continuous integration checks.
- Use the n8n API for controlled deployment.
- Introduce approval, testing and rollback considerations before production deployment.

## 6. Deliverables

| Deliverable | Target version |
|---|---|
| Working Telegram invoice workflow | v1.0 |
| Sanitised n8n workflow export | v1.0 |
| README and project documentation | v1.0 |
| Project charter and governance details | v1.0 |
| GitHub repository and version history | v1.0 |
| Separate improved n8n workflow | v2.0 |
| Automated validation pipeline | v2.0 |
| n8n API-based deployment pipeline | v2.0 |
| Release and rollback procedure | v2.0 |

## 7. Quality and Acceptance Principles

A release should not be considered complete solely because the n8n workflow executes without an error.

Acceptance should include:

- Text and voice input tests.
- Validation of extracted customer and item details.
- Independent verification of calculations and configured tax rules.
- Verification of Google Docs placeholder replacement.
- Confirmation that the exported PDF is valid and correctly named.
- Confirmation that Telegram receives the document in the intended chat.
- Review of security, credentials and private data handling.
- Documentation of known limitations and release contents.

## 8. Risks and Controls

| Risk | Control |
|---|---|
| Incorrect AI extraction or invoice values | Validate structured output and independently test calculations. |
| Incorrect tax configuration | Confirm business tax rules with an appropriate accounting/tax professional before real use. |
| Credential or customer-data exposure | Keep secrets in n8n credentials and exclude sensitive files/data from Git. |
| External service outage | Define retry and exception-handling behaviour. |
| Duplicate invoice or message on retry | Design idempotency and delivery-status controls before automating retries. |
| Deployment breaks working workflow | Keep v1.0 unchanged, develop v2.0 separately and require validation before promotion. |
| AI-generated code or documentation contains errors | Human review and testing remain mandatory. |

## 9. Change Management

Changes to workflow logic, agent prompts, calculations, integrations or deployment configuration should be documented.

For v1.0, workflow changes are exported and committed manually. For v2.0, changes will be reviewed and validated through the planned GitHub Actions pipeline.

The Project Sponsor/Project Owner approves scope changes and production releases.

## 10. Assumptions and Dependencies

- The n8n Cloud environment remains available.
- Telegram, OpenAI, Google Drive and Google Docs integrations are configured and authorised.
- The invoice template and its placeholders remain compatible with the workflow.
- Test business information is replaced with approved configuration before real business use.
- Required API access and n8n plan capabilities are confirmed before implementing automated deployment.

## 11. Approval

This charter records the agreed project organisation and delivery direction. It is a project document prepared with AI assistance and becomes the working baseline after review and approval by the Project Sponsor.

| Approval role | Name | Approval status |
|---|---|---|
| Project Sponsor | Raghavendra Pawar | Pending owner review |
| Project Director | Raghavendra Pawar | Pending owner review |
| Project Manager | Raghavendra Pawar | Pending owner review |
