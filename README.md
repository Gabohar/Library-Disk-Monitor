# Library-Disk-Monitor
A JScript Panel 3 script for foobar2000 that displays music library statistics (item count and size in TB) alongside used and free space across storage drives.

Here is the English version ready to paste into your GitHub `README.md`:

---

# Library & Disk Monitor (JScript Panel 3 — foobar2000)

**Author:** Gabohar

**Version:** 1.0.0

A **JScript Panel 3** script for **foobar2000** that displays music library statistics (item count and size in TB) alongside used and free space across storage drives.

---

## Functions and Modules Overview

### 1. Configuration, Properties, and Themes

* **`get_style_config()`:** Reads and normalizes panel properties (font family, font size, opacity, transparency, and hex colors for background, text, and bar states).
* **`apply_color_theme(theme)`:** Applies a preset from `COLOR_THEMES` (normal, warning, and critical bar colors plus text and background colors) and repaints the panel.
* **`get_foobar_scheme_argb_list()` & `get_floating_theme_colors(style)`:** Retrieves foobar2000 or panel color scheme entries (`AUTO`) and resolves background, text, and border colors for the floating tooltip.
* **`set_prop_and_repaint(prop_name, value, recalc)`:** Persists a panel property and either refreshes the UI or recalculates statistics.
* **`prompt_hex(...)` & `safe_input_box(...)`:** Displays safe input dialogs for custom values such as hex color codes.

### 2. Drive Detection and Library Calculations

* **`get_windows_detected_drives(excluded)`:** Enumerates Windows drives via `Scripting.FileSystemObject`, filters excluded letters, checks readiness (`IsReady`), and sorts them alphabetically.
* **`get_all_ready_drive_letters(excluded)` & `get_library_drive_letters(items, excluded)`:** Collects ready system drives or drive letters hosting tracks in the media library.
* **`resolve_drive_letters(raw_val, library_items)`:** Resolves active drive letters based on the configured mode (`AUTO`, `ALL`, or a custom list like `D,E,F,G`), respecting excluded drives.
* **`calc_library_stats_for_drives(items, active_drives, scope_mode)`:** Computes total track count and byte size either across the entire library (`all_library`) or filtered by selected drives (`selected_drives`).
* **`get_disks_space_info(drives)`:** Gathers total capacity, free space, usage percentage, and usage ratios per drive and overall.
* **`update_stats(show_badge)` & `trigger_updated_badge()`:** Updates displayed metrics and temporarily shows the `Updated` indicator.

### 3. Helpers and Formatting

* **`clamp(val, min, max)`:** Clamps a number within a minimum and maximum range.
* **`normalize_hex(...)`, `hex_to_argb(...)`, `RGB(...)`, & `argb_to_hex(...)`:** Validates and converts colors between hex strings (`#RRGGBB`) and ARGB/RGB values used during rendering.
* **`format_size_tb(bytes)` & `format_size_gb(bytes)`:** Formats byte counts into two-decimal terabytes (TB) or gigabytes (GB).
* **`get_usage_color(pct, style)`:** Returns the bar color for a given usage percentage (normal below 75%, warning at or above 75%, critical at or above 90%).

### 4. Rendering and UI

* **`on_paint(gr)`:** Draws the solid or transparent background, update indicator, header summary, active view mode, and floating tooltip.
* **`paint_combined_view(...)`:** Renders a single combined usage bar with total usage percentage and registers a hitbox showing total free space on hover.
* **`paint_per_drive_view(...)`:** Renders individual usage bars and percentages per drive with per-drive free/total capacity tooltips.
* **`paint_floating_line(gr, style)`:** Draws the tooltip box displaying space details either anchored near the bar or following the cursor.

### 5. Mouse Input and Context Menu

* **`on_mouse_move(x, y, mask)` & `on_mouse_leave()`:** Checks pointer position against hitboxes (`find_hovered_hitbox`) to toggle and update the floating tooltip.
* **`on_mouse_lbtn_up(x, y, mask)`:** Triggers an immediate statistics refresh on left-click.
* **`toggle_custom_drive(...)`:** Toggles a drive letter in the custom drive list and falls back to `AUTO` if none remain.
* **`on_mouse_rbtn_up(x, y)`:** Builds the right-click context menu (refresh, library scope, drive selection, font, background/opacity, bar color themes/custom colors, and tooltip settings).

---

> *Note:* This summary covers the functions included in the shared snippet through `on_mouse_rbtn_up`; add any trailing callbacks or helper functions from the end of your script as an extra section if needed.
