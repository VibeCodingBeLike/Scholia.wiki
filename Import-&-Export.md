# Import & Export

Scholia is built to interface seamlessly with modern academic submission platforms (Canvas, Blackboard, Turnitin, Google Classroom) by generating publication-ready documents that require zero post-processing.

---

## 📁 Native Document Format (`.mla`)

Scholia saves and opens documents using its native `.mla` file format.

A `.mla` file is a UTF-8 encoded JSON file containing the complete state of an academic paper:
- **Heading Metadata**: Student name, instructor, course, date.
- **Document Title**: Paper title and capitalization state.
- **Blocks**: Ordered collection of content blocks (Standard Paragraphs, Block Quotes, Level 1–3 Section Headings).
- **Notes & Definitions**: Collection of explanatory notes indexed to specific words or phrases.
- **Works Cited**: Complete bibliographic database of containerized citations.

Because `.mla` files are human-readable JSON, they can be safely tracked in Git version control without binary merge conflicts.

---

## 📄 Microsoft Word Export (`.docx`)

### How to Export
- **Keyboard Shortcut**: `Ctrl+E`
- **Toolbar**: Click **Export > Word Document (.docx)**

### Styling Fidelity
Scholia does not convert through intermediate HTML or Markdown. Instead, it compiles directly to native OpenXML (`.docx`) structures via `docx-rs`:
1. **Page Geometry**: 8.5" x 11" Letter format with exactly 1.0-inch (1440 dxa) margins on top, bottom, left, and right.
2. **Typography**: Times New Roman, fixed at 12 pt (24 half-points) throughout the entire document.
3. **Double Spacing**: Strict 2.0 line spacing (`w:line="480"` with zero `w:before` and zero `w:after` padding).
4. **Running Header**: Dynamic Word header field (`w:fldSimple w:instr="PAGE"`) combined with student's last name positioned at 0.5 inches (720 dxa) from the top edge.
5. **Indentation**:
   - Body Paragraphs: First line indent of 0.5 inches (`w:firstLine="720"`).
   - Block Quotes: Left margin indent of 0.5 inches (`w:left="720"`).
   - Works Cited: Hanging indent of 0.5 inches (`w:left="720" w:hanging="720"`).
6. **Explanatory Notes**: Exported as true Word footnotes or footer sections positioned beneath a 1.5-inch separator rule.

---

## 📑 Native Vector PDF Export (`.pdf`)

### How to Export
- **Toolbar**: Click **Export > Export PDF (.pdf)**

### PDF Engine Highlights
Scholia utilizes `printpdf` to generate PDF files directly on your machine:
- **No Headless Chrome or External Browser Required**: Export occurs in milliseconds with zero dependencies.
- **Vectorized Typography**: Embeds high-quality Times New Roman glyphs with crisp rendering at any zoom level.
- **Page Layout**: Calculates line wrapping and page boundaries mathematically to match physical print dimensions.

---

## 📝 Plain Text / Markdown Export (`.txt`)

### How to Export
- **Toolbar**: Click **Export > Plain Text / Markdown (.txt)**

Produces a clean, human-readable UTF-8 plain text file with standard ASCII indentation and formatted Works Cited citations. Ideal for pasting into email drafts, plain text archives, or syntax-checked text environments.
