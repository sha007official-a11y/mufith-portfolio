# I. Mufith — Video Editor Portfolio

A responsive, single-page portfolio for showcasing I. Mufith's video editing work, services, and contact links.

## Features

- Selected-work gallery with video previews hosted on Google Drive
- About, services, and contact sections
- Responsive navigation and layouts
- Motion effects that respect the visitor's reduced-motion preference
- No framework, build step, or package dependencies

## Run locally

From the project directory, start a local web server:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Project structure

- `index.html` — the complete site, including its styles and scripts

Update the portfolio content, contact links, and Google Drive gallery entries in `index.html`. Google Fonts and the gallery media are loaded from external services, so an internet connection is needed for those resources.
