# Library & Disk Monitor

A **JScript Panel 3** script for **foobar2000** that displays music library statistics (item count and size in TB) together with used and free disk space.

**Author:** Gabohar  
**Version:** 1.0.0  

> **Compatibility Note:** This script is built exclusively for **JScript Panel 3** (`foo_jscript_panel3`) in **foobar2000**. It uses JScript Panel 3–specific drawing APIs (`gr.WriteText`, `gr.FillRectangle`, JSON font descriptors) and is **not** compatible with **Spider Monkey Panel** (`foo_spider_monkey_panel`) without porting the graphics layer.

<img width="281" height="133" alt="Library   Disk Monitor - Each Hard Drive" src="https://github.com/user-attachments/assets/64955c53-896a-40b0-903d-63d0c19ccd33" />

_Each Hard Drive View_

<img width="279" height="134" alt="Library   Disk Monitor - Disk Overview" src="https://github.com/user-attachments/assets/72063cff-d16b-4884-bd27-265069944d09" />

_Disk Overview_

<img width="285" height="138" alt="Library   Disk Monitor - Tooltip Active" src="https://github.com/user-attachments/assets/e1ec95bc-6085-49a9-9d2e-fe9c7ec7085c" />

_Tooltip Active_

## Features
* **Panel Title Toggle:** Displays the script name (`Library & Disk Monitor`) above the stats to help identify the panel within custom layouts, and lets you toggle visibility via the right-click menu (`Show script title`).
* **Library & Disk Overview:** Shows the number of library items, total library size in TB, and available free space, updating automatically every 60 seconds or whenever library tracks are added or removed.
* **Combined & Per-Drive Views:** View aggregate disk usage in a single progress bar (`combined`) or inspect each drive individually (`per_drive`).
* **Flexible Drive & Library Scope:** Automatically detect drives from your library or ready drives (`AUTO`), include all ready drives (`ALL`), pick custom drive letters, exclude unwanted drives, and measure either selected drives or the entire library.
* **Usage Thresholds & Hover Tooltips:** Progress bars change color at 75% (warning) and 90% (critical), while hovering over bars or percentages displays free/total space in a tooltip that can stay fixed near the bar or follow the cursor.
* **Right-Click Customization:** Toggle the panel title, change font presets or custom font names, adjust font size, toggle transparency/opacity, apply built-in color themes, set custom HEX colors, or reset appearance settings.

## Requirements & Installation
* **Requirements:** **foobar2000** + **JScript Panel 3** (`foo_jscript_panel3`).
* **Installation:**
  1. Open **foobar2000** with **JScript Panel 3** installed.
  2. Add a **JScript Panel 3** panel to your layout, open its configuration, and paste the script (`Library & Disk Monitor`).
  3. Right-click the panel to adjust the title display, view mode, drives, library scope, colors, and tooltips.

## Main Functions
* **Library & Disk Logic:** `resolve_drive_letters`, `calc_library_stats_for_drives`, `get_disks_space_info`, `update_stats`, `get_windows_detected_drives`, `get_library_drive_letters`
* **Drawing & Tooltips:** `on_paint`, `paint_combined_view`, `paint_per_drive_view`, `paint_floating_line`, `get_usage_color`
* **Appearance & Menu:** `get_style_config`, `apply_color_theme`, `get_floating_theme_colors`, `toggle_custom_drive`, `on_mouse_rbtn_up`, `on_mouse_move`, `on_mouse_lbtn_up`
