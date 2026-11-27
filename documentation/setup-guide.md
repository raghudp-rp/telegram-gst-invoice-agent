# Nattu Kaka v1.0 - Setup Guide

This guide describes the configuration required to import and run the sanitised workflow in an n8n environment.

## 1. Prerequisites

- An n8n Cloud workspace.
- A Telegram bot and Telegram credentials configured in n8n.
- OpenAI credentials configured in n8n for the chat-model and transcription nodes.
- Google Drive credentials with access to the invoice template.
- Google Docs access to the invoice template.
- A copy of the sanitised workflow JSON.

## 2. Import the workflow

1. Open the n8n workspace.
2. Use the workflow import option to import the sanitised JSON.
3. Open the imported workflow and review all nodes.
4. Save it under the intended workflow name, for example `Nattu Kaka v1.0 - Imported`.
5. Do not activate it until all credentials and configuration values have been reviewed.

The workflow's internal exported name is `Billing Agent`; the main AI Agent node is named `Nattu Kaka`. The project/release name is Nattu Kaka.

## 3. Reconnect credentials

The GitHub-sanitised export omits credential bindings. Reconnect credentials in the relevant nodes:

- Telegram Trigger (`TGram msg`).
- Telegram file download (`Get a file`).
- OpenAI transcription (`Transcribe a recording`).
- OpenAI Chat Model nodes.
- Google Drive (`Copy file` and `Download file`).
- Google Docs (`Update a document`).
- Telegram document delivery (`Send a document`).

Credential labels and node configuration can differ across n8n versions. Select the appropriate existing credential in the node's credential selector.

## 4. Configure the Google Docs template

The sanitised `Copy file` node contains a placeholder instead of the original template URL.

1. Open `Copy file`.
2. Set the File ID/URL to the approved Google Docs invoice template.
3. Confirm the connected Google account has permission to copy the template.
4. Confirm the template contains all placeholder strings referenced in `Update a document`.
5. Keep the real template URL out of Git and public documentation.

## 5. Review business instructions

The AI Agent system messages contain test business details and a test product catalogue.

Before real use:

- Replace test business details with approved business configuration.
- Verify product names and prices.
- Verify the GST treatment and rates with the business's accounting requirements.
- Review invoice numbering and date rules.
- Confirm the required customer information.
- Test the output against known examples.

Do not assume that a generated invoice is legally or tax compliant merely because the workflow completes successfully.

## 6. Test before activation

Follow the cases in `testing-strategy.md`.

At minimum:

- Send a text order.
- Send a voice order.
- Verify the extracted customer and item details.
- Verify calculations independently.
- Open the resulting PDF.
- Confirm that Telegram receives a file with a `.pdf` filename.
- Confirm that the document is delivered to the originating chat.

## 7. Activation

Only activate the workflow after:

- All credentials are connected.
- The Google Docs template reference is configured.
- Test business instructions have been reviewed.
- Text and voice tests have passed.
- The workflow's failure behaviour is understood.

Keep the original working workflow as a separate baseline. Do not experiment directly on the only working production workflow.
