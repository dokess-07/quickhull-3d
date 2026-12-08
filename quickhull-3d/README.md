# 🔺 QuickHull in 3D — Interactive Presentation

[![Live demo](https://img.shields.io/badge/live-demo-ff2e88)](https://dokess-07.github.io/quickhull-3d/)
![HTML](https://img.shields.io/badge/HTML%20%2F%20CSS%20%2F%20JS-e34f26)
![Three.js](https://img.shields.io/badge/Three.js-r128-black)
![License](https://img.shields.io/badge/license-MIT-green)

An interactive, game-style web presentation about the **QuickHull** algorithm — computing the convex hull of a set of points with *divide and conquer*. It includes a rotating 3D hull (Three.js), a step-by-step animation, a playable mini-game, a quiz and comparisons with other convex hull algorithms.

Course project for **Advanced Algorithmics** at **ENSA Khouribga**, supervised by **Pr. Ennaji**.

> 🌍 The content of the presentation is in **French**.

![Title slide](docs/screenshots/title.png)

## ✨ What's inside

The deck has 17 slides: history of the convex hull, the pioneers (Graham, Jarvis, Eddy, Bykat…), convex vs. concave sets, the divide-and-conquer idea, a step-by-step walkthrough, pseudo-code, Python code, complexity (`O(n log n)` on average, `O(n²)` worst case), pros & cons, comparison with Graham scan, Jarvis march and Chan's algorithm, real-world applications (robotics, video games, image processing, geometry) and a 10-question quiz.

| Interactive piece | Description |
|---|---|
| 🧊 **3D hull** | Rotating convex hull rendered with Three.js on the title slide |
| 🎬 **Step-by-step** | Walk through QuickHull one step at a time on 13 labelled points ([`demos/quickhull_pas_a_pas.html`](demos/quickhull_pas_a_pas.html)) |
| 🎮 **Hull Runner** | A mini-game where *you* play the algorithm: click the right points, earn score, level up ([`demos/hull_runner.html`](demos/hull_runner.html)) |
| 🧠 **Quiz** | 10 questions to test yourself |
| 🃏 **Algorithm cards** | Click a card to open details and complexity of each compared algorithm |

| Step-by-step demo | Hull Runner |
|---|---|
| ![Step-by-step](docs/screenshots/step-by-step.png) | ![Hull Runner](docs/screenshots/hull-runner.png) |

## 🚀 Run it

**Online:** <https://dokess-07.github.io/quickhull-3d/>

**Locally** — no build step and no dependencies to install:

```bash
git clone https://github.com/dokess-07/quickhull-3d.git
cd quickhull-3d
python -m http.server 8000      # or: npx serve
```

Then open <http://localhost:8000>. (Opening `index.html` directly by double-click also works in most browsers, but a local server is more reliable.)

> An internet connection is needed on first load: **Three.js** (r128, cdnjs) and the **Google Fonts** are loaded from CDNs.

### Controls

| Action | Keys / mouse |
|---|---|
| Next slide | `→`, `PageDown`, or the **Suivant** button |
| Previous slide | `←`, `PageUp`, or the **Précédent** button |
| Close a pop-up | `Esc` |

## 📁 Project structure

```
.
├── index.html                    # The presentation (slides, 3D scene, quiz)
├── demos/
│   ├── quickhull_pas_a_pas.html  # Step-by-step animation (embedded in the deck)
│   └── hull_runner.html          # Mini-game (embedded in the deck)
├── img/                          # Illustrations and portraits
├── media/ending.webm             # Closing video
└── docs/screenshots/             # Images used in this README
```

## 🌐 Publish with GitHub Pages

1. Push the repo to GitHub.
2. Go to **Settings → Pages**.
3. Under *Build and deployment*, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After a minute the site is live at `https://dokess-07.github.io/quickhull-3d/`.

## 🧰 Built with

- Vanilla **HTML / CSS / JavaScript** (single-file slides, no framework)
- [**Three.js**](https://threejs.org/) r128 for the 3D hull
- Google Fonts: Space Grotesk, JetBrains Mono, Bungee, Amarante

## 👥 Authors

- Abderrahmane Khayakkoute
- Ilyas El Houari
- Mossabe Zerradi

Supervised by **Pr. Ennaji** — ENSA Khouribga.

## 📄 License

Code released under the [MIT License](LICENSE). Images and the video in `img/` and `media/` are included for educational purposes; their rights belong to their respective owners.
