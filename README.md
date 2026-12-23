# Portfolio

Personal site of Saiyed Mohd Ahmad, integration specialist working with SAP Integration Suite and SnapLogic.

Live at **https://smxhmxd.github.io/Portfolio/**

## Structure

```
index.html                    the whole site (one page)
css/site.css                  styles, no build step
favicon.svg                   tab icon
assets/img/saiyed-ahmad.webp  portrait
v1/                           the December 2026 version, served at /Portfolio/v1/
```

Plain HTML and CSS with no dependencies. The font (Plein) loads from Fontshare.

## Run locally

```sh
python -m http.server 5190
```

Then open http://localhost:5190.

## Deploy

GitHub Pages serves the `main` branch from the repository root. Pushing to `main` publishes the site.

## Previous versions

- [`archive/v1-2026`](https://github.com/smxhmxd/Portfolio/tree/archive/v1-2026): the first integration-specialist version, December 2026. Also live at https://smxhmxd.github.io/Portfolio/v1/
- [`archive/v1-2023`](https://github.com/smxhmxd/Portfolio/tree/archive/v1-2023): the earlier web-developer portfolio
