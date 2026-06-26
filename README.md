# ReSynca — Adaptive AI Task Scheduler

![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Version](https://img.shields.io/badge/Version-2.0-blue.svg)

**The calendar that fixes itself.**  
ReSynca automatically detects missed tasks and intelligently reschedules them based on your personal productivity patterns.

---

## ✨ Features

- **Smart Calendar** — FullCalendar with drag & drop, recurring tasks, and visual status indicators
- **Self-Healing Tasks** — Automatically detects missed Flexible tasks and reschedules them
- **AI-Powered Rescheduling** — Uses machine learning (Logistic Regression) to suggest optimal times based on your historical completion patterns
- **Real-time Status Updates** — Mark tasks as completed/missed with one click
- **Beautiful UI** — Modern glassmorphism design with light/dark mode and dynamic wallpapers
- **Background Automation** — Runs every 5 minutes to detect and handle missed tasks
- **Transparent AI Decisions** — View detailed logs showing why the AI chose specific reschedule times

---

## 🛠️ Tech Stack

**Frontend**
- HTML5, CSS3 (Glassmorphism)
- Vanilla JavaScript + FullCalendar.js

**Backend**
- PHP 8
- Microsoft SQL Server
- SQLSRV Driver

**AI / Intelligence**
- Python 3 + scikit-learn (Logistic Regression)
- Pattern analysis based on time-of-day and weekday/weekend behavior

**Automation**
- Windows Task Scheduler (PowerShell)

---

## 🚀 Quick Start

### Prerequisites
- XAMPP / WAMP / Local PHP server
- Microsoft SQL Server (Express is fine)
- Python 3.8+
- SQLSRV PHP extension

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/resynca.git
   cd resynca
