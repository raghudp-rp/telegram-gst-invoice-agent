# Nattu Kaka v1.0 - Release Notes

**Release date:** 27 November 2026  
**Release type:** Initial baseline

## Summary

Nattu Kaka v1.0 is an n8n Cloud workflow that accepts invoice requests through Telegram, supports text and voice input, prepares structured invoice information, creates an invoice from a Google Docs template, exports it as PDF and sends the PDF back to the originating Telegram chat.

## Included capabilities

- Telegram message trigger.
- Text and voice input routing.
- Voice download, OGG metadata correction and transcription.
- AI-assisted order extraction.
- AI-assisted invoice preparation with calculator and structured output parser.
- Google Docs template population.
- Google Drive PDF export.
- PDF filename and MIME metadata correction.
- Telegram document delivery.

## Deployment notes

This release is a manually exported workflow baseline. The sanitised export omits credential bindings and replaces the Google Docs template reference with a placeholder. Reconnect credentials and configure the template reference after import.

## Validation

The workflow owner reports that the basic workflow is working. The PDF file metadata correction was added after observing that the exported PDF filename did not include the `.pdf` suffix when passed to Telegram.

## Known boundaries

- CI/CD deployment is not part of v1.0.
- Automated retry and human approval behaviour require further design.
- Test business and customer data must be replaced with approved configuration before real business use.
