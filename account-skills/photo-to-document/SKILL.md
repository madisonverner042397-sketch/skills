---
name: "photo-to-document"
description: "Use when the user sends a photo or screenshot of a paper document, form, receipt, letter, or handwritten note and wants it turned into text, a clean PDF, or a fillable copy."
---

# Photo to document

Turn a phone photo of paper into something usable: text, a clean PDF, or a fillable form.

## Inputs and access

- One or more photos or screenshots, and what the user wants back (text, a PDF, a filled form).

## Workflow

1. Look at each image to confirm what it is and that the text is readable. If it's blurry, cut off, or glare-covered, ask for a retake and say what to fix.
2. Clean the image on the box: straighten, crop, and boost contrast (ImageMagick or Python with Pillow and OpenCV).
3. Extract the text with OCR (`tesseract`, installing it if missing), then check it against the image and fix obvious OCR errors. Mark any word you can't read as [unclear] rather than guessing.
4. Produce what they asked for:
   - Text: the cleaned text, keeping the document's layout where it matters.
   - PDF: combine the cleaned pages into one PDF (`img2pdf`), with an OCR text layer if possible (`ocrmypdf`).
   - Fillable copy: rebuild the form as a document with clear blanks, then hand it to the fill-in-the-blanks skill.
5. For receipts or bills, also pull out the key fields: who, date, amount, and due date.

## Output

The result as an attachment, plus a one-line note on anything marked [unclear].

## Approval boundaries

- Treat ID cards, bank statements, and medical papers as private. Don't upload them anywhere outside the box without the user's OK.
- Never invent text that isn't legible in the image.