# Architecture & Development

Scholia is designed with a clean, modular architecture in pure Rust. It utilizes an immediate-mode GUI paradigm powered by `egui` and `eframe` to achieve 60fps fluid rendering with minimal CPU and memory footprints.

---

## 🏗️ Architecture Diagram

```
+-------------------------------------------------------------------------+
|                               Scholia App                               |
+-------------------------------------------------------------------------+
        |                                                 |
        v                                                 v
+------------------+                             +--------------------+
|  GUI Layer       |                             |  Core Model        |
|  (eframe / egui) |                             |  (src/model/)      |
+------------------+                             +--------------------+
  |-- Editor Canvas (editor.rs)                    |-- MlaDocument
  |-- Top Toolbar (toolbar.rs)                     |-- Block (Paragraph,
  |-- Status Bar (statusbar.rs)                    |    BlockQuote, H1-3)
  |-- Modals:                                      |-- WorksCitedEntry
  |     Works Cited (works_cited_modal.rs)         |-- ExplanatoryNote
  |     Citation Helper (citation_modal.rs)        |-- Undo/Redo Engine
  |     MLA Linter (compliance_modal.rs)                  |
  |     Calendar Date Picker (calendar_modal.rs)          |
  |     Preferences (settings_modal.rs)                   |
  |     Unsaved Dialog (unsaved_dialog.rs)                |
        |                                                 |
        +-----------------------+-------------------------+
                                |
                                v
                +-------------------------------+
                |  Exporters (src/export/)      |
                +-------------------------------+
                  |-- DOCX (docx-rs)
                  |-- PDF (printpdf)
                  |-- Plain Text (text.rs)
```

---

## 📂 Source Code Structure

```
Scholia/
├── Cargo.toml                  # Dependencies, metadata, profiles
├── src/
│   ├── lib.rs                  # Library entry point & module re-exports
│   ├── main.rs                 # eframe application loop & event dispatch
│   ├── export/                 # Document export engines
│   │   ├── mod.rs
│   │   ├── docx.rs             # OpenXML (.docx) builder with exact MLA XML
│   │   ├── pdf.rs              # Native PDF generator with printpdf
│   │   └── text.rs             # Plain text and markdown output
│   ├── fonts.rs                # System font discovery & Nerd Font fallback
│   ├── keybinds.rs             # Keybinding manager & categorized actions
│   ├── linter.rs               # MLA compliance validation engine
│   ├── model/                  # Data structures & history state
│   │   ├── mod.rs
│   │   └── document.rs         # MlaDocument, Block, HistoryStack
│   ├── theme.rs                # ThemeConfig, color presets, theme folder loader
│   └── ui/                     # Immediate-mode egui widgets & modals
│       ├── mod.rs
│       ├── calendar_modal.rs   # MLA interactive calendar date picker
│       ├── citation_modal.rs   # /cite parenthetical citation assistant
│       ├── compliance_modal.rs # MLA compliance linter results modal
│       ├── editor.rs           # Translucent canvas, paragraph editing
│       ├── settings_modal.rs   # Preferences window (80% height, themes)
│       ├── statusbar.rs        # Word count, line tracker, status footer
│       ├── toolbar.rs          # Top frosted toolbar & window controls
│       ├── unsaved_dialog.rs   # Unsaved changes exit confirmation
│       └── works_cited_modal.rs# Works Cited 9-container database modal
└── tests/
    └── mla_tests.rs            # Automated integration & unit test suite (31 tests)
```

---

## 🧪 Testing Framework

Scholia maintains a comprehensive automated testing suite in `tests/mla_tests.rs` covering all core components:

```bash
# Run all 31 test suites
cargo test
```

### Key Test Categories
1. **MLA Formatting Rules**:
   - `test_mla_title_case_capitalization`: Validates proper capitalization of principal words, conjunctions, prepositions, and articles.
   - `test_mla_compliance_linter`: Validates detection of missing headings, invalid dates, and uncited sources.
   - `test_mla_current_date_format`: Validates `DD Month YYYY` date generation.
2. **Bibliographic Engine**:
   - `test_works_cited_alphabetization`: Confirms strict alphabetical sorting by author and source title.
   - `test_block_toggle_conversion`: Tests toggling between body paragraphs and 0.5-inch block quotations.
3. **Undo / Redo History**:
   - `test_word_grouping_undo_and_redo`: Validates word-boundary batching and discrete action rollback.
   - `test_history_limits_and_configuration`: Verifies history capacity constraints (16 to 8,192 actions).
4. **Theme & UI Integrity**:
   - `test_modal_fill_color_ninety_percent_opacity`: Ensures modals maintain 90% opacity (10% transparency).
   - `test_theme_folder_save_and_load_roundtrip`: Verifies JSON theme file serialization and discovery.
   - `test_shortcuts_panel_dynamic_width_no_overlap`: Validates dynamic canvas measurement preventing text collision.

---

## 🤝 Contributing & Guidelines

1. **Format Integrity**: Never introduce features or settings that allow users to generate non-compliant MLA documents (e.g. changing body font size away from 12pt or altering 1-inch margins).
2. **Clean Commits**: Commit changes with clear, conventional commit messages.
3. **Keep Tests Green**: Ensure `cargo check` and `cargo test` pass with zero warnings before pushing.
