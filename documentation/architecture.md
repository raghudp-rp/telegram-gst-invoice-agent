# Nattu Kaka v1.0 - Architecture

## 1. Purpose

This document describes the architecture visible in the sanitised n8n workflow export for Nattu Kaka v1.0.

The workflow receives invoice requests through Telegram, supports text and voice input, prepares structured invoice data through AI Agent nodes, creates a Google Docs invoice from a template, exports it as PDF and sends the PDF to the originating Telegram chat.

## 2. System context

```text
User
  |
  | Text message or voice message
  v
Telegram Bot
  |
  v
n8n Cloud workflow
  |
  +--> Voice path: Download audio -> Correct audio metadata -> Transcribe
  |                                                       |
  +--> Text path -----------------------------------------+
                                                          |
                                                          v
                                               Invoice Data Engine
                                                          |
                                                          v
                                                     Nattu Kaka
                                                          |
                                                          v
                                                Structured invoice data
                                                          |
                                                          v
                                                      toHTML
                                                          |
                                                          v
                                              Google Drive: Copy template
                                                          |
                                                          v
                                              Google Docs: Replace fields
                                                          |
                                                          v
                                              Google Drive: Export PDF
                                                          |
                                                          v
                                           Correct PDF binary file metadata
                                                          |
                                                          v
                                                Telegram: Send document
                                                          |
                                                          v
                                                        User
```

## 3. Components

| Component | n8n node | Responsibility |
|---|---|---|
| Telegram intake | `TGram msg` | Receives Telegram message updates. |
| Input router | `If` | Checks whether `message.voice` exists. |
| Voice download | `Get a file` | Downloads the Telegram voice file. |
| Audio metadata normaliser | `Fix audio filename` | Sets the binary filename to `voice.ogg`, extension to `ogg`, and MIME type to `audio/ogg`. |
| Speech transcription | `Transcribe a recording` | Transcribes the downloaded audio. |
| Invoice extraction model | `OpenAI Chat Model1` | Supplies the language model to the Invoice Data Engine. |
| Extraction memory | `Simple Memory1` | Provides the Invoice Data Engine with its configured memory node. |
| Order extraction agent | `Invoice data engine` | Extracts and structures order details from text or transcription. |
| Billing model | `OpenAI Chat Model` | Supplies the language model to Nattu Kaka. |
| Billing memory | `Simple Memory` | Provides Nattu Kaka with its configured memory node. |
| Calculation tool | `Calculator` | Makes a calculator tool available to Nattu Kaka. |
| Output validation/shape | `Structured Output Parser` | Defines the expected structured invoice output shape. |
| Billing agent | `Nattu Kaka` | Produces invoice data using the billing instructions and tools. |
| Template data preparation | `toHTML` | Builds newline-separated values from invoice line items for template placeholders. |
| Template copy | `Copy file` | Copies the configured Google Docs invoice template. |
| Document population | `Update a document` | Replaces placeholders in the copied Google Docs document. |
| PDF export | `Download file` | Exports the Google Docs document as PDF. |
| PDF metadata normaliser | `File extension correction` | Ensures the binary filename ends in `.pdf`, extension is `pdf`, and MIME type is `application/pdf`. |
| Telegram delivery | `Send a document` | Sends the PDF binary to the originating Telegram chat. |

The exported workflow contains 19 nodes. Some nodes are AI subnodes connected to agents through model, memory, tool or output-parser connections rather than the main execution path.

## 4. Main execution paths

### 4.1 Text input

1. `TGram msg` receives the Telegram update.
2. `If` checks for a voice attachment.
3. If no voice attachment exists, the false output proceeds to `Invoice data engine`.
4. The text prompt is taken from `message.text` or `text`.
5. The order extraction and invoice generation path continues.

### 4.2 Voice input

1. `TGram msg` receives the Telegram update.
2. `If` detects `message.voice`.
3. `Get a file` downloads the voice attachment.
4. `Fix audio filename` normalises the binary metadata to OGG.
5. `Transcribe a recording` produces text from the audio.
6. The transcript proceeds to `Invoice data engine`.

### 4.3 Invoice generation and delivery

1. `Invoice data engine` extracts order information.
2. `Nattu Kaka` receives the structured output.
3. The billing agent uses its system instructions, language model, memory, calculator and structured output parser.
4. `toHTML` creates line-item strings for the document template.
5. `Copy file` copies the Google Docs template.
6. `Update a document` replaces template placeholders.
7. `Download file` exports the Google Docs file as PDF.
8. `File extension correction` sets the PDF filename and MIME metadata.
9. `Send a document` sends the binary file to the Telegram chat ID from the original Telegram message.

## 5. Important data contracts

### Telegram input

The workflow expects Telegram message updates. The router checks `message.voice` to identify voice input. The text path uses `message.text`; the post-transcription path uses `text`.

### Invoice output

The structured output parser contains an example schema with fields including:

- `invoice_number`
- `invoice_date`
- `customer_name`
- `customer_email`
- `items` (with `name`, `qty`, `rate`, `amount`)
- `subtotal`
- `discount`
- `gst_amount`
- `grand_total`
- `amount_in_words`

The actual agent output must conform to the configured parser schema and downstream template mappings.

### Document template

The Google Docs template must contain the placeholder strings configured in the `Update a document` node. The node maps invoice fields and line-item values to template placeholders.

### PDF binary

The PDF binary is expected under the binary property `data`. The metadata correction node sets:

- Filename suffix: `.pdf`
- File extension: `pdf`
- MIME type: `application/pdf`

The Telegram node is configured to send binary data from `data`.

## 6. External dependencies

- Telegram Bot API.
- OpenAI transcription and chat-model services.
- Google Drive API.
- Google Docs API.
- n8n Cloud runtime.

These services require credentials configured in n8n. The sanitised export does not contain working credential bindings or the production template URL.

## 7. Configuration boundaries

The exported workflow includes test business instructions and a test product catalogue in its AI Agent prompts. These are configuration values embedded in the workflow, not a separate product database.

The Google Docs template reference is represented by a placeholder in the sanitised export and must be configured in the target n8n environment.

## 8. Operational and design considerations

- Validate AI-generated invoice data before issuing real invoices.
- Verify GST rates and tax rules with the business's accounting requirements.
- Treat Telegram, Google and OpenAI availability as external dependencies.
- Define retry and failure-handling behaviour for transcription, document creation, PDF export and Telegram delivery.
- Avoid duplicate invoice issuance when retrying failed executions.
- Keep credentials and private business configuration outside Git.
- Test both text and voice paths after importing or changing the workflow.
