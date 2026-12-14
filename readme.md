# 🍳 Sahan's Kitchen

A personal, single-file recipe organizer built to save, search, scale, and cook your favorite recipes from any browser.

**Live App:** [https://cuevas485.github.io/sahans-kitchen/](https://www.google.com/search?q=https%3A%2F%2Fcuevas485.github.io%2Fsahans-kitchen%2F)

## Features

- **Add, Edit & Safely Remove Recipes:** Save dishes with a title, category (`Mains`, `Sides`, `Snack`, `Stock / Sauces`, `Seasonings / Marinades`, `Dessert`), ingredients, and step-by-step instructions, with two-tap delete confirmation to prevent accidental removal.
- **Smart Paste Importer:** Paste plain-text recipes from chats or notes and sort the title, ingredients, and spaced-out steps directly into the form.
- **Cooking Checklists:** Tap any ingredient or instruction step on an open recipe card to cross it off while you cook.
- **Serving-Size Multiplier:** Scale ingredient quantities (`0.5x`, `1x`, `2x`, `3x`) with support for whole numbers, decimals, ASCII fractions (`1/4`), and Unicode fractions (`¼`, `½`, `¾`, etc.).
- **Instant Search & Filtering:** Filter by category pills or search in real time by recipe name or ingredient.
- **Local Saving & File Backups:** Automatically saves recipes in browser `localStorage`, exports dated `.json` backups (`sahans-kitchen-YYYY-MM-DD.json`), imports `.json` backups (skipping duplicates) or `.txt` recipe files, and includes a built-in **Info** tab with Android and iOS cleanup instructions.

## How It's Built

Everything lives in a single self-contained `index.html` file—no build tools, backend server, or database required:

- **HTML5 & Vanilla JavaScript** for state management, recipe parsing, and ingredient scaling
- **Tailwind CSS** (CDN) for responsive layout and styling
- **Google Fonts** (`Fraunces` & `Inter`) for typography
- **Browser `localStorage`** for private, on-device persistence

## Running Locally

1. Download or clone this repository.
2. Open `index.html` in any modern web browser.
