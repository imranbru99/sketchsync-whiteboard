# 🎨 SketchSync — Free Online Whiteboard & Collaborative Drawing Tool

<div align="center">

![SketchSync Banner](https://img.shields.io/badge/SketchSync-Free%20Online%20Whiteboard-6c63ff?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMiAyTDIgN2wxMCA1IDEwLTV6Ii8+PC9zdmc+)

[![License: MIT](https://img.shields.io/badge/License-MIT-00d9b5?style=flat-square)](LICENSE)
[![HTML5](https://img.shields.io/badge/Built%20With-HTML5%20%2B%20Canvas-ff6b9d?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-6c63ff?style=flat-square)](#)
[![Single File](https://img.shields.io/badge/Size-Single%20File-ffd93d?style=flat-square)](#)
[![Stars](https://img.shields.io/github/stars/imranbru99/sketchsync-whiteboard?style=flat-square&color=ff6b9d)](https://github.com/imranbru99/sketchsync-whiteboard/stargazers)

**The most complete, modern, free online whiteboard — built in a single HTML file.**  
No backend. No login. No dependencies. Just open and draw.

[🚀 Live Demo](https://imranbru99.github.io/sketchsync-whiteboard/) · [📦 Download](https://github.com/imranbru99/sketchsync-whiteboard) · [🐛 Report Bug](https://imrandev.bd/contact) · [✨ Request Feature](https://imrandev.bd/contact) · [✨ Youtube Video](https://youtu.be/9uyPE2j9DQA)

</div>

---

## 📸 Preview

> A sleek, dark-themed premium whiteboard with a full suite of professional drawing tools — right in your browser.

```
✦ Dark premium UI  ✦ Full canvas tools  ✦ Zero install  ✦ Export ready
```

---

## ✨ Features

### 🖊️ Drawing & Freehand Tools
- **Pen Tool** — Smooth freehand drawing with natural curves
- **Brush Tool** — Thicker, softer brush strokes for expressive drawing
- **Highlighter Tool** — Semi-transparent marker for emphasis and annotation
- **Eraser Tool** — Erase objects precisely with a visual circular cursor

### ⬡ Shape Tools
- **Rectangle** — Draw perfect or freeform rectangles
- **Ellipse / Circle** — Circles and ellipses with optional fill
- **Triangle** — Equilateral and proportional triangles
- **Diamond** — Rhombus / diamond shapes for flowcharts
- **Star** — 5-pointed stars with inner/outer radius control
- **Hexagon** — Regular hexagons for diagrams and maps
- **Arrow** — Directional arrows with automatic arrowhead
- **Line** — Straight lines at any angle

### 📝 Content & Annotation Tools
- **Text Tool** — Click anywhere to type, with custom font size and color
- **Sticky Notes** — Colorful sticky notes with title and body text (random colors)
- **Image Upload** — Add images via click-to-upload or drag & drop onto the canvas
- **Double-click to Edit** — Edit any text or sticky note content inline

### 🎨 Style & Properties Panel
- **16-Preset Color Swatches** for stroke and fill
- **Custom Color Picker** — Pick any hex color for stroke and fill
- **No Fill / Solid Fill Toggle** — Control shape fill mode
- **Stroke Width Selector** — 6 preset sizes from hairline to thick
- **Opacity Slider** — 10%–100% transparency for any object
- **Font Size Slider** — 10px to 120px text sizing
- **Rotation Slider** — Rotate any object from -180° to +180°

### 🧭 Navigation & Viewport
- **Pan Tool** — Drag to move around the infinite canvas
- **Mouse Wheel Zoom** — Smooth pinch/scroll zoom in and out
- **Zoom Controls** — Zoom in, out, and reset from the top bar
- **Fit to Screen** — Auto-fit all objects into view
- **Dot Grid** — Toggle a beautiful dot grid for alignment
- **Minimap** — Real-time overview of the full canvas in corner

### ⚡ Power & Productivity Features
- **Undo / Redo** — Up to 100 steps of full history
- **Select & Move** — Click to select, drag to reposition
- **Multi-select** — Select all with `Ctrl+A`
- **Duplicate Objects** — `Ctrl+D` or bottom bar button
- **Delete Objects** — `Delete` key or toolbar button
- **Bring Forward / Send Backward** — Layer ordering control
- **Flip Horizontal & Flip Vertical** — Via right-click context menu
- **Right-click Context Menu** — Duplicate, flip, layer, delete
- **Keyboard Shortcuts** — Full suite of keyboard shortcuts for every tool
- **Export PNG** — Download the board as a high-quality PNG image
- **Export SVG** — Export as scalable vector SVG
- **Clear Board** — Reset everything with confirmation prompt
- **Drag & Drop Images** — Drop image files directly onto the canvas

---

## ⌨️ Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Select Tool | `V` |
| Pan Tool | `H` |
| Pen Tool | `P` |
| Brush Tool | `B` |
| Highlighter | `M` |
| Eraser | `E` |
| Rectangle | `R` |
| Ellipse | `O` |
| Triangle | `T` |
| Arrow | `A` |
| Line | `L` |
| Text | `X` |
| Image | `I` |
| Toggle Grid | `G` |
| Fit to Screen | `F` |
| Undo | `Ctrl + Z` |
| Redo | `Ctrl + Y` |
| Select All | `Ctrl + A` |
| Duplicate | `Ctrl + D` |
| Delete | `Delete` |
| Zoom In | `Ctrl + =` |
| Zoom Out | `Ctrl + -` |
| Deselect | `Escape` |

---

## 🚀 Installation & Usage

### Option 1 — Direct Download (Recommended)
```bash
# Clone the repository
git clone https://github.com/imranbru99/sketchsync-whiteboard.git

# Navigate into the folder
cd sketchsync-whiteboard

# Open in your browser — that's it!
open whiteboard.html
```

### Option 2 — Download ZIP
1. Click the green **Code** button above
2. Click **Download ZIP**
3. Unzip and open `whiteboard.html` in any modern browser

### Option 3 — Use Directly Online
Simply host the single `whiteboard.html` file on any static hosting:
- **GitHub Pages** — Free hosting via this repo
- **Netlify** — Drag & drop the file to deploy
- **Vercel** — Push and it's live instantly

> ✅ No server required. No npm install. No build step. Just one `.html` file.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **HTML5 Canvas API** | Core drawing engine |
| **Vanilla JavaScript** | All logic, zero frameworks |
| **CSS3 Custom Properties** | Premium theming system |
| **Google Fonts (Syne + DM Sans)** | Typography |
| **FileReader API** | Image upload handling |
| **Canvas toDataURL** | PNG export |

> **Bundle size:** ~1 single HTML file · **Dependencies:** 0 · **Build tools:** None

---

## 🎯 Use Cases

- 🧑‍🏫 **Online Teaching** — Draw diagrams and explain concepts live
- 🏢 **Team Brainstorming** — Sketch ideas and flowcharts together
- 🎨 **Digital Art** — Freehand drawing and creative sketching
- 📐 **UI/UX Wireframing** — Quickly sketch screen layouts
- 📊 **Flowcharts & Diagrams** — Arrows, shapes, and text labels
- 📝 **Note Taking** — Sticky notes and annotated drawings
- 🧩 **Mind Mapping** — Visual thinking and idea organization
- 👨‍💻 **Developer Prototyping** — Quick mockups with shapes and text

---

## 🌐 Browser Support

| Browser | Support |
|---|---|
| Chrome 80+ | ✅ Full support |
| Firefox 75+ | ✅ Full support |
| Safari 14+ | ✅ Full support |
| Edge 80+ | ✅ Full support |
| Mobile Chrome | ✅ Touch support |
| Mobile Safari | ✅ Touch support |

---

## 📁 Project Structure

```
sketchsync-whiteboard/
│
├── whiteboard.html        # 🎨 The entire app — one file
├── README.md              # 📖 Documentation
└── LICENSE                # ⚖️ MIT License
```

---

## 🤝 Contributing

Contributions are welcome and appreciated! Here's how to get started:

1. **Fork** this repository
2. **Create** a feature branch: `git checkout -b feature/amazing-feature`
3. **Commit** your changes: `git commit -m 'Add amazing feature'`
4. **Push** to the branch: `git push origin feature/amazing-feature`
5. **Open** a Pull Request

Please make sure your code follows the existing style and all features work before submitting.

---

## 🐛 Known Issues & Roadmap

### Coming Soon
- [ ] Real-time multiplayer collaboration (WebSocket)
- [ ] Cloud save / load boards
- [ ] PDF export
- [ ] Layers panel
- [ ] Custom fonts selector
- [ ] Connector lines between shapes
- [ ] Templates library
- [ ] Presentation / slideshow mode

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

You are free to use, modify, and distribute this project for personal or commercial purposes.

---

## ⭐ Support This Project

If SketchSync helped you, please consider giving it a **⭐ star** on GitHub — it helps others discover it and motivates continued development!

[![Star on GitHub](https://img.shields.io/badge/⭐%20Star%20on%20GitHub-6c63ff?style=for-the-badge)](https://github.com/imranbru99/sketchsync-whiteboard)

---

## 🚀 NEED A FIX? CONTACT ME

Facing a bug or need a custom feature? Feel free to reach out — I respond fast!

| Channel | Link |
|---|---|
| 🌐 **Portfolio** | [https://imrandev.bd](https://imrandev.bd) |
| 📧 **Email** | [me@imrandev.bd](mailto:me@imrandev.bd) |
| 📞 **WhatsApp** | [+8801576918420](https://wa.me/8801576918420) |

> 💬 For bug reports, feature requests, or custom development — don't hesitate to get in touch!

---

<div align="center">

Made with ❤️ by **[Imran Dev](https://imrandev.bd)**

*If this project saved you time, a ⭐ star means the world!*

</div>
