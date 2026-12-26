<p align="center">
  <img src="assets/habit-tracker-banner.svg" alt="Habit Tracker App — Build Daily &amp; Weekly Streaks" width="100%" />
</p>

<p align="center">
  <strong>A clean, lightweight habit tracker for building daily and weekly consistency.</strong><br/>
  Track streaks, schedule reminders, and keep your habits saved right in the browser with zero setup.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-Nunito%20UI-3867D6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-ES6%20Modules-F7DF1E?style=flat-square&logo=javascript&logoColor=0F172A" alt="ES6 Modules" />
  <img src="https://img.shields.io/badge/Storage-localStorage-2ECC71?style=flat-square" alt="localStorage" />
</p>

---

## ✨ Features

- **🎯 Daily & Weekly Goals** — create custom habits with flexible `daily` or `weekly` target quantities.
- **🔥 Automatic Streak Tracking** — check off completed habits and watch your streaks grow.
- **⏰ Today's Reminders** — schedule reminders for your habits and see them listed in one place.
- **🌅 Automatic New-Day Check** — handles day rollover automatically on load.
- **💾 Persistent Local Storage** — all habits, progress, and reminders stay saved in your browser via `localStorage`.
- **🗑️ Easy Habit Management** — clean check-off and confirmation-guarded removal actions.

---

## 🚀 Quick Start

```bash
git clone https://github.com/Parvathy333/habit-tracker-app.git
cd habit-tracker-app
```

Because `script.js` uses **ES6 modules**, serve the folder with a quick local server:

```bash
python -m http.server 5500
```

Then open **`http://localhost:5500`** in your browser.

---

## 📁 Project Structure

```text
habit-tracker-app/
├── assets/
│   └── habit-tracker-banner.svg   # Custom vector hero banner
├── index.html                     # Main UI layout & Today's Reminders section
├── style.css                      # Clean cobalt (#3867d6) & emerald (#2ecc71) styling
├── script.js                      # App state, localStorage persistence & UI wiring
├── habitFunctions.js              # Habit creation, rendering, streaks & reminders
└── README.md
```

---

<p align="center">
  Built by <a href="https://github.com/Parvathy333">Parvathy333</a> · Keep your streaks alive
</p>
