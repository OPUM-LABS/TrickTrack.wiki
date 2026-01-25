**TrickTrack** is designed to respect your privacy and your free time. The **Scheduler** feature ensures that automatic tracking only runs when you are actually "on the clock," preventing the app from recording your weekend grocery runs or late-night outings.

## 🎯 Why use the Schedule?
* **Privacy:** Automatically ignores trips taken during your personal time.
* **Battery:** Prevents the system from monitoring your location or Bluetooth during nights and weekends.
* **Organization:** Keeps your trip log clean, so you don't have to manually delete personal trips later.

## ⚙️ How to Set Up

1.  Open **Settings**.
2.  Scroll to the **Tracking Settings** section.
3.  Toggle **Enable Schedule** to **ON**.
4.  Tap **Automatic Tracking Schedule** (the arrow row) to open the configuration dialog.

## 🛠️ Configuration Options

The Schedule dialog offers flexible ways to define your working hours:

### 1. "All Days" (Quick Setup)
Use the top row labeled **All Days** to set a standard shift for the entire week (e.g., 08:00 to 17:00).
* Changing this updates **every** day of the week instantly.

### 2. Custom Daily Schedule
You can fine-tune specific days individually.
* **Example:** Set Friday to end early (e.g., 12:00).
* **Example:** Uncheck **Sat** and **Sun** (blue button turns grey) to completely disable tracking on weekends.

### 3. Reset
If you make a mistake, tap **Reset Times** at the bottom left to return to the default 06:00 - 19:00 schedule.

## 🧠 Logic & Rules

**How does the Schedule affect tracking?**

| Trigger Type | Inside Schedule | Outside Schedule |
| :--- | :--- | :--- |
| **🚗 Automatic** | ✅ **Tracks** | ❌ **Ignored** (App sleeps) |
| **🚙 Bluetooth** | ✅ **Tracks** | ❌ **Ignored** (Connection ignored) |
| **🚗🚙 Both** | ✅ **Tracks, Bluetooth preferred** | ❌ **Ignored** (App sleeps) |
| **👆 Manual Start** | ✅ **Tracks** | ✅ **Tracks** (User overrides schedule) |

> **Note:** If you manually tap the **"Start"** button, TrickTrack assumes you know what you are doing and will record the trip regardless of what time it is. The schedule strictly controls the *automatic* background triggers.

---
[🏠 Back to Home](Home)