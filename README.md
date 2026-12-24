# Shelfwise

A small, offline-first pantry rescue dashboard. Track reminder dates, find recipes using what you already have, and collect missing ingredients in a shopping list.

## Get started

Open `index.html` in a browser, or serve this directory with `python -m http.server 8000` and visit http://localhost:8000.

The first visit includes sample ingredients. Add, edit, remove, search, sort and filter them in Pantry. Recipe finder ranks five built-in recipes by exact ingredient name matches. Open a recipe to view instructions and add missing ingredients to Shopping list.

Data stays in browser local storage on the current device. Data & settings lets you export or import a JSON backup and restore the sample pantry. Clearing browser storage removes saved data. Reminder dates are organizational aids and do not determine food safety. Check product guidance before consuming food.

## Project

- `index.html` provides the application shell
- `style.css` contains responsive styling
- `app.js` contains the application and local persistence
- `scene.svg` is an original pantry illustration

No build step, account, API key or external dependency is required. Publish the root directory with GitHub Pages using the main branch and root folder.
