# HabitFlow

> A minimalist, high-contrast, interactive Habit Tracker & Heatmap Dashboard built with React, Tailwind CSS, Web Audio API, and Canvas Confetti.

![HabitFlow](https://img.shields.io/badge/UI-Monochrome%20Noir-black?style=for-the-badge)
![React](https://img.shields.io/badge/React-18-white?style=for-the-badge&logo=react&logoColor=black)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-3.4-black?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Storage](https://img.shields.io/badge/Storage-LocalFirst-zinc?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-white?style=for-the-badge)

---

## ✨ Features

### 1. 📋 Habit Management
- **Full CRUD Support**: Add, edit, archive, and delete habits with custom titles, categories, frequencies, icons, and shade accents.
- **Smart Categorization**: Group habits into Health, Mind, Work, Creative, or custom categories.
- **Flexible Frequencies**: Daily, Weekdays, Weekends, 3x/Week, or Custom targets.
- **Archival System**: Safely archive habits without losing your historical streak records.

### 2. ⚡ Tactile Check-ins & Audiovisual Feedback
- **Tactile Check Circles**: High-contrast interaction—clicking fills the ring solid white with a crisp black checkmark.
- **Web Audio Synthesized Chimes**: Native multi-oscillator chime chords upon habit check-off, milestone fanfares, and level-up melodies.
- **Monochrome Particle Explosions**: Elegant metallic silver, graphite, and white confetti bursts using Canvas Confetti.
- **Active Streak Tracking**: Real-time streak counters with animated flame icons and best streak records.
- **Streak Freeze Tokens**: Built-in freeze token system to preserve active streaks during rest days or travel.

### 3. 🗓️ Dynamic GitHub-Style Heatmap
- **Annual Calendar Grid**: Visualizes consistency across all 365 days of the year.
- **Configurable Auto-Fill Threshold**: Set custom completion criteria (e.g. *Auto-fill day when 70% or 4 habits are completed*).
- **Interactive Day Hover Cards**: Hover over any date to inspect exactly which habits were completed and their timestamps.
- **Daily Reflection Notes**: Click any day cell to add personal reflection notes and daily summaries.

### 4. 🎮 Gamification & Analytics
- **XP Progression & Leveling**: Earn +10 XP per completion and unlock higher levels with animated shimmer progress bars.
- **Unlockable Heatmap Themes**:
  - `Monochrome Noir` (Default)
  - `Classic Green` (GitHub aesthetic)
  - `Vaporwave`
  - `Cyberpunk Neon`
  - `Fire Ember`
- **Analytics Dashboard**: 7-week completion consistency bar chart, habit leaderboard, and overview metrics.

### 5. ⏱️ Focus Timer (Pomodoro Modal)
- Built-in countdown timer for time-based habits (5m, 15m, 25m, 45m, 60m presets).
- Circular SVG progress ring with start/pause/reset controls.
- Automatically marks habit complete upon timer completion.

### 6. 🔒 100% Local-First & Private
- **Zero Server Dependencies**: All data persists in your browser's `localStorage`.
- **Complete Portability**: One-click JSON export and import for instant offline backups.
- **Midnight Auto-Reset**: Daily check-in states cleanly reset at midnight while preserving all analytics.

---

## 🚀 Quick Start

HabitFlow is completely self-contained in a single file with zero build tools or dependencies required.

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/habitflow.git
   cd habitflow
   ```
2. Open `index.html` in any modern web browser:
   - **Windows**: Double-click `index.html` or run `start index.html`
   - **macOS**: `open index.html`
   - **Linux**: `xdg-open index.html`

---

## 🛠️ Tech Stack

- **Framework**: React 18 (UMD CDN)
- **Styling**: Tailwind CSS (Play CDN) with custom monochrome dark theme
- **Icons**: Custom lightweight inline SVG icons
- **Sound**: Web Audio API (Synthesized oscillators)
- **Confetti**: Canvas Confetti
- **Transpiler**: Babel Standalone

---

## 📄 License

MIT License &copy; 2026. Free to use and modify.
