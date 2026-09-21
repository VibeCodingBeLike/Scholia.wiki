# Works Cited Manager

The **Works Cited** page is an essential component of any MLA research paper. In MLA 9th Edition, citations are structured around a universal system of **core elements** organized inside **containers**.

Scholia includes a full bibliographic database manager that guides you through the 9 core elements, automatically alphabetizes entries, calculates hanging indents, and links entries to in-text citations.

---

## 📖 Opening the Works Cited Manager

You can access the Works Cited manager at any time:
- **Keyboard Shortcut**: `Ctrl+W`
- **Toolbar**: Click the **Works Cited (N)** button (displays the current entry count).

---

## 🧱 The 9 Core Elements of MLA 9

MLA 9 prescribes a template of core elements, punctuated in a standard sequence:

```
Author. "Title of Source." Title of Container, Other contributors, Version, Number, Publisher, Publication Date, Location.
```

When adding or editing an entry in Scholia, the manager provides dedicated fields for each element:

| # | Core Element | Example | MLA Punctuation Rules |
| :-: | :--- | :--- | :--- |
| **1** | **Author** | `Aurelius, Marcus.` | Inverted (`LastName, FirstName`). Followed by a period. |
| **2** | **Title of Source** | `"Meditations on Rhetoric."` or *The Republic.* | Quotation marks for shorter works (articles, chapters, poems); italics for standalone works (books, websites, movies). Followed by a period. |
| **3** | **Title of Container** | *Classical Philosophy Quarterly,* | The larger work in which source is located (journal, anthology, database). Italicized. Followed by a comma. |
| **4** | **Other Contributors** | `translated by Gregory Hays,` | Editors, translators, illustrators. Followed by a comma. |
| **5** | **Version** | `Rev. ed.,` or `9th ed.,` | Edition or release. Followed by a comma. |
| **6** | **Number** | `vol. 14, no. 2,` | Volume and issue numbers. Followed by a comma. |
| **7** | **Publisher** | `Modern Library,` | Entity that produced or released the source. Followed by a comma. |
| **8** | **Publication Date** | `2003,` or `14 May 2021,` | Date of publication or last revision. Followed by a comma. |
| **9** | **Location** | `pp. 112-25.` or `https://doi.org/...` | Page range, DOI, or permalink URL. Concludes with a period. |

---

## 🔤 Automatic Alphabetization

Under MLA guidelines, the Works Cited list must be ordered alphabetically by the first item in each entry:
1. **Primary Sort**: Author's last name.
2. **Secondary Sort**: If no author is listed, the source title is used for alphabetical placement (ignoring initial articles such as *A*, *An*, or *The*).

Scholia maintains this alphabetical sort order automatically. Whenever you add, update, or import a source, the list is re-indexed immediately.

---

## 📐 Hanging Indentation (0.5 Inches)

In MLA style, the first line of every citation entry begins flush with the left margin, and each subsequent line is indented **0.5 inches (hanging indent)**.

- **In-App Display**: Scholia formats the Works Cited page with dynamic hanging indents.
- **Export Engine**: Exports to DOCX apply standard Word `w:ind w:left="720" w:hanging="720"` XML markup, ensuring the hanging indent is preserved identically in Microsoft Word, Google Docs, and LibreOffice.
- **PDF Export**: The native PDF engine wraps citations with exact 36-point (0.5-inch) line indents.

---

## 🔗 Integration with In-Text `/cite`

Every entry registered in the Works Cited Manager is instantly available when you type `/cite` in the editor:
1. Type `/cite` in any body paragraph.
2. Select your source from the dropdown menu.
3. Enter the specific page number or range (e.g., `45-47`).
4. Scholia constructs the parenthetical reference `(Aurelius 45-47)` and places it seamlessly at the cursor location.
