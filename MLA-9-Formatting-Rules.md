# MLA 9th Edition Formatting Rules

Scholia enforces the guidelines published in the **MLA Handbook, 9th Edition (2021)** by the Modern Language Association of America. In Scholia, these rules are hard-coded into the typography, page layout, and rendering engines.

---

## 📋 Quick Reference Checklist

| MLA Rule | Standard Specification | Scholia Enforcement |
| :--- | :--- | :--- |
| **Paper Margins** | 1 inch (2.54 cm) on top, bottom, left, right | Locked to 1-inch canvas margins and export geometry |
| **Typeface** | Legible serif typeface (e.g., Times New Roman) | Configured to approved MLA serifs with 12pt size |
| **Font Size** | Exactly 12 pt throughout the entire document | Fixed at 12 pt; section headings are never oversized |
| **Line Spacing** | Strict double spacing (2.0) with 0pt extra before/after | Enforced across body, headings, block quotes, and works cited |
| **First-Page Heading** | Student, Instructor, Course, Date on separate lines | Dedicated left-aligned fields with auto-MLA date picker |
| **Date Format** | `Day Month Year` (e.g. `21 September 2026`) | Built-in interactive calendar guarantees strict format |
| **Running Head** | `[LastName] [PageNumber]` at top-right 0.5 inches | Auto-derived from Student Name; placed at 0.5" from top edge |
| **Paragraph Indent** | First line indented exactly 0.5 inches (1.27 cm) | Automatic 0.5-inch indent applied to all body paragraphs |
| **Block Quotations** | Indented 0.5 inches from left margin; no quotation marks | Dedicated blockquote structure with citation outside period |
| **Section Headings** | Levels 1–3 formatted per MLA recommendations | Preset styling: Bold left, Italic left, Bold centered |
| **Explanatory Notes** | Superscript numbers in text; notes in page footer | In-editor Notes manager; exported strictly in page footer |
| **Works Cited** | Centered title; hanging indent 0.5 inches; alphabetical | Automated container database and formatting engine |

---

## 🏛️ The Heading & Running Head

### 1. First-Page Heading Block
In MLA style, research papers do not use a separate title page unless specifically requested by the instructor. Instead, the paper begins on the first page with a heading block flush with the left margin:
1. **Student Name**: Your full name (e.g., `Katrina Bennett`).
2. **Instructor Name**: Title and last name (e.g., `Dr. Marcus Aurelius`).
3. **Course Name / Number**: Department and course designation (e.g., `ENG 102: Composition & Rhetoric`).
4. **Date**: Formatted as `DD Month YYYY` (e.g., `21 September 2026`).

Scholia provides an interactive calendar when clicking the Date field, guaranteeing that the day, month, and year are never misordered or abbreviated incorrectly.

### 2. Running Head (Header)
- Located in the upper right-hand corner, **one-half inch (0.5")** from the top edge and flush with the right margin.
- Format: `[LastName] [PageNumber]` (e.g., `Bennett 1`).
- Scholia automatically extracts your last name from the Student Name field and pairs it with dynamic page numbering across both in-app page estimation and exports.

---

## 📑 Section Headings (Levels 1–3)

While short papers may not require headings, longer research papers benefit from structured sections. MLA does not prescribe strict font sizes for headings (headings must remain 12 pt, identical to body text), but prescribes distinct typographical styling:

- **Level 1 Section Heading**:
  - Shortcut: `Ctrl+Alt+1`
  - Style: **Bold**, flush left margin, double-spaced.
- **Level 2 Section Heading**:
  - Shortcut: `Ctrl+Alt+2`
  - Style: *Italics*, flush left margin, double-spaced.
- **Level 3 Section Heading**:
  - Shortcut: `Ctrl+Alt+3`
  - Style: **Bold**, centered on page, double-spaced.

Scholia ensures section headings never add extra vertical padding before or after, maintaining continuous 2.0 double line spacing.

---

## 💬 Block Quotations

When quoting prose that exceeds four lines of text (or three lines of verse), MLA rules require setting off the quote as a **block quotation**:
- **Indentation**: Indented **0.5 inches (half an inch)** from the left margin.
- **Quotation Marks**: Do not use quotation marks around the block.
- **Line Spacing**: Maintained at double spacing.
- **Terminal Punctuation & Citation**: Unlike standard in-text quotes where the parenthetical citation precedes the period, in a block quote the parenthetical citation is placed **after** the closing punctuation mark:
  ```
  ...the closing sentence of the long passage ending with a period. (Aurelius 42)
  ```
- **Creation**: Press `Ctrl+Shift+B` to create a new block quotation or convert an existing block.

---

## 🔍 MLA Compliance Linter (`Ctrl+L`)

Scholia includes a built-in automated **MLA Linter** that scans your document in real time for common formatting errors and omissions:

1. **Header Completeness**: Checks that Student Name, Instructor, Course, and Date fields are non-empty.
2. **Date Format Verification**: Confirms adherence to `DD Month YYYY` syntax.
3. **Title Validation**: Ensures the paper title exists and is not identical to generic placeholders.
4. **Word Count & Page Balance**: Verifies body content exists and monitors paragraph length.
5. **Parenthetical Citation Formatting**: Checks that in-text citations inside parentheses match MLA guidelines.
6. **Works Cited Integrity**: Validates that all sources cited in text have corresponding Works Cited entries, and verifies container completeness.

To run the linter, click the **MLA Compliant / Issues** indicator in the bottom status bar or press `Ctrl+L`.
