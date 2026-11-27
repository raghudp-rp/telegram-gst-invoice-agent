# Nattu Kaka v1.0 - Testing Strategy

## 1. Objective

Verify that Nattu Kaka v1.0 correctly accepts Telegram text and voice requests, extracts order details, prepares invoice data, creates a populated Google Docs invoice, exports it as PDF and sends the PDF to the originating Telegram chat.

## 2. Test approach

Use test customers and test business data. Do not use real customer information in repository test fixtures.

For each test, inspect the n8n execution and identify the first node where the actual output differs from the expected result.

## 3. Functional test cases

| ID | Scenario | Expected result |
|---|---|---|
| NK-001 | Send a text order through Telegram | Text path reaches `Invoice data engine`. |
| NK-002 | Send a voice order through Telegram | Voice path downloads the audio and reaches transcription. |
| NK-003 | Inspect downloaded voice binary | Binary metadata is set to OGG and `audio/ogg`. |
| NK-004 | Inspect transcription output | Recognisable order text is produced for extraction. |
| NK-005 | Submit an order with multiple line items | Extracted output contains the expected items and quantities. |
| NK-006 | Inspect billing agent output | Output conforms to the configured structured invoice format. |
| NK-007 | Check calculations | Subtotal, discount, GST and grand total match an independently calculated expected result. |
| NK-008 | Create the Google Docs copy | A new copy of the configured invoice template is created. |
| NK-009 | Populate the document | Expected placeholders are replaced with invoice data. |
| NK-010 | Export as PDF | Download node produces non-empty PDF binary data. |
| NK-011 | Inspect PDF metadata | Binary property `data` has `.pdf`, extension `pdf`, and MIME type `application/pdf`. |
| NK-012 | Send PDF to Telegram | Telegram receives a document in the originating chat. |
| NK-013 | Open the received document | The downloaded file opens as a valid PDF. |
| NK-014 | Send a non-order or incomplete request | Agent asks for clarification or follows its configured handling instructions rather than inventing missing data. |

## 4. Calculation verification

Use a small, known test order and independently calculate:

- Line amount = quantity × unit rate.
- Subtotal = sum of line amounts.
- Discount = as specified by the test case.
- GST = according to the configured test rule.
- Grand total = subtotal − discount + GST, where that is the configured business rule.

The expected formula must be checked against the business's actual tax and discount policy before production use.

## 5. Integration checks

- Telegram trigger receives the expected message update.
- Telegram file download returns a binary file for voice messages.
- OpenAI transcription receives the correct audio binary.
- Chat-model nodes execute with the configured credentials.
- Google Drive can copy the invoice template.
- Google Docs can replace all required placeholders.
- Google Drive PDF export returns non-empty binary data.
- Telegram accepts the PDF document binary.

## 6. Regression testing

After changing any node, rerun the relevant test and the end-to-end text and voice cases.

Changes to any of these components should trigger a full regression test:

- Telegram trigger or routing.
- Voice filename handling or transcription.
- Agent prompts or structured output parser.
- Calculator or invoice calculations.
- Template placeholders or Google Docs mappings.
- PDF export or metadata correction.
- Telegram document delivery.

## 7. Release acceptance criteria

A v1.0 baseline test passes when:

1. Text input completes successfully.
2. Voice input completes successfully.
3. Invoice fields are populated correctly for the test cases.
4. Calculations match independent expected results.
5. The Google Docs template is populated.
6. A valid PDF is exported.
7. The PDF filename and MIME metadata are correct.
8. Telegram receives the PDF in the originating chat.

## 8. Test evidence

For a release, retain non-sensitive evidence such as:

- n8n execution IDs or screenshots with private information redacted.
- Sanitised sample input and expected output.
- Calculation verification results.
- Confirmation that the PDF opens and is delivered.

Do not commit real invoices, customer details, access tokens or credentials as test evidence.
