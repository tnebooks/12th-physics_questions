---
name: format-practices
description: >-
  Split and format a single multi-question Markdown file into multiple
  individual Practice Markdown files following the Gurukulams Design System
  Practices guidelines (https://designsystem.gurukulams.com/docs/practices/). Use
  when converting appended or bulk question files into individual
  Choose-the-Best, Multiple-Choice, or Match-the-Following `.md` files.
---

# Format Practices (Single MD to Multiple MD)

Convert a single Markdown file containing multiple questions (e.g., appended questions separated by `---` or blank lines) into individual `.md` files (one question per file, with aligned `_ta.md` files for Tamil) conforming to the **Gurukulams Design System Practices** specification.

## Question Formats

Every output file must contain **one question** with YAML frontmatter, the question body, a `---` horizontal separator, and an explanation.

### 1. Choose the Best (Single Answer)

Use `choices` (distractors) and `answers` (single correct answer; do not repeat the answer inside `choices`):

```markdown
---
choices:
  - "Choice 1"
  - "Choice 2"
  - "Choice 3"
answers:
  - "Choice 4"
---

Write your question here?

---

Explanation of the correct answer.
```

### 2. Multiple Choice (Multi-Select)

Use `choices` (incorrect options) and `answers` (two or more correct answers; do not repeat answers inside `choices`):

```markdown
---
choices:
  - "Choice 1"
  - "Choice 2"
answers:
  - "Choice 3"
  - "Choice 4"
---

Write your question here?

---

Explanation of the correct answers.
```

### 3. Match the Following

Use `choices` (premises) and `matches` (corresponding targets; `matches` length must be `>=` `choices` length, allowing extra distractors):

```markdown
---
choices:
  - "Choice 1"
  - "Choice 2"
matches:
  - "Match 1"
  - "Match 2"
  - "Extra Distractor"
---

Write your question here?

---

Explanation of the correct relationships and matches.
```

## Formatting Rules

1. **One question per file:** Split each question from the source `.md` file into its own kebab-case `<slug>.md` file (and `<slug>_ta.md` when a corresponding Tamil file exists). Never overwrite an existing file—append `-2`, `-3`, etc. if a slug already exists.
2. **YAML safety:** Wrap every item in `choices`, `answers`, and `matches` in double quotes (`"..."`), escaping any internal `"` as `\"` and backslashes if needed, or using valid YAML strings so frontmatter always parses cleanly.
3. **Math support:**
   * Inline math: `$...$`
   * Display math: `$$...$$`
4. **Image support:**
   * Image in question body: `![Alt text](image.png)`
   * Image in choices/answers: `- "![Alt text](image.png)"`
5. **Bilingual alignment:** Keep `<slug>.md` (English) and `<slug>_ta.md` (Tamil) aligned 1-to-1 with matching `choices`/`answers`/`matches` and explanations in their respective language.
6. **Accuracy first:** Do not guess answers or explanations for unclear/ambiguous questions; skip or flag them in a summary note.
7. **Cleanup (when requested):** Once all questions in the source file are split and verified, update or clean up the source file as instructed by the user.
