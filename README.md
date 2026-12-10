# Circular Habit Tracker

A single-file, mobile-first **Circular Habit Tracker** built with HTML, Tailwind CSS, and vanilla JavaScript. Each habit is rendered as a concentric ring divided into day segments inside an interactive SVG circle, with instant local persistence, dark mode, month/year navigation, and JSON backup/restore.

## Features

- **Interactive Circular SVG Tracker:** Tap any day segment in a habit's concentric ring to toggle completion with a pop animation and live status badge.
- **Accomplishment Breakdown:** Displays overall completion percentage, total completed squares out of all habit-day cells, and individual habit progress bars for the selected month.
- **Habit Management:** Add new habits (up to 32 characters), choose from 8 ring colors, reorder outer-to-inner rings, or delete habits.
- **Month & Year Navigation:** Step through months on the main tracker view or jump across a 12-month grid for any year.
- **Personalization & Themes:** First-launch name prompt with time-based greetings, splash screen with rotating quotes, and a toggleable dark/light theme.
- **Local Persistence & JSON Backup:** Automatically saves state to `localStorage`, supports linking a local file via the File System Access API when available, and allows exporting/importing `habit-tracker-data.json`.

## Project Structure

- `index.html` — Complete application markup, styles, SVG renderer, state management, and UI logic in a single file.

## Getting Started

1. Save the HTML code as `index.html` in your project or repository root.
2. Open `index.html` in any modern web browser (desktop or mobile Safari/Chrome), or host it via **GitHub Pages**.
3. Enter your name on first launch (optional to update later via **Edit Name**) and tap segments on the circle to start tracking.

## Data & Storage

- All habit definitions, completion records, user preferences, and theme settings are stored under the `circular_habit_tracker_v1` key in browser `localStorage`.
- Use the top-right storage/sync button to export a `.json` backup file or import a previously saved `.json` file.
