# ShortScript Studio

<p align="center">
  <img src="./assets/shortscript-mark.svg" alt="ShortScript Studio logo" width="96">
</p>

<p align="center">
  A calm, focused workspace for turning ideas into clear short-form video scripts.
</p>

<p align="center">
  <a href="./index.html"><img src="https://img.shields.io/badge/Live%20app-ShortScript%20Studio-1a1916?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open the live app"></a>
  <img src="https://img.shields.io/badge/HTML5-1a1916?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1a1916?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Vanilla%20JavaScript-1a1916?style=for-the-badge&logo=javascript&logoColor=white" alt="Vanilla JavaScript">
</p>

## About

ShortScript Studio is a browser-based writing tool for creators, marketers, and developers who make short-form content. It helps shape an idea into a timed, easy-to-review script without distracting setup or a complex workflow.

Everything runs locally in the browser. Drafts are stored in `localStorage`, so your writing stays on your device and the app works without a backend.

## Highlights

- Choose a content direction and a script structure that fits the idea.
- Build a script from a hook, context, key segments, conclusion, and call to action.
- See estimated duration, word count, and segment timing as you write.
- Reorder segments with drag and drop.
- Save, search, duplicate, back up, and restore scripts in a personal library.
- Switch between light and dark themes.
- Export scripts as plain text, Markdown, or print-ready PDF.
- Generate a clean prompt for continuing the writing process with an AI tool of your choice.

## Getting started

No build step or package installation is required.

1. Clone or download this repository.
2. Open [`index.html`](./index.html) in a modern browser.
3. Choose a content direction, write your first hook, and develop the script from there.

For a local server preview, run:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Project structure

```text
.
├── assets/
│   └── shortscript-mark.svg
├── index.html
└── README.md
```

## Built with

- Semantic HTML
- Custom CSS with light and dark themes
- Vanilla JavaScript
- Browser `localStorage` and Blob APIs

## Privacy

ShortScript Studio does not require an account and does not send drafts to a server. Saved scripts remain in the browser profile where they were created. Use the built-in backup action before clearing browser data or moving to another device.

## About the creator

ShortScript Studio is an independent portfolio project by **PVegananda**, created to explore thoughtful interface design, useful browser-native workflows, and practical tools for content creators.

---

Made with care for clearer ideas and better short-form storytelling.
