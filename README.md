<p align="center">
  <img src="https://github.com/extension-publisher-vsx-registry/daya-language-portable-server/raw/main/icon/icon.png" alt="Daya Programming Language Logo" width="200" height="400">
</p>

<h1 align="center">⚡ Daya Programming Language & Portable Server</h1>

<p align="center">
  <strong>A versatile, modern programming language and portable language server built for CLI, TUI, cross-platform GUI, game development, web servers, and AI integration.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-Daya%20(.dya)-blue?style=for-the-badge" alt="Daya Language">
  <a href = "https://github.com/extension-publisher-vsx-registry/daya-language-portable-server/releases"> <img src="https://img.shields.io/badge/Server-Portable%20LSP-success?style=for-the-badge" alt="Portable Server"><a/>
  <a href = "https://github.com/extension-publisher-vsx-registry/daya-language-portable-server/tags" ><img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey?style=for-the-badge" alt="Cross Platform"><a/>
  <a href = "https://github.com/extension-publisher-vsx-registry/daya-language-portable-server" ><img src="https://img.shields.io/badge/License-Open%20Source-orange?style=for-the-badge" alt="Open Source"><a/>
</p>

<img src = "https://github.com/extension-publisher-vsx-registry/daya-language-portable-server/raw/main/dayaku.png">

---

**Daya** is a versatile, modern programming language designed to make software development effortless—from CLI scripts, TUI apps, cross-platform GUIs, and *game development* to *web servers* and AI integration. Using the `.dya` file extension, Daya comes bundled with a comprehensive *standard library* (`pack/`) and ready-to-run sample projects (`pak/`).

---

<img src = "https://github.com/extension-publisher-vsx-registry/daya-language-portable-server/raw/main/dya.png">

> **Baru: Daya 3 untuk Windows, Linux, dan macOS** dengan sintaks ala Python, `daya build` lintas platform, dan installer. Lihat [docs/DAYA3.md](docs/DAYA3.md).

> **Daya 3.0:** endpoint API ditulis langsung dalam bahasa Daya (`api_get`, `api_post`, ...), ditambah paket `api`, `rest`, `auth`, `testing`, dan lainnya. Panduan: [docs/DAYA3.md](docs/DAYA3.md).

## 📑 Table of Contents

* [Key Features](#-key-features)
* [1. Setup & Portable Server Installation](#-1-setup--portable-server-installation)
* [2. Ecosystem Directory Structure (`package/`)](#-2-ecosystem-directory-structure-package)
* [3. Usage & Running Projects](#-3-usage--running-projects)
* [4. Standard Library Reference (`pack/`)](#-4-standard-library-reference-pack)
* [5. Sample Projects & Demos (`pak/`)](#-5-sample-projects--demos-pak)
* [6. Creating a New Module (`TEMPLATE`)](#-6-creating-a-new-module-template)
* [7. Quick Troubleshooting](#-7-quick-troubleshooting)
* [8. FAQ (Frequently Asked Questions)](#-8-faq-frequently-asked-questions)
* [Contributing](#-contributing)
* [License](#-license)

---

<img src = "https://github.com/extension-publisher-vsx-registry/daya-language-portable-server/raw/main/dy.png">

## ✨ Key Features

* **🌐 Built-in Web Server & Networking:** Includes libraries for building HTTP/Web servers rapidly (`server`, `serve`, `router`, `middleware`, `netlib`).
* **🖥️ Multi-Backend GUI & TUI:** Supports multiple graphical frameworks (Qt, Kivy, Toga, Tkinter, *Modern GUI*, & *Webview*) alongside a modern terminal UI (`tui_modern`).
* **🎮 Game Development & Animation:** Provides `game_engine`, `gamelib`, and `anim` for building interactive applications and games (both GUI and TUI).
* **🤖 AI & Media Integration:** Built-in support for language model integration (`llama`), *Text-to-Speech* (`tts`), and media handling (`media`).
* **🔐 Security & Complete Utilities:** Covers cryptography (`crypto`), authentication (`auth`), database management (`dblib`), data processing (`jsonlib`, `csvlib`), statistics, and finance.
* **🧳 Portable-First Architecture:** Designed to move easily across machines or USB drives without relying on complex absolute paths.
* **🧩 Modular Package System:** Clean separation between reusable core libraries (`pack/`) and runnable demo projects (`pak/`), plus a ready-to-use `TEMPLATE`.
* **⚡ Language Server Protocol (LSP) Ready:** Seamless integration with VS Code and Open VSX-compatible editors for syntax highlighting, diagnostics, and autocomplete.




# Daya Language (`.dya`) Package Usage Guide

Welcome to the official usage guide for **Daya Language** packages, designed to work seamlessly with the **Daya Language Portable Server** and the **[dayaku.pages.dev](https://dayaku.pages.dev)** ecosystem.

Daya is a multi-domain programming language supporting CLI, TUI, cross-platform GUI, web servers, game development, and AI integration with an **offline-first, portable** workflow.

---

## 1. Getting Started

### Prerequisites
- Clone or download the portable server repository containing the `package/` directory.
- Install the Daya Language extension in your editor (Open VSX / VS Code compatible).
- Visit **[dayaku.pages.dev](https://dayaku.pages.dev)** for online references, community packages, and updates.

### Workspace Structure
Keep the `package/` directory intact inside your workspace root so that module imports resolve properly using relative paths:

```text
daya-language-portable-server/
├── package/
│   ├── pack/          # Standard library & built-in modules (including TEMPLATE)
│   └── pak/           # Ready-to-run sample projects & demos
└── README.md
```

---

## 2. Core Package Categories (`package/pack/`)

The standard library is organized into modular packages under `package/pack/`:

| Category | Available Modules | Description |
| :--- | :--- | :--- |
| **Web, Network & Security** | `router`, `middleware`, `netlib`, `auth`, `crypto`, `seclib`, `validator` | Build HTTP servers, REST APIs, routing, middleware pipelines, and secure authentication. |
| **GUI & Desktop** | `gui_modern`, `gui_qt`, `gui_kivy`, `gui_toga`, `gui_tk`, `gui_simple` | Create cross-platform desktop and mobile graphical user interfaces. |
| **TUI & Terminal** | `tui_modern` | Build interactive terminal user interfaces. |
| **Styling & Visuals** | `theme`, `color_pal`, `anim`, `plot` | Apply consistent themes, color palettes, animations, and data visualizations. |

---

## 3. Running Example Projects (`package/pak/`)

Explore the included sample projects to see how packages work in practice:

1. **Language Basics**
   - `package/pak/hello/main.dya` — Minimal "Hello World" entry point.
   - `package/pak/custom_var/`, `if/`, `loop/`, `input/`, `math/`, `string/` — Core syntax demos.
2. **Web & Server**
   - `package/pak/server/` — Basic web server setup using `router` and `middleware`.
   - `package/pak/serve/` — Static file serving example (e.g., `demo.txt`).
   - `package/pak/webview_app/` — Embedded webview desktop application.
3. **Applications & Games**
   - `package/pak/gui_app/` & `package/pak/tui_app/` — Complete UI templates.
   - `package/pak/game_gui/` & `package/pak/game_tui/` — Game development demos.
4. **Module & Chart Demos**
   - `package/pak/all_packs_demo/` — Combined showcase of standard packages.
   - `package/pak/module_demo/` — Demonstrates importing custom local modules.
   - `package/pak/stats_chart/` — Data plotting example.

To verify your setup, open `package/pak/hello/main.dya` in your editor and confirm that syntax highlighting and `DYxxx` diagnostics appear in the Output panel.

---

## 4. Creating Your Own Package

You can extend the ecosystem by creating a custom module from the built-in template:

### Step 1: Copy the Template
```bash
cp -r package/pack/TEMPLATE package/pack/my_module
```

### Step 2: Implement Your Module
Edit `package/pack/my_module/main.dya` to define your module's functions and exports.

### Step 3: Test in a Project
Reference your new module from a project inside `package/pak/` (see `package/pak/module_demo/` for the exact import convention used by your runtime version).

---

## 5. Portability & Troubleshooting

- **USB / Offline Usage:** Copy the entire repository folder—including `package/pack/`, `package/pak/`, and your runtime binaries—to preserve relative paths across machines.
- **Missing Autocomplete or `DYxxx` Diagnostics:** Ensure your editor's LSP client points to the portable server binary and that the workspace root includes `package/pack/`.
- **More Resources:** Check **[dayaku.pages.dev](https://dayaku.pages.dev)** for the latest documentation, package listings, and syntax references.

---

## 6. License
Refer to the `LICENSE` file in the repository root for licensing details.
