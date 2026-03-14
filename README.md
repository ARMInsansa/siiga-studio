# ✦ Siiga Studio

> A web-based graphic design tool — create, design, and export beautiful visuals right in your browser.

![Siiga Studio](https://img.shields.io/badge/Siiga-Studio-7c6af7?style=for-the-badge&logoColor=white)
![Status](https://img.shields.io/badge/Status-Live-34d399?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-38bdf8?style=for-the-badge)

-----

## 🎨 What is Siiga Studio?

**Siiga Studio** is a browser-based graphic design tool inspired by Canva. It lets anyone create stunning designs — social media posts, posters, banners, and more — with zero installation required. Just open and design.

Built with **Fabric.js** for a powerful interactive canvas, it supports drag-and-drop editing, shape tools, text styling, AI image generation, and one-click export.

-----

## ✨ Features

- **Interactive Canvas** — Drag, resize, rotate, and layer elements freely
- **Shape Tools** — Rectangle, Circle, Triangle, Line, Star, Arrow, and more
- **Text Editing** — Rich typography with font picker, size, bold, italic, underline, and alignment
- **AI Image Generation** — Generate images from text prompts using DALL·E 3 (requires OpenAI API key)
- **Templates** — Starter templates to jumpstart your designs
- **Layers Panel** — View, reorder, and toggle visibility of all elements
- **Color Tools** — Swatches, custom color picker, gradient backgrounds
- **Undo / Redo** — Full history support (up to 50 states)
- **Keyboard Shortcuts** — Productive design workflow
- **Export** — Download as PNG, JPG, SVG, or JSON
- **Zero Dependencies** — Single HTML file, no build step required

-----

## 🚀 Getting Started

### Option 1 — Open directly in your browser

Just download `index.html` and open it in any modern browser. No server needed.

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/siiga-studio.git

# Open in browser
open siiga-studio/index.html
```

### Option 2 — Deploy to Vercel (recommended)

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
cd siiga-studio
vercel
```

### Option 3 — Deploy to Netlify

Drag and drop the `index.html` file onto [app.netlify.com](https://app.netlify.com) — done in 30 seconds.

-----

## 🤖 AI Image Generation

Siiga Studio integrates with **OpenAI DALL·E 3** to generate images from text prompts.

1. Open the **AI** tab in the left sidebar
1. Enter your [OpenAI API key](https://platform.openai.com/api-keys) (stored locally in your browser, never sent anywhere else)
1. Type a prompt and hit **Generate**
1. The image is placed directly onto your canvas

> **No API key?** The tool works in demo mode with gradient placeholder images.

-----

## ⌨️ Keyboard Shortcuts

|Shortcut              |Action            |
|----------------------|------------------|
|`Ctrl + Z`            |Undo              |
|`Ctrl + Y`            |Redo              |
|`Ctrl + D`            |Duplicate selected|
|`Delete` / `Backspace`|Delete selected   |
|`Escape`              |Deselect all      |
|`Arrow Keys`          |Nudge element 1px |
|`Shift + Arrow Keys`  |Nudge element 10px|
|`Ctrl + Scroll`       |Zoom in / out     |

-----

## 🗂️ Project Structure

```
siiga-studio/
├── index.html       # The entire application (single file)
└── README.md        # You are here
```

Siiga Studio is intentionally a **single-file application** — making it trivially easy to deploy anywhere.

-----

## 🛣️ Roadmap

- [ ] Image upload from device
- [ ] PDF export
- [ ] Supabase authentication & cloud save
- [ ] More templates
- [ ] Custom fonts upload
- [ ] Collaborative editing (multiplayer)
- [ ] Mobile touch support
- [ ] Next.js App Router migration

-----

## 🧱 Tech Stack

|Layer        |Technology                                       |
|-------------|-------------------------------------------------|
|UI Framework |Vanilla JS + HTML/CSS                            |
|Canvas Engine|[Fabric.js 5](http://fabricjs.com/)              |
|Fonts        |Google Fonts (Instrument Serif, DM Sans, DM Mono)|
|AI           |OpenAI DALL·E 3 API                              |
|Hosting      |Vercel / Netlify / GitHub Pages                  |

-----

## 📦 Deployment Options

|Platform                                        |Cost|Custom Domain|Speed    |
|------------------------------------------------|----|-------------|---------|
|[Vercel](https://vercel.com)                    |Free|✅            |⚡ Fastest|
|[Netlify](https://netlify.com)                  |Free|✅            |⚡ Fast   |
|[GitHub Pages](https://pages.github.com)        |Free|✅            |✅ Good   |
|[Cloudflare Pages](https://pages.cloudflare.com)|Free|✅            |⚡ Fastest|

-----

## 📄 License

MIT License — free to use, modify, and distribute.

-----

## 🙌 Contributing

Contributions, issues, and feature requests are welcome! Feel free to open a [GitHub Issue](https://github.com/arminsansa/siiga-studio/issues) or submit a pull request.

-----

<p align="center">Made with ✦ by <strong>Siiga Studio</strong></p>
