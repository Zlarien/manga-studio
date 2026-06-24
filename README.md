<div align="center">

# 墨 Manga Studio

### AI Manga, Anime & Illustration Generator — powered by Google Gemini

*Pick a style, describe a scene, and watch it come to life. No build step, no backend, no framework — one HTML file.*

<br>

[![Made with Vanilla JS](https://img.shields.io/badge/Vanilla_JS-zero_dependencies-f7df1e?style=flat-square&logo=javascript&logoColor=black)](#-tech-stack)
[![Gemini API](https://img.shields.io/badge/Google-Gemini_API-8b7cf6?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev/)
[![Single File](https://img.shields.io/badge/Architecture-single_file-ff6b9d?style=flat-square)](#-how-it-works)
[![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)](#-license)

**English** · [Version française »](./README.fr.md)

</div>

---

## ✨ Overview

**Manga Studio** is a self-contained web app that turns text prompts into manga, anime, and illustration artwork using Google's Gemini image models. Everything — UI, state, API calls, gallery, image editing — lives in a **single `index.html` file** you can open directly in a browser. You bring your own Gemini API key; nothing is stored on a server.

> 📖 **The story behind it.** This started as a weekend experiment. I'd been watching Shubham Saboo's *30 fps 3D whiteboard* demo and wanted to see how far a single-file, bring-your-own-key app could go. When Google shipped **Nano Banana Pro** (Gemini's image model), I jumped on it the week it dropped and built this around it. It's a real "ship something the day the tool exists" project — rough edges included, and documented honestly below.

---

## 🎬 Demo

![Manga Studio screenshot](docs/screenshot.png)

Open `index.html`, paste your key, type a prompt, hit **Generate**. That's the whole loop.

---

## 🚀 Features

| | Feature | What it does |
|---|---|---|
| 🎨 | **8 art styles** | Shōnen, Shōjo, Seinen, Chibi, Anime, Comic, Cartoon, Webtoon — each with a hand-tuned prompt template |
| 📐 | **Real aspect ratios** | 1:1, 3:4, 4:3, 9:16 sent through the API's `imageConfig`, not just as a text hint |
| 🔗 | **Story Mode** | Re-injects reference images so characters stay recognizable across generations |
| 📎 | **Multi-reference** | Upload up to 4 reference images, or promote any generated image to a reference in one click |
| 🔧 | **Rectify** | Describe what's wrong with an image and ask the model to fix only that |
| 🖼️ | **Gallery + lightbox** | Browse, zoom, and download every generation locally |
| ⚡ | **Model picker** | Switch between several Gemini image models from the top bar |
| ⌨️ | **UX polish** | Quick-prompt chips, char counter, toasts, loading states, `Ctrl/Cmd+Enter` to generate |

---

## 🏃 Getting started

No install, no `npm`, no server required.

```bash
# 1. Clone
git clone https://github.com/Zlarien/manga-studio.git
cd manga-studio

# 2. Open it
#    - double-click index.html, or
#    - serve it locally (recommended):
python -m http.server 8000
#    then visit http://localhost:8000
```

Then:

1. Get a **free Gemini API key** from [Google AI Studio](https://aistudio.google.com/apikey).
2. Paste it into the key field in the top bar.
3. Pick a style, write a prompt, click **✦ Generate Artwork**.

> The key lives only in your browser tab and is sent directly to Google's API. It is never sent anywhere else and never committed to this repo.

---

## 🧠 How it works

```
┌─────────────────────────────────────────────────────────┐
│  index.html  (UI + CSS + JS, ~2,000 lines, no deps)      │
│                                                           │
│  prompt + style template + aspect ratio + refs           │
│                       │                                   │
│                       ▼                                   │
│        buildFullPrompt()  ──►  fetch()  ──►  Gemini API   │
│                       │                                   │
│                       ▼                                   │
│        base64 image  ──►  gallery  ──►  download / ref    │
└─────────────────────────────────────────────────────────┘
```

- Each **style** is a detailed prompt fragment (line weight, shading, references like *Berserk* or *Sailor Moon*) merged with the user's text.
- **Aspect ratio** is passed via `generationConfig.imageConfig.aspectRatio` so the model actually respects the format.
- **Story Mode** attaches reference images as `inlineData` parts and lowers the temperature to keep characters stable.

---

## ⚖️ Honest notes — what's good and what isn't

I'd rather be upfront than oversell. This is a demo project, not a product.

### 👍 What works well
- **Truly zero-friction**: one file, no build, runs offline except for the API call.
- **Genuinely polished UI** for a single-file app — animations, error surfacing, gallery, lightbox.
- **Solid prompt engineering**: the per-style templates produce coherent, on-theme results.
- **Thoughtful extras** most demos skip: rectify flow, reference promotion, keyboard shortcuts.

### 👎 Known limitations
- **Style consistency drifts across images.** This is the big one. Even with Story Mode, the same "graphic style" isn't perfectly held from one generation to the next — it's largely a limitation of how image models work (each call is independent). Story Mode helps with *characters* more than with *rendering style*, and it anchors on the *last* image rather than a fixed reference, so style can slowly drift. A "pin this as the style anchor + fixed seed" mode is the planned fix.
- **API key in the URL hash.** For convenience the app can read the key from `location.hash`. Handy for sharing a pre-filled link, but a key in a URL can leak via history/logs — use at your own risk, and never paste a shared key into an untrusted page.
- **Bleeding-edge model IDs.** Built around preview models the week they launched; some IDs in the picker are previews that may change or be retired by Google. One entry is a text/reasoning model that won't return images — pick an image model if you get a "returned text, not image" error.
- **No persistence.** The gallery lives in memory; refreshing clears it.

---

## 🗺️ Roadmap

- [ ] **Style Anchor** — pin one image as a fixed style reference + lock the seed for real cross-image consistency
- [ ] Persist gallery to `localStorage`
- [ ] Optional thin proxy so the key never touches the browser URL
- [ ] Batch / panel generation for full manga pages
- [ ] Export a multi-panel page layout

---

## 🛠️ Tech stack

- **Vanilla HTML / CSS / JavaScript** — no framework, no bundler, no dependencies
- **Google Gemini API** (`generativelanguage.googleapis.com`) for image generation
- **CSS custom properties** for theming, with hand-written animations
- Designed entirely client-side (bring-your-own-key)

> **Why no framework?** The goal was to prove how much product you can ship in one portable file. It loads instantly, deploys anywhere static, and is trivial to read end-to-end.

---

## 📁 Repository

```
.
├── index.html      # the app (current version)
├── indexV1.html    # earlier iteration, kept for reference
├── README.md       # you are here
└── README.fr.md    # French version
```

---

## 🤝 Contributing

Issues and PRs welcome — especially around the style-consistency problem. If you have a clean approach to locking style across generations, I'd love to see it.

## 📄 License

MIT — do whatever you want, no warranty. See `LICENSE`.

---

<div align="center">

Built in a weekend, the week the model shipped. 🍌

</div>
