# Gemini Web Reader (Disguised Single-File TXT Reader)

[English](./README.md) | [简体中文](./README.zh-CN.md)

A lightweight, single-file offline HTML TXT novel & long-document reader disguised as the **Gemini Web UI** (2026 Luminous dark & light themes). Built for smooth **≤20MB TXT** importing, zero-lag continuous reading with floating chunk loading, smart chapter indexing, and instant Boss Key camouflage.

> **Disclaimer**: This project is an independent local offline reader interface for personal reading and UI study. It is not affiliated with Google or Gemini, and contains no AI API calls.

---

## Key Features

- **Authentic Gemini Web UI Camouflage**
  - Replicates the 2026 Gemini dark & light themes, ambient radial glow, bottom prompt composer, `自动` + locked `4 Hydrogen` / `4 Neon` / `4 Carbon` model selector, and signed-in sidebar (`发起新对话`, `库`, `已安排`, `自定义`, `更多`, `笔记本`, `全部`).
  - Imported `.txt` files never expose their original filenames in the sidebar or reading stream—they appear automatically under neutral technical notebook aliases (customizable).
- **Fast ≤20MB TXT Importing & Smart Encoding Detection**
  - Decodes via `ArrayBuffer` with BOM inspection, UTF-16LE/BE detection, full-buffer strict UTF-8 validation (avoiding 64KB multi-byte boundary corruption), and automatic `GB18030` / `GBK` fallback.
  - Supports manual encoding override (`UTF-8` / `GB18030`) and one-click re-decoding.
- **Anti-Fragmentation Chapter Indexing + Continuous Floating Loading**
  - Filters out prose sentences and printed TOC blocks from being misclassified as chapters.
  - Renders the book as one continuous, uninterrupted stream with bidirectional lazy chunk loading (12,000-char chunks, `content-visibility: auto`, bounded DOM window) so scrolling through 20MB files stays smooth at 60fps.
  - Live viewport chapter tracking syncs automatically with the virtualized sidebar outline (`笔记大纲`) for instant chapter jumping.
- **Full-Text Search, Bookmarks & Offline Persistence**
  - Top-left magnifying glass supports both chapter-title filtering and fast full-book keyword search (`Enter` or `全文`) with highlighted snippets and one-click jump.
  - Persists books, reading offsets, and bookmarks locally in `IndexedDB` (`GeminiNotebookStoreV2`).
- **Boss Key (`Esc`)**
  - Press `Esc` (or click the top-right chat icon / bottom-left profile) to instantly switch both the main window and sidebar into a realistic technical Q&A session and hide all imported books and outlines. Press `Esc` again to restore your exact reading position.

---

## Quick Start

1. Download **`index.html`** from the [Releases](https://github.com/Day0004/gemini-web-reader/releases) page (or clone this repository).
2. Double-click `index.html` to open it directly in any modern browser (Chrome / Edge / Firefox) — **no server or installation required**.
3. Click **`+ 新建笔记本`** (or drag & drop a `.txt` file onto the page) to start reading.

### Shortcuts & Commands

| Action | Shortcut / Command |
| :--- | :--- |
| Boss Key (Toggle Camouflage) | `Esc` |
| Import Local TXT | `Ctrl + O` (or Drag & Drop) |
| Previous / Next Section | `←` / `→` |
| Jump to Section N | Type `N` in the prompt bar and press `Enter` |
| Full-Book Search | Top-left `🔍` → `Enter` / `全文`, or type `/s keyword` in the prompt bar |
| Help & Shortcuts Modal | `Ctrl + /` |

---

## License

[MIT](./LICENSE)
