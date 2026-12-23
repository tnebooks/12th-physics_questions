---
name: pdf-to-md
description: >-
  Extract every question from a bilingual or monolingual (Tamil and/or English)
  question paper PDF into two Markdown outputs (English first, then Tamil) with
  PDF-prefixed image placeholders and a Notes summary. Use when the user asks to
  convert, extract, or transcribe a question paper PDF into Markdown.
---

# Pdf to md

Extract every question from an attached question paper PDF (bilingual, English-only, or Tamil-only) and produce two Markdown outputs: one in English and one in Tamil.

* If the PDF is **English-only**, extract the English questions verbatim and **translate them accurately into Tamil** for the Tamil output.
* If the PDF is **Tamil-only**, extract the Tamil questions verbatim and **translate them accurately into English** for the English output.
* If matching English and Tamil PDFs are provided for the same exam/district/year, use each source verbatim rather than translating.

## Output format

Each output goes in its own fenced ```markdown code block, English first, then Tamil. Both use this structure:

````markdown
# Questions

## 1 Mark

Question text
- Option
- Option
- Option
- Option

Question text with a diagram
![Diagram](<pdf-name>-image-1.png)
- Option
- Option

Question text without options

## 2 Mark

Question text

## 3 Mark

...
````

* Use the attached PDF's base file name (without the `.pdf` extension) as the prefix for every image placeholder (`<pdf-name>-image-N.png`).
* Keep the headings exactly as `# Questions` and `## <N> Mark`, in English for both languages.
* Group questions by the marks per question, which you can read from each part header (e.g. "15x1=15" means 1 mark, "6x2=12" means 2 marks, and so on).
* Keep the questions in the same order as the PDF.
* Put a blank line between questions.
* Write multiple-choice options as `- ` bullets directly under the question.

When saving directly to the repository's mark folders (`1 Mark/`, `2 Mark/`, `3 Mark/`, `5 Mark/`):
* Omit the `# Questions` and `## <N> Mark` headings inside each mark file.
* Name files by year/paper without extra prefixes like `pta-` (e.g., `2019-20-1.md` and `2019-20-1_ta.md` in `1 Mark/`, and `2019-20-1.md` and `2019-20-1-ta.md` in `2 Mark/`, `3 Mark/`, `5 Mark/`).

## Rules

1. **Keep the content verbatim from the PDF.**
   * Do not translate, rephrase, correct spelling, fix grammar or change punctuation.
   * Keep the original spacing, such as the space before `?` and `:` in the Tamil text.
   * Keep curly quotes, blanks (`__________`) and symbols exactly as printed.
   * If the source looks like a typo, keep it as is.
2. **Remove labels only.**
   * Question numbers (1., 24.).
   * Option letters ((a), (அ), etc.).
   * Sub-part labels ((i), (ii), (a), (b)).
3. **Remove instructions and separators.**
   * Part headers, "Answer any six", "Question No. X is compulsory", page numbers, "Turn over" and register-number boxes.
   * "OR" and "அல்லது".
4. **Either/or questions:** split them into separate questions so that every question is kept.
5. **Multi-part questions** (e.g. (i), (ii), (iii) under one question): merge them into one question, joined in order as a single paragraph with no labels.
6. **Options that refer to other options** (e.g. "Both (b) and (c)"): keep them verbatim, and list them under "Notes" after the outputs.
7. **Images** (diagrams, figures, tables shown as pictures, or options that are pictures):
   * Do not describe or redraw them. Replace each one with a Markdown image placeholder at the exact position where it appears: `![Diagram](<pdf-name>-image-N.png)`.
   * Number the placeholders sequentially across the whole paper (`<pdf-name>-image-1.png`, `<pdf-name>-image-2.png`, ...) in the order they appear. Use lowercase letters, digits and hyphens only.
   * If an option is an image, write it as `- ![Diagram](<pdf-name>-image-N.png)`.
   * Use the same placeholder names in the English and Tamil outputs for the same image.
   * Keep any caption or label text that is printed with the image as normal text.
   * If a question only asks the student to draw something and no image is printed, do not add a placeholder.
8. **Tamil and English must align:** both outputs must contain the same number of questions in the same order, so they can be matched by index.
9. If a question or any critical character/value in it is unclear or clipped, skip the question and list it under "Notes". Do not guess.

## After the two code blocks, add a short "Notes" section with:

* Question count per mark section, for English and Tamil.
* The list of image placeholders, with the question each belongs to.
* Any option text that references other options.
* Any characters or words you were unsure about.
