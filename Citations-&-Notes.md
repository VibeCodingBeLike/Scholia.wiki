# Citations & Notes

MLA 9th Edition emphasizes simplicity and clarity when crediting external sources and offering explanatory commentary. Scholia provides dedicated workflows for **in-text parenthetical citations** and **explanatory notes / definitions**.

---

## 📌 In-Text Parenthetical Citations (`/cite`)

In MLA style, in-text citations are brief parenthetical references embedded directly within prose that point the reader to full bibliographic details on the Works Cited page.

### The `/cite` Workflow
To insert a citation without interrupting your writing flow:
1. Type `/cite` anywhere within a body paragraph.
2. The trigger string is replaced with an interactive parenthetical citation dialog.
3. Select an entry from your **Works Cited** list (or enter an author name manually).
4. Enter page numbers or paragraph numbers (e.g. `24` or `102-05`).
5. Press **Enter** or click **Insert**.

### Formatting Rules Enforced
- **Author and Page**: If the author is named in the parenthetical reference, no comma or punctuation separates the name and the page number:
  ```
  (Bennett 42)
  ```
- **Signal Phrase in Sentence**: If the author is introduced in the sentence itself, only the page number appears in parentheses:
  ```
  According to Bennett, the results were definitive (42).
  ```
- **Punctuation Placement**: For standard in-text quotations and summaries, the sentence-ending period or comma is placed **outside** the closing parenthesis:
  ```
  "The argument is compelling" (Aurelius 89).
  ```

---

## 📝 Explanatory Notes (`word^N `)

MLA style strongly advises against using footnotes or endnotes for basic bibliographic citations. Instead, notes should be reserved for:
1. **Evaluative Commentary**: Expanding upon an argument that would disrupt the prose flow.
2. **Definitional Clarification**: Explaining historical context, foreign terms, or specialized jargon.
3. **Compound Citations**: Listing numerous citations that would be unwieldy within parenthetical prose.

### The `word^N ` Trigger
To attach an explanatory note to a specific word:
1. Type the target word.
2. Append `^N` (where `N` is an integer or note tag) followed by a **Spacebar**:
   ```
   rhetoric^1 
   ```
3. Scholia automatically:
   - Converts the notation into a clean typographical superscript indicator (`¹`).
   - Links the indicator to a registered note entry.
   - Prompts you to write the corresponding note text.

---

## 🖨️ Export Placement (Page Footer Rule)

In traditional word processors, setting up notes per MLA standards often results in incorrect placement (e.g., placing notes on a blank page at the end of the document).

Scholia strictly follows MLA guidance for exports:
- **Editor Canvas**: Notes can be viewed and edited in the dedicated **Note / Def** panel accessible from the top toolbar.
- **DOCX and PDF Export**: Notes are rendered directly in the **bottom footer of the corresponding page**, positioned beneath a **1.5-inch solid horizontal separator rule**. Notes are double-spaced and formatted in 10–12pt type with superscript numbering.
