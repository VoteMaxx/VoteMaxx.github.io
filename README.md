# VoteMaxx.github.io

Maxx Turing's website as a community activist and Liberal Democrat campaigner in Islington, with an archive of the 2022 local election campaign. Live at https://votemaxx.com/.

## How it's built

Plain HTML, CSS and JavaScript, from an HTML5 UP template. There's no build step: GitHub Pages publishes `main` as it is, a few minutes after each push. `CNAME` gives the site its address, votemaxx.com; deleting it takes the site off that address.

Each page is a folder with an `index.html`, such as `about/`, `candidates/`, `2021-results/` and `2022-results/`. Styles are in `assets/css/main.css`.

## Previewing it

From this folder, start a local web server:

    python3 -m http.server 8000

then open http://localhost:8000/.
