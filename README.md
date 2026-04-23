# Fishwife Run

A playable illustration — a single-lane endless runner built around
Fishwife's Starter Pack tins. The mascot runs along the dock; the
player taps / presses space to jump, catching fish of the currently
active color. Every 3 fish of the same color unlocks a tin; filling
all 4 tins reveals a discount code.

## Play

Open `index.html` in any modern browser, or host the folder as a
static site (GitHub Pages works out of the box).

Controls:
- **Space** / tap — jump
- Catch fish, dodge obstacles, fill all 4 tins.

## Project structure

```
index.html              single-file app (HTML + CSS + vanilla JS + Canvas)
assets/
  characters/           mascot sprites + favicon
  fish/                 4 fish species + "got away" poses
  obstacles/            dockside obstacles (baskets, tins, watermelon…)
  stars/                page decoration
  tins/                 the 4 Starter Pack product PNGs
```

## Stack

- HTML5 Canvas for gameplay
- Vanilla JS, no build step
- Fraunces + Inter (Google Fonts)
- All art is PNG / inline SVG

## Hosting

To publish on GitHub Pages, push to the default branch and enable
Pages from the repository settings. No build required.
