# Keybindings & Shortcuts

Scholia is designed for a keyboard-first, distraction-free writing workflow. Keyboard shortcuts are organized into four intuitive functional categories, complemented by specialized in-text triggers.

---

## ⌨️ Shortcuts Reference Table

### 1. Writing
| Action | Default Keybind / Trigger | Description |
| :--- | :--- | :--- |
| **Works Cited Manager** | `Ctrl+W` | Open the Works Cited bibliographic database and entry builder |
| **In-Text Citation** | `/cite` *(In-Text)* | Type `/cite` inline to trigger the parenthetical citation helper modal |
| **Explanatory Note** | `^N` + `Space` *(In-Text)* | Type word followed by `^N` and a space (e.g. `example^1 `) to attach a note |
| **Insert Block Quote** | `Ctrl+Shift+B` | Insert a 0.5-inch indented MLA block quotation |
| **Insert Heading 1** | `Ctrl+Alt+1` | Insert MLA Level 1 Section Heading (Bold, flush left) |
| **Insert Heading 2** | `Ctrl+Alt+2` | Insert MLA Level 2 Section Heading (Italics, flush left) |
| **Insert Heading 3** | `Ctrl+Alt+3` | Insert MLA Level 3 Section Heading (Bold, centered) |

### 2. Modify
| Action | Default Keybind | Description |
| :--- | :--- | :--- |
| **Sentence Left** | `Ctrl+Alt+Left` | Swap the current sentence with the previous sentence in the paragraph |
| **Sentence Right** | `Ctrl+Alt+Right` | Swap the current sentence with the next sentence in the paragraph |
| **Move Block Up** | `Ctrl+Alt+Up` | Move the active block/paragraph up one position |
| **Move Block Down** | `Ctrl+Alt+Down` | Move the active block/paragraph down one position |
| **Delete Paragraph** | `Ctrl+Backspace` | Delete the current paragraph or block |
| **Undo** | `Ctrl+Z` | Undo the last word or discrete editing action |
| **Redo** | `Ctrl+Y` / `Ctrl+Shift+Z` | Redo the undone word or action |

### 3. File
| Action | Default Keybind | Description |
| :--- | :--- | :--- |
| **Save Document** | `Ctrl+S` | Save current document to `.mla` format |
| **New Paper** | `Ctrl+N` | Create a new blank MLA paper |
| **Open Paper** | `Ctrl+O` | Open an existing `.mla` document |
| **Export DOCX** | `Ctrl+E` | Export document to Microsoft Word (`.docx`) |

### 4. Tools
| Action | Default Keybind | Description |
| :--- | :--- | :--- |
| **Zen Mode** | `F11` | Toggle distraction-free full-canvas Zen Mode |
| **Preferences** | `Ctrl+,` | Open Preferences (theme, transparency, keymap, undo limit) |
| **MLA Linter** | `Ctrl+L` | Open the real-time MLA 9 compliance validator |
| **Title Case Title** | `Ctrl+Shift+T` | Convert paper title to strict MLA Title Case |

---

## 🔤 In-Text Actions (No Keybind Conflicts)

To avoid keyboard shortcut collisions with standard typing, Scholia introduces **In-Text Actions**:

### 1. `/cite` — Parenthetical Citation Helper
Type `/cite` anywhere within a prose paragraph. The string is automatically removed and replaced with a citation modal where you can:
- Select an existing source from your Works Cited list.
- Specify relevant page numbers (e.g. `142-45`).
- The modal automatically inserts a properly formatted MLA citation (e.g., `(Bennett 142-45)`).

### 2. `word^N ` — Explanatory Note & Superscript
MLA style allows for explanatory or bibliographical notes indicated by superscript numbers. In Scholia, type any word, append `^N` (where `N` is any number or note tag), and press the **Spacebar**:
```
Scholia maintains academic rigor^1 without manual formatting overhead.
```
This automatically registers the note, renders a clean superscript indicator, and prompts you to enter the footnote text.

---

## 🔁 Word-Boundary Undo / Redo Engine

Scholia features an intelligent undo engine optimized for writers:
- **Intelligent Word Grouping**: Keystrokes are batched by words rather than character-by-character. Pressing `Ctrl+Z` undoes the most recent word or phrase rather than single keystrokes.
- **Natural Commit Boundaries**: States commit automatically at word boundaries (spaces, punctuation marks, brackets) or when a natural typing pause (> 1.0 second) occurs.
- **Configurable History Capacity**: The undo/redo history capacity defaults to **512 actions** and can be customized between **16 and 8,192 actions** in the Preferences dialog (`Ctrl+,`).

---

## ⚙️ Customizing Keybindings

All keybindings in Scholia can be rebound to match your personal preferences:
1. Press `Ctrl+,` to open **Preferences**.
2. Navigate to the **Keybindings** tab.
3. Locate the action you wish to remap and click its shortcut button.
4. Press your desired key combination.
5. Conflicts are validated automatically. Settings are persisted across sessions in your local configuration directory.
