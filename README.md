# klouche-yacine.github.io

Personal portfolio site — **[klouche-yacine.github.io](https://klouche-yacine.github.io)**

Developer working across web, mobile, and machine learning. Python, Flutter, FastAPI.
Master's in Information Systems & Web Technologies, Université Oran 1 Ahmed Ben Bella.

![Portfolio homepage](screenshots/hero.png)

## Screenshots

| Projects | Skills |
| :--- | :--- |
| ![Projects section](screenshots/projects.png) | ![Skills section](screenshots/skills.png) |

<details>
<summary><b>Mobile view</b> and <b>full page</b></summary>

<br>

<img src="screenshots/mobile.png" alt="Mobile layout" width="320">

Full page: [`screenshots/full-page.png`](screenshots/full-page.png)

</details>

## Featured projects

| Project | Context | Stack | Result |
| :--- | :--- | :--- | :--- |
| **Record Linkage System** | Master's thesis (PFE) | Python, PyTorch, scikit-learn, MLflow, Optuna, FastAPI, Docker | **F1 0.930** vs 0.839 baseline |
| **Travel Agency Application** | Final bachelor's project | Flutter, Dart, Firebase | Cross-platform app + admin interface |
| **To-Do List Application** | Personal project | Flutter, Dart, SQLite, Provider | Fully offline-capable |

The record linkage engine covers the full pipeline: blocking and candidate generation,
phonetic and string similarity features (Jaro-Winkler, Soundex), ML classification of
record pairs, and graph-based clustering to resolve matches transitively — served
through FastAPI, with MLflow tracking experiments and Optuna tuning the models.

## How it's built

A single self-contained `index.html`. No framework, no build step, no dependencies,
no JavaScript bundle — all CSS and JS are inline, and Google Fonts is the only
external request.

- **Layout** — CSS grid and flexbox, responsive at 860px and 760px breakpoints
- **Motion** — animated gradient blobs and scroll-reveal sections via
  `IntersectionObserver`, all disabled under `prefers-reduced-motion`
- **Type** — Space Grotesk (display), Inter (body), JetBrains Mono (accents)
- **Theme** — dark, with a violet → pink → amber → cyan gradient system

## Repository layout

```
index.html                  the entire site
CV_Klouche_Yacine_EN.pdf    CV, linked from the hero "Download CV" button
screenshots/                README images
.nojekyll                   serve files as-is, skip the Jekyll build
```

## Running locally

No tooling required — open the file directly:

```bash
open index.html
```

Or serve it, which more closely matches GitHub Pages:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

GitHub Pages builds from the `master` branch root. Pushing to `master` publishes the
site; `.nojekyll` tells Pages to serve the files directly rather than running them
through Jekyll.

## Contact

Links to email, GitHub, LinkedIn, and WhatsApp are in the
[contact section](https://klouche-yacine.github.io/#contact) of the site.
