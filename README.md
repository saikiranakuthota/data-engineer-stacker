# 🧱 Data Engineer Stacker

> A gamified, multiplayer learning platform for Data Engineering — built as a single-file web app.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://saikiranakuthota.github.io/data-engineer-stacker)
[![HTML](https://img.shields.io/badge/Built%20With-HTML%2FJS-orange?style=for-the-badge&logo=html5)]()
[![Firebase](https://img.shields.io/badge/Realtime%20Sync-Firebase-yellow?style=for-the-badge&logo=firebase)]()
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)]()

![Data Engineer Stacker dashboard: coins, progress and weekly streak](screenshot.png)


---

## 🚀 What Is This?

**Data Engineer Stacker** is a self-contained, browser-based learning game for aspiring and working Data Engineers. It covers everything from SQL and Python to AWS, Spark, Airflow, and system design — with a competitive multiplayer twist.

No backend required. No install needed. Just open `index.html` and start learning.

---

## ✨ Features

| Feature | Description |
|---|---|
| 📚 **Structured Curriculum** | Topics organized by domain: SQL, Python, Cloud (AWS), Spark, Airflow, Data Modeling, and more |
| 🧠 **Quizzes & Coding Challenges** | Interactive questions with instant feedback and explanations |
| 🏆 **Coins & Leaderboard** | Earn coins for completing topics, quizzes, and code challenges |
| 🔥 **Daily Streak Tracker** | Visual streak calendar to build consistent study habits |
| 👥 **Multiplayer Rooms** | Create or join a room to compete with friends in real time |
| 🔴 **Firebase Live Sync** | Real-time progress sync and head-to-head score comparison |
| 🌙 **Dark / Light Mode** | Fully themed UI with persistent preference |
| 💾 **Offline Support** | Works without Firebase — progress saved locally via `localStorage` |
| 🤖 **AI Hints** | Optional Anthropic API integration for contextual learning hints |

---

## 🗂️ Project Structure

```
data-engineer-stacker/
├── index.html        # Entire app — self-contained single file
└── README.md
```

> The entire application — HTML, CSS, and JavaScript — lives in one file. No build step, no dependencies to install.

---

## 🏁 Getting Started

### Option 1: Open Locally
```bash
git clone https://github.com/saikiranakuthota/data-engineer-stacker.git
cd data-engineer-stacker
open index.html   # or double-click it
```

### Option 2: Host on GitHub Pages
1. Go to your repo → **Settings** → **Pages**
2. Set source to `main` branch, `/ (root)`
3. Save — your app will be live at:
   `https://saikiranakuthota.github.io/data-engineer-stacker`

---

## 🔥 Firebase Setup (Optional — for Multiplayer)

To enable real-time multiplayer rooms and live score sync:

1. Create a free project at [firebase.google.com](https://firebase.google.com)
2. Enable **Realtime Database**
3. Copy your Database URL, API Key, and Project ID
4. On first launch, enter these in the Firebase setup screen

> You can skip Firebase entirely to play in single-player / offline mode.

---

## 🤖 AI Hints Setup (Optional)

> **API key notice:** if you entered an Anthropic API key in this app before Dec 29, 2026, revoke it in your [Anthropic Console](https://console.anthropic.com/) and create a new one. Earlier versions routed keys through third-party proxies.

To enable AI-powered hints during challenges:

1. Get an API key from [console.anthropic.com](https://console.anthropic.com)
2. Enter it in the Firebase setup screen (stored locally in your browser only)

---

## 🛠️ Tech Stack

- **Vanilla HTML/CSS/JS** — zero frameworks, zero build tools
- **Firebase Realtime Database** — multiplayer sync
- **Anthropic Claude API** — optional AI hints
- **Google Fonts** — Outfit, JetBrains Mono, Fraunces
- **localStorage** — offline progress persistence

---

## 📬 Author

Built by [Sai Kiran Akuthota](https://github.com/saikiranakuthota)  
AI/ML & Data Engineer | Atlanta, GA

---

## 📄 License

MIT — free to use, fork, and extend.
