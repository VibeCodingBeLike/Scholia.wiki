# Getting Started with Scholia

Welcome to **Scholia**! This guide walks you through system requirements, installation, building from source, creating your first academic paper, and understanding the core editing workflow.

---

## 💻 System Requirements

- **Operating System**: Windows 10/11, macOS, or modern Linux desktop (X11 or Wayland).
- **Architecture**: x86_64 or AArch64 (Apple Silicon / ARM64).
- **Rust Toolchain** (if compiling from source): Rust 1.75+ (`cargo`, `rustc`).
- **Display**: Minimum screen resolution of 1024x768 (1280x800 or higher recommended).
- **Optional Fonts**:
  - A serif typeface such as *Times New Roman*, *Liberation Serif*, or *Nimbus Roman* for standard MLA paper rendering.
  - Any user-installed **Nerd Font** (such as *JetBrains Mono Nerd Font* or *Symbols Nerd Font*) for icons. If no Nerd Font is installed, Scholia automatically falls back to built-in clean Unicode symbols.

---

## 🛠️ Installation & Building from Source

To build Scholia directly from source using Cargo:

```bash
# 1. Clone the repository
git clone https://github.com/VibeCodingBeLike/Scholia.git
cd Scholia

# 2. Compile and run in debug mode
cargo run

# 3. Compile an optimized release executable
cargo build --release
```

The compiled standalone binary will be located at `target/release/scholia` (or `scholia.exe` on Windows).

---

## 🚀 Creating Your First Document

When you launch Scholia, a fresh MLA 9th Edition canvas is initialized automatically:

1. **First-Page Heading**:
   - The top-left corner features dedicated fields for your **Student Name**, **Instructor Name**, **Course Name / Number**, and **Due Date**.
   - Click on the **Date field** to bring up the **Interactive MLA Calendar Date Picker**. Select any date to automatically format it according to strict MLA 9 rules (`DD Month YYYY`, e.g., `21 September 2026`).
2. **Title**:
   - Enter your title into the centered title field.
   - Press `Ctrl+Shift+T` at any time to automatically capitalize the title using strict MLA Title Case rules (capitalizing nouns, verbs, and principal words while lowercasing conjunctions, prepositions, and articles).
3. **Body Paragraphs**:
   - The first paragraph is pre-indented exactly 0.5 inches.
   - Begin typing in the prose block. Press `Enter` anywhere to cleanly split the paragraph at the cursor into a new 0.5-inch indented body block.
   - As you type, straight quotes (`" '`) automatically convert to typographic smart quotes (`“ ” ‘ ’`), and double dashes (`--`) convert to em dashes (`—`).

---

## 💾 Saving and Document Format (`.mla`)

Scholia saves documents in its native `.mla` format. A `.mla` file is a UTF-8 JSON document that stores:
- First-page heading metadata (student, instructor, course, date).
- Paper title.
- Structural blocks (paragraphs, section headings, block quotes).
- Explanatory notes and definition associations.
- Works Cited database entries.

### Keyboard Shortcuts for File Operations
- **Save**: `Ctrl+S`
- **New Paper**: `Ctrl+N`
- **Open Paper**: `Ctrl+O`

### Unsaved Changes Protection
If you have unsaved changes (`*` appears in the title bar), attempting to close the app via any method (the window `✕` button, `Alt+F4`, `Ctrl+Q`, or OS taskbar close) will bring up a confirmation dialog:
- **Save**: Saves the active document to disk, then exits.
- **Don't Save**: Discards changes and exits immediately.
- **Cancel**: Aborts exit and returns you directly to writing.

---

## 🪟 Interface Layout Overview

```
+-----------------------------------------------------------------------------------+
| Scholia v0.1.0   [New] [Open] [Save] [Export v] | [Works Cited (0)] [Note / Def]  |
+-----------------------------------------------------------------------------------+
|                                                                                   |
|  Student Name                            [Shortcuts Panel]                        |
|  Instructor Name                         Writing:                                 |
|  Course Name                             - Works Cited: Ctrl+W                    |
|  21 September 2026                       - Citation: /cite                        |
|                                          - Notes: ^N + Space                      |
|                     Paper Title          - Heading 1: Ctrl+Alt+1                  |
|                                          - Heading 2: Ctrl+Alt+2                  |
|       First paragraph begins here with   - Heading 3: Ctrl+Alt+3                  |
|  an automatic 0.5-inch indentation...    Modify:                                  |
|                                          - Move Up/Down: Ctrl+Alt+Up/Down         |
|                                          - Sentence Left/Right: Ctrl+Alt+Left/Right
|                                          - Delete Paragraph: Ctrl+Backspace       |
|                                          - Undo/Redo: Ctrl+Z / Ctrl+Y             |
|                                                                                   |
+-----------------------------------------------------------------------------------+
| Line: 1 | Words: 342 | Pages: 2 | Status: MLA Compliant               [Linter (L)]|
+-----------------------------------------------------------------------------------+
```

- **Top Frosted Toolbar**: Document actions (New, Open, Save), Export menu, Works Cited manager button, Explanatory Note button, and window controls.
- **Translucent Canvas**: Renders the paper page with exact margins, double-line spacing, and 12pt serif typography.
- **Shortcuts Panel (Canvas Overlay)**: Real-time reference for keybinds, dynamically sized so shortcuts never overlap text. Toggleable in Preferences (`Ctrl+,`).
- **Bottom Status Bar**: Word count, page count estimator, cursor line, and the **MLA Compliance Linter** trigger button.
