<div align="center">
  <a href="https://codeflow-studio.thmahir.me" target="_blank">
    <img src="logo.svg" alt="CodeFlow Studio Logo" width="92" height="92" />
  </a>

  <h1>CodeFlow Studio</h1>

  <p>
    <strong>Visualize Control Flow Graphs (CFG), Standard Flowcharts, Cyclomatic Complexity &amp; Basis Path Test Cases — directly in your browser.</strong>
  </p>

  <p>
    <a href="https://codeflow-studio.thmahir.me" target="_blank">
      <img src="https://img.shields.io/badge/Live%20Demo-codeflow--studio.thmahir.me-4f46e5?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
    </a>
    <img src="https://img.shields.io/badge/100%25%20Client--Side-Zero%20Backend-10b981?style=for-the-badge" alt="Client Side" />
    <img src="https://img.shields.io/badge/Languages-C%20%7C%20C%2B%2B%20%7C%20Python%20%7C%20Java%20%7C%20JS-7c3aed?style=for-the-badge" alt="Supported Languages" />
  </p>

  <p>
    <a href="#-features">Features</a> •
    <a href="#-how-to-use">How to Use</a> •
    <a href="#-cyclomatic-complexity-formulas">Formulas</a> •
    <a href="#-export-options">Exports</a> •
    <a href="#-credits--disclaimer">Credits</a>
  </p>
</div>

---

## Overview

**CodeFlow Studio** is a lightweight, zero-dependency, single-file static web application built for Computer Science & Software Engineering students, educators, and developers. Simply paste or upload source code to instantly generate interactive diagrams, verify McCabe's Cyclomatic Complexity using all three standard formulas, and derive Basis Path test cases—completely offline with no external APIs or backend servers.

---

## Features

* **Multi-Language Support:** Parses **Python**, **C**, **C++**, **Java**, and **JavaScript** (`if / elif / else`, nested conditionals, `while`, `for`, `do-while`, `switch-case`, and optional compound condition splitting for `&&`, `||`, `and`, `or`).
* **Interactive CFG & Standard Flowchart:**
  * **Control Flow Graph (CFG):** Numbered circular nodes, labeled decision branches (`True` / `False`), and loop back-edges.
  * **Flowchart View:** Standard geometric shapes — Oval (Start/End), Diamond (Decision), Parallelogram (I/O), and Rectangle (Process).
  * Smooth **Zoom, Pan, Fit-to-Screen**, and node hover tooltips.
* **Complete Complexity Dashboard:** Automatically computes **Nodes ($N$)**, **Edges ($E$)**, **Predicate Nodes ($P$)**, **Bounded & Unbounded Regions ($R$)**, **Risk Level**, and a **Node-to-Code Mapping Table**.
* **Automated Test Case Generator & Path Highlighting:** Generates the Basis Set of Independent Paths along with sample inputs and execution traces. Click any test case to **highlight its exact execution path** directly on the CFG and Flowchart.
* **Bilingual & Theme Ready:** Instant toggle between **English / বাংলা** and **Light / Dark** mode.
* **100% Offline & Privacy-Friendly:** All code parsing and rendering happen locally inside your browser—your code never leaves your device.

---

## How to Use

### Use Online
Visit the live web app directly at **[codeflow-studio.thmahir.me](https://codeflow-studio.thmahir.me)** — no installation or login required.

1. **Paste or Upload Code:** Write/paste your source code, pick a built-in sample, or drag & drop a `.py`, `.c`, `.cpp`, `.java`, or `.js` file.
2. **Analyze:** Click **Analyze** (optionally toggle compound condition splitting for `&&` / `||` / `and` / `or`).
3. **Explore Tabs:** Switch between **CFG Graph**, **Flowchart**, **Complexity**, and **Test Cases**.
4. **Highlight & Export:** Click any test case to trace its path visually, or export diagrams and full reports in your preferred format.

### Run Locally
```bash
git clone [https://github.com/mahircce/CodeFlow-Studio.git](https://github.com/mahircce/CodeFlow-Studio.git)
cd CodeFlow-Studio
```
Open `index.html` directly in any modern web browser.

---

## Cyclomatic Complexity Formulas

CodeFlow Studio verifies Cyclomatic Complexity $V(G)$ across all three standard McCabe methods simultaneously:

| Method | Formula | Description |
| :--- | :--- | :--- |
| **Edge & Node Formula** | $V(G) = E - N + 2$ | Total edges minus total nodes plus 2 |
| **Predicate Node Formula** | $V(G) = P + 1$ | Number of decision (predicate) nodes plus 1 |
| **Region Formula** | $V(G) = R$ | Total regions (bounded inner regions + 1 outer unbounded region) |

---

## Export Options

| Asset | Supported Formats |
| :--- | :--- |
| **CFG & Flowchart Diagrams** | High-Res **PNG (3x)**, **JPG (3x)**, **SVG** |
| **Test Cases & Complexity Data** | **CSV**, **Markdown (`.md`)** |
| **Complete Analysis Report** | Print-Ready **PDF Report** |

---

## Tech Stack

* **HTML5** (Single-file portable architecture)
* **Embedded CSS3** (Responsive split-pane layout, Light/Dark themes)
* **Vanilla JavaScript** (Custom client-side parser, SVG layout engine, canvas exporter)
* **GitHub Pages** (Static hosting)

---

## Credits & Disclaimer

> **Educational Disclaimer:** CodeFlow Studio is developed strictly for **educational and learning purposes** to assist students and learners in understanding Control Flow Graphs, Flowcharts, Cyclomatic Complexity, and White-Box Basis Path Testing. Results generated by the lightweight client-side parser should be cross-checked for complex production codebases.

* **Developed by:** [T H Mahir](https://bio.link/thmahir) • [GitHub (@mahircce)](https://github.com/mahircce)
* **Co-built with:** Gemini AI

---

<div align="center">
  If you found this tool helpful for your Software Engineering coursework, feel free to leave a ⭐ on the repository!
</div>
