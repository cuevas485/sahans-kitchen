# 🍳 Sahan's Kitchen

A personal, single-file recipe organizer built to save, search, scale, and cook your favorite recipes from any browser.

**Live App:** [https://cuevas485.github.io/sahans-kitchen/](https://www.google.com/search?q=https%3A%2F%2Fcuevas485.github.io%2Fsahans-kitchen%2F)

## Features

- **Add & Edit Recipes:** Save dishes with a title, category (`Breakfast`, `Lunch`, `Dinner`, `Snack`, `Stock / Sauces`, `Dessert`), ingredients, and step-by-step instructions.
- **Smart Paste Importer:** Paste plain-text recipes from chats or notes and automatically sort the title, ingredients, and instructions into the form.
- **Instant Search & Filtering:** Filter by category pills or search in real time by recipe name or ingredient.
- **Serving-Size Multiplier:** Scale ingredient quantities (`0.5x`, `1x`, `2x`, `3x`) on any recipe card with automatic cooking-fraction formatting.
- **Local Saving & File Backups:** Automatically saves recipes in your browser's `localStorage`, with **Export Backup** (`.json`) and **Import File** (`.json` / `.txt`) support.

## How It's Built

Everything lives in a single self-contained `index.html` file—no build tools, backend server, or database required:

- **HTML5 & Vanilla JavaScript** for state management, recipe parsing, and ingredient scaling
- **Tailwind CSS** (CDN) for responsive layout and styling
- **Google Fonts** (`Fraunces` & `Inter`) for typography
- **Browser `localStorage`** for private, on-device persistence

## Running Locally

1. Download or clone this repository.
2. Open `index.html` in any modern web browser.
