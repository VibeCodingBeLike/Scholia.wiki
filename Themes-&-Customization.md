# Themes & Customization

Scholia pairs strict MLA typography with modern desktop aesthetics, featuring a frosted-glass translucent canvas, customizable color schemes, and an extensible theme folder system.

---

## 🎨 Built-In Theme Presets

Scholia includes seven meticulously crafted color schemes designed for comfortable reading and writing across all lighting conditions:

| Preset Name | Type | Description |
| :--- | :--- | :--- |
| **Academic Light** | Light | High-contrast black type on crisp ivory parchment. Standard academic setting. |
| **Cyberpunk Dark** | Dark | High-contrast neon cyan and magenta accents over a midnight black backdrop. |
| **Nord Snow** | Light / Frost | Cool Arctic slate, subtle frosted borders, and deep polar night text. |
| **Solarized Light** | Warm Light | Ethan Schoonover's classic low-contrast palette with warm yellow-amber undertones. |
| **Rosé Pine** | Dark | Soho vibes: muted pine dark base (`#191724`), soft lavender text, and warm rose accents. |
| **Rosé Pine Moon** | Medium Dark | A softer, low-contrast twilight variant of Rosé Pine (`#232136`). |
| **Rosé Pine Dawn** | Warm Light | An elegant, warm daytime variant of Rosé Pine (`#faf4ed`) with plum and rose highlights. |

---

## 🪟 Frosted Glass & Modal Opacity

- **Main Editor Canvas**: Built with GPU-accelerated backdrop blur and frosted translucent surfaces that subtly blend with your desktop wallpaper.
- **Dialogs & Modals**: Modals (Preferences, Works Cited Manager, Unsaved Changes, Citations) use **90% opacity (10% transparency)** with high-contrast text to ensure effortless readability while preserving the elegant translucent aesthetic.
- **Vertical Proportions**: The Preferences modal automatically sizes to **80% of vertical viewport height**, ensuring all tabs and settings are visible without clipping.

---

## 📁 Custom Themes & Themes Folder

Scholia allows you to create, import, export, and share custom themes using simple JSON files.

### 1. Opening the Themes Folder
In the **Preferences** dialog (`Ctrl+,`), click the **"Open Themes Folder"** button. This opens your operating system's file manager at:
- **Windows**: `%APPDATA%\Scholia\themes`
- **macOS**: `~/Library/Application Support/Scholia/themes`
- **Linux**: `~/.config/scholia/themes`

### 2. Custom Theme JSON Schema
Any `.json` file placed in the themes folder is automatically loaded at startup and listed in the **Themes** table.

Example theme file (`my_custom_theme.json`):
```json
{
  "name": "Emerald Dusk",
  "background": "#141c18",
  "surface": "#1e2b24",
  "text": "#d8e4dc",
  "text_muted": "#82998a",
  "accent": "#4ec990",
  "border": "#2c3d33",
  "canvas_bg": "#18221d",
  "canvas_opacity": 0.95
}
```

### 3. Managing Themes in the GUI
All available themes are listed in a unified table in **Preferences > Appearance**:
- **Presets**: Identified with a `Preset` tag. These cannot be accidentally modified or deleted.
- **Custom Themes**: Displayed alongside presets with active selection and a **Delete** button to remove unneeded custom files.

---

## ⚙️ Additional Customization Options

### 1. Undo / Redo History Limit
Adjust the slider in Preferences from **16 to 8,192 actions** (default: `512`). This limits memory usage on resource-constrained devices or allows infinite rollback on high-spec workstations.

### 2. Shortcuts Canvas Panel
Toggle the on-canvas keybindings helper overlay. When enabled, the panel uses dynamic text measurement to expand seamlessly, ensuring labels like `Delete Paragraph` and `Ctrl+Backspace` never overlap.

### 3. Window Navigation Controls
Toggle the in-app window controls (Minimize, Maximize/Restore, Close) in the top-right toolbar. Useful for borderless desktop environments and tiling window managers.
