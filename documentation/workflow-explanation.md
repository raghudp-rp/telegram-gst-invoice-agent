# Nattu Kaka v1.0 - Workflow Explanation

This guide explains the main nodes in the exported n8n workflow in execution order.

## 1. Telegram message intake

**Node:** `TGram msg`

Receives incoming Telegram message updates. The workflow uses the original message later to identify the chat to which the generated invoice PDF must be sent.

## 2. Text or voice decision

**Node:** `If`

Checks whether `message.voice` exists.

- True output: voice message.
- False output: non-voice message, which is passed to the invoice data engine as text.

## 3. Voice processing branch

### `Get a file`

Downloads the voice attachment from Telegram using its file ID.

### `Fix audio filename`

The Code node updates the binary metadata:

- `fileName`: `voice.ogg`
- `fileExtension`: `ogg`
- `mimeType`: `audio/ogg`

This is a metadata correction before transcription. It does not convert the audio content.

### `Transcribe a recording`

Uses the configured OpenAI audio transcription operation to convert the downloaded voice recording into text.

The transcription output then joins the same order-extraction path used by text messages.

## 4. Order extraction

**Node:** `Invoice data engine`

Receives either the Telegram text or the voice transcription. Its system instructions describe its role as extracting and structuring order details. The instructions include Hindi, English and Hinglish input examples and tell this agent not to calculate prices, taxes, discounts or totals.

The agent is connected to an OpenAI Chat Model and a Simple Memory node.

## 5. Invoice preparation

**Node:** `Nattu Kaka`

Receives the structured output from the Invoice Data Engine. Its instructions describe the billing role and contain the configured test business details, product/price list, GST instruction and invoice-generation rules.

Connected components:

- `OpenAI Chat Model`: language model.
- `Simple Memory`: conversation memory.
- `Calculator`: calculation tool.
- `Structured Output Parser`: expected output structure.

The parser's example includes invoice number/date, customer details, item descriptions, quantities, rates, amounts, subtotal, discount, GST amount, grand total and amount in words.

## 6. Prepare document fields

**Node:** `toHTML`

Despite its name, the current Code node prepares line-item values as newline-separated strings. It creates:

- `all_snos`
- `all_names`
- `all_qtys`
- `all_rates`
- `all_amounts`

It also passes through the invoice data received from the billing agent.

These fields are used by the Google Docs placeholder-replacement node.

## 7. Create and populate the invoice document

### `Copy file`

Copies the configured Google Docs invoice template. The sanitised export contains a placeholder where the real template URL must be configured.

### `Update a document`

Replaces the placeholders in the copied document with invoice data and the line-item strings prepared by `toHTML`.

The template must contain the matching placeholder text.

## 8. Export the PDF

**Node:** `Download file`

Uses the Google Drive Download operation with Google Docs conversion configured to PDF (`application/pdf`).

The resulting binary content is the PDF. The exported file metadata may not include the `.pdf` suffix in the filename, even when the extension and MIME type identify it as PDF.

## 9. Correct PDF metadata

**Node:** `File extension correction`

Checks that binary property `data` exists. It then ensures:

- The filename ends in `.pdf`.
- The file extension is `pdf`.
- The MIME type is `application/pdf`.

This corrects file metadata; it does not convert or rewrite the PDF content.

## 10. Send the invoice

**Node:** `Send a document`

Uses Telegram's Send Document operation, with binary sending enabled and input binary field set to `data`. The Chat ID is taken from the originating Telegram message.

## 11. Troubleshooting guide

| Symptom | First place to inspect |
|---|---|
| Telegram message not received | `TGram msg` trigger and Telegram credential |
| Voice message not transcribed | `Get a file`, `Fix audio filename`, and `Transcribe a recording` |
| Text order not extracted | `Invoice data engine` input and system instructions |
| Invoice fields missing | `Nattu Kaka` output and `Structured Output Parser` |
| Line items not appearing in document | `toHTML` output and template placeholders |
| Google Docs copy fails | `Copy file` credential and template reference |
| Placeholder remains unreplaced | `Update a document` mappings and template text |
| PDF export fails | `Download file` Google Docs conversion setting |
| Telegram does not recognise PDF | `File extension correction` binary metadata and Telegram input field |
| PDF sent to wrong chat | `Send a document` Chat ID expression |

Always inspect the execution data at the node where the failure first appears. Avoid changing multiple nodes at once.
