# Eenheden123D

A small web app for practicing unit conversions in Dutch: **length (1D)**, **area (2D)** and **volume (3D)**. You get a random conversion question, type your answer, and the app checks it instantly. An optional timer adds a bit of pressure.

> Interface language: Dutch 🇳🇱

## Features

- **Three modes**
  - **1D (lengte):** mm, cm, dm, m, dam, hm, km
  - **2D (oppervlakte):** mm², cm², dm², m², dam², hm², km²
  - **3D (inhoud):** mm³, cm³, dm³, m³, dam³, hm³, km³
- **Random questions:** a random value and a random pair of different units every time
- **Instant feedback:** shows whether your answer is correct, and the right answer if it is not
- **Score counters:** keeps track of correct (*Goed*) and wrong (*Fout*) answers
- **Timer:** choose *Uit* (off), 15, 30 or 60 seconds (default: 30). When time runs out, the question counts as wrong and the correct answer is shown
- **Keyboard friendly:** press `Enter` to check your answer
- **Decimal comma or point:** both `1,5` and `1.5` are accepted
- **Responsive layout:** works on desktop and mobile (Bootstrap 5)

## How to use

1. Pick what you want to practice (1D, 2D or 3D).
2. Optionally set the timer.
3. Convert the given value to the requested unit and type your answer.
4. Click **CHECK** (or press `Enter`).
5. Click **NIEUW** for the next question.

## Getting started

No build step or dependencies to install.

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

Then open `eenheden123.html` in your browser.

> **Note:** Bootstrap is loaded from a CDN (jsDelivr), so you need an internet connection the first time you open the page.

### Host it with GitHub Pages (optional)

1. Rename `eenheden123.html` to `index.html` (or link to it directly).
2. Go to **Settings → Pages** in your repository.
3. Select the `main` branch and the `/ (root)` folder, then save.
4. Your app will be live at `https://<your-username>.github.io/<your-repo>/`.

## Project structure

```
.
├── eenheden123.html   # Page layout (Bootstrap markup)
├── eenheden.js        # Question generation, answer checking, timer, scoring
├── style.css          # Custom styling
└── README.md
```

## How it works

- All units are stored relative to the smallest unit in that dimension (e.g. `mm`, `mm²`, `mm³`).
- A conversion factor is calculated as `factor = from / to`, and the correct answer is `value × factor`.
- Answers are accepted with a small tolerance (0.001%) to avoid rounding issues.
- Very large or very small results are shown with limited precision to keep them readable.

## Built with

- HTML5, CSS3, vanilla JavaScript
- [Bootstrap 5.3.3](https://getbootstrap.com/)

## Author

Made by **Majed**
