# 🌸 AuraTrack — Vue.js Menstrual & Ovulation Tracker

---

## 📝 Product Overview & SEO Description

**AuraTrack** is a privacy-first, progressive **Vue.js menstrual cycle and ovulation tracker** built for fast, secure, and intuitive reproductive health monitoring. Designed as a lightweight Single-Page Application (SPA) powered by **Vue 3** and **Vite**, AuraTrack empowers users to track periods, forecast fertile windows, predict ovulation dates, and record daily symptoms without sacrificing personal privacy.

By operating directly in the browser with **zero cloud dependency**, AuraTrack delivers instant, reactive health analytics wrapped in a clean, glassmorphic interface.

---

## 🚨 Problems Resolved

Traditional period tracking applications present significant privacy, speed, and usability drawbacks. AuraTrack addresses three major challenges:

### 1. Third-Party Data Selling & Privacy Risks
* **The Problem:** Commercial health apps frequently harvest and sell sensitive reproductive data—such as period dates, pregnancy attempts, and symptoms—to third-party advertisers and data brokers.
* **The Solution:** AuraTrack runs on a **zero-telemetry, local-first architecture**. All cycle histories stay saved in your browser's local storage (`localStorage`), guaranteeing 100% data ownership and complete anonymity.

### 2. Bloated Interfaces & Mandatory Registration
* **The Problem:** Most period-tracking software forces users to create accounts, submit personal emails, view intrusive ads, or navigate cluttered menus.
* **The Solution:** AuraTrack offers instant access. Users can start tracking immediately in **Guest / Local Mode** with zero ad clutter or sign-up friction.

### 3. Slow Page Reloads & Unresponsive Design
* **The Problem:** Web-based health calculators often rely on traditional multi-page refreshes, making multi-symptom logging slow and tedious.
* **The Solution:** Driven by Vue’s reactive state engine, AuraTrack updates cycle counters, phase badges, and symptom logs instantly across the **Home**, **Features**, and **Login** screens without reloading the page.

---

## ⚙️ How It Works

AuraTrack combines modern web techniques with cycle calculation algorithms to process your data safely and efficiently.

```text
[ User Input: Last Period Date & Cycle Length ]
                      │
                      ▼
   [ Vue 3 Reactive State Engine (Pinia) ]
                      │
     ┌────────────────┴────────────────┐
     ▼                                 ▼
[ Cycle Phase Engine ]        [ Local Privacy Vault ]
 • Menstrual Phase             • Browser localStorage
 • Follicular Phase            • Encrypted JSON Export
 • Fertile Window              • Zero External Servers
 • Luteal Phase
     │
     ▼
[ Real-Time UI Updates ] ──► Home (Dashboard) | Features (Analytics)