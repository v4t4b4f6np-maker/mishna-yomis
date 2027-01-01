# Mishna Yomis website

Static site, deployed by Cloudflare as the Worker "mishna-yomis" from the root of this repository (branch main).
Address: https://mishna-yomis.mpnp2gsdyj.workers.dev

- `index.html`: the page
- `days/`: each day's material, with `days/index.json` listing the dates
- `texts/`: mishna and Bartenura (Torat Emet, by way of Sefaria, CC BY-NC)
- `video/`, `img/comics/`: animated videos and comics, from 2026-12-29 on
- `fonts/`, `js/`: fonts and PDF libraries, kept here so that the page loads nothing from other sites

A daily scheduled task copies new material here from the shared edition. If the address changes, update it in `index.html` and remake `img/qr.png`.
