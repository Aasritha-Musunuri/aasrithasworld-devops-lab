# Aasritha’s World — DevOps Lab

[Open the website](https://aasritha-musunuri.github.io/aasrithasworld-devops-lab/)

I’m learning DevOps and using this website to organise and read my notes.

My lessons are stored in [DevOps Learning Journey](https://github.com/Aasritha-Musunuri/Devops/tree/main/DevOps-Learning-Journey). This repository contains the website that displays them.

Through this project, I’m practising Git, GitHub Actions, and publishing a website with GitHub Pages.

The site includes topic diagrams, search, light and dark themes, bookmarks, and reading progress. Bookmarks and progress are saved in the browser you use.

## Run locally

Install Node.js and place the `DevOps-Learning-Journey` folder next to this repository’s folder. Keep day folders inside their modules, such as `Foundations/` and `Linux/`.

Run `start.cmd` on Windows, or `node server.mjs`, then open http://127.0.0.1:4173.

## How publishing works

GitHub Actions fetches the learning notes, generates `dist/lessons.json`, and publishes the `dist/` folder to GitHub Pages. The workflow runs when changes are pushed to `main`, when started manually, and on a twice-hourly schedule. Scheduled runs may be delayed.

The original Markdown lessons stay in the notes repository. For hosting and domain details, see [HOSTING.md](HOSTING.md).
