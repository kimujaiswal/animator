# Animator

An in-browser, live-coding canvas. You write a small `draw` function using a built-in scripting language (primitives like `Path`, `Line`, and `Point`, plus list helpers), and the app renders and animates it on a canvas. Compiled from Gleam with the Lustre framework down to static JS/CSS/HTML, deployed with GitHub Pages.

## Features

A code editor pane for writing `draw` functions, with a shape slider and speed control. A saved library of example drawings, including a 16-square rotating starburst/mandala and traced pictures (Christmas tree, heart). Two unlockable mini-games built on the same canvas engine: a Pac-Man-style maze chase with chasers and lives, and a Geometry Dash-style runner with a shared point system.

## Running it

Live demo: https://kimujaiswal.github.io/animator/

To run locally, the compiled JS/CSS/HTML are already checked into the repo, so there's no build step:

```bash
git clone https://github.com/kimujaiswal/animator.git
cd animator
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser.
