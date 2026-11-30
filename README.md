<div align="center">
  <a href="https://codeflow-studio.thmahir.me" target="_blank">
    <img src="logo.svg" alt="CodeFlow Studio Logo" width="92" height="92" />
  </a>

  <h1>CodeFlow Studio</h1>

  <p>
    <strong>Visualize Control Flow Graphs (CFG), Standard Flowcharts, Cyclomatic Complexity &amp; Basis Path Test Cases — directly in your browser or as an installable offline app.</strong>
  </p>

  <p>
    <a href="https://codeflow-studio.thmahir.me" target="_blank">
      <img src="https://img.shields.io/badge/Live%20App-codeflow--studio.thmahir.me-4f46e5?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live App" />
    </a>
    <img src="https://img.shields.io/badge/PWA%20Ready-Installable%20Offline%20App-10b981?style=for-the-badge&logo=pwa&logoColor=white" alt="PWA Ready" />
    <img src="https://img.shields.io/badge/Languages-C%20%7C%20C%2B%2B%20%7C%20Python%20%7C%20Java%20%7C%20JS-7c3aed?style=for-the-badge" alt="Supported Languages" />
    <img src="https://img.shields.io/badge/100%25%20Client--Side-Zero%20Backend-0284c7?style=for-the-badge" alt="Client Side" />
  </p>

  <p>
    <a href="#features">Features</a> •
    <a href="#screenshots">Screenshots</a> •
    <a href="#install-as-a-mobile--desktop-app-pwa">Install App (PWA)</a> •
    <a href="#how-to-use">How to Use</a> •
    <a href="#cyclomatic-complexity-formulas">Formulas</a> •
    <a href="#export-options">Exports</a> •
    <a href="#credits--disclaimer">Credits</a>
  </p>

  <br />
  <a href="https://codeflow-studio.thmahir.me" target="_blank">
    <img src="og-banner.png" alt="CodeFlow Studio Banner" width="760" />
  </a>
</div>

---

## Overview

**CodeFlow Studio** is a fast, zero-dependency, **Progressive Web App (PWA)** designed for Computer Science & Software Engineering students, educators, and developers. Paste or upload source code to instantly generate interactive Control Flow Graphs (CFG), standard Flowcharts, verify McCabe's Cyclomatic Complexity across all three formulas, and derive Basis Path test cases—completely client-side and available offline on both mobile and desktop.

---

## Features

* **Installable Offline App (PWA):** Works like a native app on Android, iPhone/iPad, Windows, and macOS with full-screen standalone mode and Service Worker offline caching.
* **Multi-Language Parser:** Supports **Python**, **C**, **C++**, **Java**, and **JavaScript** (`if / elif / else`, nested conditionals, `while`, `for`, `do-while`, `switch-case`, `try-catch`, and optional compound condition splitting for `&&`, `||`, `and`, `or`).
* **Interactive CFG & Standard Flowchart:**
  * **Control Flow Graph (CFG):** Numbered circular nodes, labeled branches (`True` / `False`), and loop back-edges.
  * **Standard Flowchart:** Industry-standard shapes — Oval (Start/End), Diamond (Decision), Parallelogram (I/O), and Rectangle (Process).
  * Smooth **Zoom, Pan, Fit-to-Screen, Reset**, and interactive node hover tooltips.
* **Cyclomatic Complexity Dashboard:** Automatically calculates **Nodes ($N$)**, **Edges ($E$)**, **Predicate Nodes ($P$)**, **Bounded & Unbounded Regions ($R$)**, **Complexity Risk Level**, and a complete **Node-to-Code Mapping Table**.
* **Automated Test Cases & Visual Path Highlighting:** Generates the Basis Set of Independent Paths with suggested sample inputs and execution traces. Click any test case to **highlight its exact execution path** directly on the CFG and Flowchart.
* **Bilingual, Responsive & Theme Ready:** Instant toggle between **English / বাংলা** and **Light / Dark** mode with a mobile-friendly responsive layout.
* **100% Private & Offline-First:** All parsing, graph layout, and file exports run locally in your browser—your code never leaves your device.

---

## Screenshots

### Desktop View
| Control Flow Graph (CFG) | Flowchart & Dark Mode |
| :---: | :---: |
| <img src="screenshots/desktop-cfg.png" alt="Desktop CFG View" width="100%" /> | <img src="screenshots/desktop-flowchart.png" alt="Desktop Flowchart View" width="100%" /> |

| Cyclomatic Complexity & Test Cases |
| :---: |
| <img src="screenshots/desktop-complexity.png" alt="Desktop Complexity Dashboard" width="85%" /> |

### Mobile View (PWA)
<div align="center">
  <img src="screenshots/mobile-home.png" alt="Mobile Editor View" width="240" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="screenshots/mobile-cfg.png" alt="Mobile CFG View" width="240" />
</div>

---

## Install as a Mobile & Desktop App (PWA)

You can install **CodeFlow Studio** directly onto your phone or computer and use it offline anytime—no app store required.

### Android (Chrome / Edge / Brave)
1. Open **[codeflow-studio.thmahir.me](https://codeflow-studio.thmahir.me)** in your mobile browser.
2. Tap the green **Install App** button in the top header *(or tap the browser menu `⋮` → **Add to Home screen / Install app**)*.
3. Confirm **Install** — the app icon will appear on your home screen and launch in full-screen mode.

### iPhone & iPad (Safari)
1. Open **[codeflow-studio.thmahir.me](https://codeflow-studio.thmahir.me)** in **Safari**.
2. Tap the **Share** button (`⎋`) at the bottom of the screen.
3. Scroll down and select **Add to Home Screen**, then tap **Add**.

### Desktop (Chrome / Edge)
1. Visit **[codeflow-studio.thmahir.me](https://codeflow-studio.thmahir.me)**.
2. Click the **Install App** button in the header *(or the install icon in the right side of the browser address bar)*.

---

## How to Use

### Use Online or via Installed App
1. **Paste or Upload Code:** Write/paste your code, choose one of the built-in samples, or upload/drag-and-drop a `.py`, `.c`, `.cpp`, `.java`, or `.js` file.
2. **Configure & Analyze:** Click **Analyze** (optionally enable *Split compound conditions* for `&&` / `||` / `and` / `or`).
3. **Explore Results:** Switch between **CFG Graph**, **Flowchart**, **Complexity**, and **Test Cases**.
4. **Trace & Export:** Click any Test Case to highlight its path on the CFG, or export diagrams and full reports with one click.

### Run Locally
```bash
git clone [https://github.com/mahircce/CodeFlow-Studio.git](https://github.com/mahircce/CodeFlow-Studio.git)
cd CodeFlow-Studio
```
Open `index.html` in any modern browser *(for testing Service Worker / PWA install locally, serve the folder with a local server such as VS Code Live Server or `python -m http.server`)*.

---


## Cyclomatic Complexity Formulas

CodeFlow Studio verifies McCabe's Cyclomatic Complexity $V(G)$ using all three standard methods:

| Method | Formula | Description |
| :--- | :--- | :--- |
| **Edge & Node Formula** | $V(G) = E - N + 2$ | Total edges minus total nodes plus 2 |
| **Predicate Node Formula** | $V(G) = P + 1$ | Number of decision (predicate) nodes plus 1 |
| **Region Formula** | $V(G) = R$ | Total regions (bounded inner regions + 1 outer unbounded region) |

---

## Export Options

| Asset | Supported Formats |
| :--- | :--- |
| **CFG & Flowchart Diagrams** | High-Res **PNG (3x)**, **JPG (3x)**, **SVG** (optional White BG) |
| **Test Cases & Analysis Summary** | **CSV**, **Markdown (`.md`)**, Clipboard Copy |
| **Complete Printable Report** | Print-Ready **PDF Report** |

---

## Tech Stack

* **HTML5 & Embedded CSS3** — Zero external CDN dependencies, responsive split-pane & mobile layout
* **Vanilla JavaScript** — Client-side multi-language parser, hierarchical SVG layout engine, canvas raster exporter
* **PWA (Manifest + Service Worker)** — Installable standalone app with offline caching
* **GitHub Pages** — Static hosting with custom subdomain (`codeflow-studio.thmahir.me`)

---

## Credits & Disclaimer

> **Educational Purpose Only:** CodeFlow Studio is developed for academic learning and visualizing software testing concepts (Control Flow Graphs, Flowcharts, Cyclomatic Complexity, and White-Box Basis Path Testing). Results generated by the lightweight client-side parser may differ for complex language constructs—please verify manually for exams or production use.

* **Developed by:** [T H Mahir](https://bio.link/thmahir) • [GitHub (@mahircce)](https://github.com/mahircce)
* **Co-built with:** Gemini AI

---

<div align="center">
  If CodeFlow Studio helps with your Software Engineering coursework, consider leaving a ⭐ on the repository!
</div>
