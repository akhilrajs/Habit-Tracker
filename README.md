# 🎯 Circular Habit Tracker

> *"We are what we repeatedly do. Excellence, then, is not an act, but a habit."* — **Will Durant**

A sleek, mobile-first **Circular Habit Tracker** packaged in a single HTML file. Every habit forms a concentric ring divided into clickable day segments inside an interactive SVG wheel—complete with dark/light mode, live completion percentages, month/year switching, and JSON backup support.

---

## ✨ Key Features

* **⭕ Interactive Concentric Ring Wheel:** Tap any day segment in a habit ring to toggle completion with a smooth pop animation and live status pill.
* **📊 Real-Time Accomplishment Stats:** Track overall completion percentage, total completed squares across all habits, and individual habit progress bars for the active month.
* **🎨 Custom Habits & Ring Colors:** Add habits (up to 32 characters), pick from **8 curated ring colors** (`Sky`, `Emerald`, `Indigo`, `Amber`, `Rose`, `Violet`, `Teal`, `Slate`), reorder rings from outer to inner, or remove habits.
* **🗓️ Effortless Month & Year Switching:** Step forward/backward month-by-month on the tracker or browse a full **12-month grid** by year.
* **👋 Personal Greeting & Splash Screen:** Includes a splash screen with rotating quotes, a first-launch name prompt, time-based greetings, and an **Edit Name** option.
* **🌙 Adaptive Dark & Light Mode:** Smoothly transitions between light canvas (`#f3f5f7`) and dark slate (`#0f172a`) themes.
* **💾 Local Auto-Save & JSON Backup:** Automatically persists changes in `localStorage`, supports linking a local file when the browser File System Access API is available, and lets you export/import `habit-tracker-data.json`.

---

## 📁 Project Layout

```text
circular-habit-tracker/
└── index.html   # All markup, Tailwind & custom CSS, SVG circle engine, and JS state logic
