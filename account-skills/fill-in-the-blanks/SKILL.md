---
name: "fill-in-the-blanks"
description: "Use when the user sends a form, application, template, or document with blanks to fill in and wants it completed from what's already known about them."
---

# Fill in the blanks

Complete a form or template using facts the user has already given, and clearly flag anything left to them.

## Inputs and access

- The form: a file, a link, or a photo of it.
- The user's details come from memory, the vault (contact info, addresses), earlier messages, and their files. Never invent a fact; a blank you can't fill stays a question.
- Sensitive values (SIN, bank numbers, passwords, card numbers) go through the vault or a masked form, never typed into chat.

## Workflow

1. Read the form and list every field, noting which are required.
2. Match each field to a known fact. Use the user's standing preferences (for example, a preferred city or mailing address for forms).
3. Fill what you can:
   - Fillable PDF: list fields with `pdftk in.pdf dump_data_fields` or `pypdf`, then fill with `pypdf` and save a copy.
   - Flat PDF or scan: add text at the right spots (e.g. with `pypdf` plus `reportlab`), or rebuild as a clean doc if that's easier for the user.
   - Word or Google Doc template: replace the placeholders in a copy.
   - Web form: hand the box browser the exact values, and stop before the final submit.
4. Ask about the remaining blanks in one short message, grouped together, with your best guess where you have one.
5. Check before returning: every required field filled or flagged, dates and phone numbers in the format the form asks for, names spelled the same everywhere.

## Output

The completed copy as an attachment, plus a short list of the fields you guessed or left for the user.

## Approval boundaries

- Never submit, sign, send, or pay on the user's behalf without their explicit OK in chat.
- Don't overwrite the original form; work on a copy.
- If a field asks for something you don't know, ask. Don't fill it with a placeholder that looks real.