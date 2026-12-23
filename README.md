# Roema

Website project for Roema, built with HTML, CSS, JavaScript and PHP components. The repository contains the Nisoz-based website source, static pages and supporting assets.

**Deployment:** [roema.vercel.app](https://roema.vercel.app)

## Project structure

| Path | Purpose |
| --- | --- |
| `nisoz/files/` | Website pages and assets |
| `nisoz/files/index.html` | Main HTML entry point |
| `nisoz/files/assets/` | Supporting website assets |
| `nisoz/documentations/` | Template documentation |
| `nisoz/icons/` | Icon resources |

## Local preview

From the repository root, serve the website directory locally with Python 3:

```sh
python -m http.server 8000 --directory nisoz/files
```

Open [http://localhost:8000](http://localhost:8000). This previews static pages; PHP-dependent features require a properly configured PHP environment. Production settings and local preview may differ.

## Maintenance

- Keep changes focused and document them in commit messages.
- Preview affected pages before deploying.
- Keep credentials and environment-specific configuration out of version control.

## Third-party materials

This repository contains Nisoz template materials and associated assets. Their use and redistribution are subject to the applicable upstream license terms. This README does not grant additional rights to third-party materials.
