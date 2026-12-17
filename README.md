# Ace · To-Do

A simple offline to-do list app that installs on your phone. No sign-in, no server and no database: tasks are saved on the device with the browser's `localStorage`.

**Live demo:** https://salinasalois.github.io/ace-todo/

## Features
- Create, view, edit and delete tasks (full CRUD)
- Filters for All, Active, Done and Overdue, plus search and a progress card
- Task fields: title, notes, category, priority, due date and reminder
- Swipe right to complete, swipe left to delete, with Undo
- Categories you can add, rename, recolor and delete
- Light and dark green themes
- Installable on a phone and works offline (Progressive Web App)

## Built with
- HTML, CSS and JavaScript (no frameworks)
- Web App Manifest and Service Worker for install and offline support
- `localStorage` for data

## Run it
Open `index.html` in a browser, or for full install and offline support serve the folder locally:
1. Open the folder in Visual Studio Code.
2. Install the **Live Server** extension.
3. Right-click `index.html` and choose **Open with Live Server**.

## Project structure
| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS and JavaScript) |
| `manifest.webmanifest` | App name, colors and icons for installing on a phone |
| `sw.js` | Service worker that caches the app so it opens offline |
| `icons/` | App icons |

## Data
Tasks are stored only in the browser on that device. Clearing site data, or using **Settings → Clear local data**, removes them.

## Author
Alois Salinas – BS Computer Engineering, Cebu Technological University
