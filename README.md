<div align="center">

# 🎮 GN-Math

**Fast, lightweight, static unblocked browser games built to run anywhere.**

[![Deploy with GitHub Pages](https://shields.io)](https://github.com)
[![HTML5](https://shields.io)]()
[![CSS3](https://shields.io)]()
[![JavaScript](https://shields.io)]()

[🕹️ Play Live Demo](https://github.io) • [🐛 Report a Bug](https://github.com) • [💡 Request a Game](https://github.com)

</div>

---

## 📖 About

**GN-Math** is an open-source, static web arcade designed for instant, zero-download browser gaming. Built entirely with standard web technologies, it runs smoothly on Chromebooks, desktops, and mobile browsers without requiring backend servers or external databases.

## ✨ Features

* **⚡ Zero Dependencies:** Pure HTML, CSS, and Vanilla JavaScript—no build tools or heavy frameworks required.
* **📂 Offline & Local Support:** Works directly via GitHub Pages, static web hosts, or locally using `file://` / `singlefile.html`.
* **🔍 Instant Search & Filtering:** Quickly browse and filter through hundreds of titles by name or genre.
* **🕵️ Tab Cloaking & Custom Settings:** Built-in settings to customize tab titles and favicons for privacy.
* **📱 Cross-Device Friendly:** Lightweight UI optimized for low-end school hardware and modern browsers alike.

---

## 🚀 Quick Start & Self-Hosting

Because GN-Math is a static site, you can deploy your own mirror in under two minutes:

### Option 1: Deploy via GitHub Pages (Recommended)
1. **Fork** this repository by clicking the **Fork** button in the top-right corner.
2. Go to your forked repository's **Settings** > **Pages**.
3. Under **Build and deployment**, set the Source to **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then click **Save**.
5. Your live site will be ready at `https://<your-username>.github.io/<repo-name>/`.

### Option 2: Run Locally
```bash
# Clone the repository
git clone https://github.com

# Navigate into the directory
cd gn-math

# Open index.html in your default browser (or use a local server like VS Code Live Server)
open index.html
```

---

## 🗂️ Project Structure

```text
gn-math/
├── index.html        # Main arcade hub & game catalog
├── singlefile.html   # Standalone all-in-one build for offline use
├── style.css         # Core styling and responsive grid layout
├── script.js         # Search, filtering, and tab cloaking logic
├── gnmath.js         # Game loader and asset handler
└── favicon.png       # Site icon
```

---

## 🤝 Contributing & Game Requests

Want to add a new game or fix a broken embed? Contributions are welcome!

1. Fork the repository.
2. Create a new branch (`git checkout -b add-new-game`).
3. Add your game files or update the game catalog configuration.
4. Commit your changes (`git commit -m "Add [Game Name]"`).
5. Push to the branch (`git push origin add-new-game`) and open a **Pull Request**.

---

## ⚠️ Disclaimer

This repository hosts only the web interface and loader code. All game titles, trademarks, and assets belong to their respective owners and developers. If you are a copyright holder and wish to have content removed, please open an issue or submit a takedown request.
