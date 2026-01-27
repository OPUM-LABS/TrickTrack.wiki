# **🚧 Work in progress... 🚧**


Your driving data is valuable. To ensure you never lose your history—even if you lose your phone—**TrickTrack** offers a powerful automated backup system.

Unlike the CSV/PDF export (which is primary for taxes), this creates a full **JSON system backup** that can restore your Trips AND Settings perfectly on a new device. The size is really small, as it contains just text.

# 🖐️ Manual Backup

1.  Open **Settings**.
2.  Scroll down to the **Backup & Restore** section.
3.  Tap on the **Backup** Button and save the file to a location of your choose.

# 🔄 Automatic Backup

## ⚙️ How to Set Up

1.  Open **Settings**.
2.  Scroll down to the **Backup & Restore** section.
3.  Toggle **Enable Automatic Backups** to **ON**.

## 📅 The Scheduler

You can customize how often the app secures your data. The backup runs silently in the background (usually when the device is charging or idle).

* **Daily:** Runs once every 24 hours.
* **Weekly:** Runs on a specific day of the week (e.g., every *Friday*).
* **Monthly:** Runs on a specific day of the month (e.g., the *1st* of every month).

> **Note:** The scheduler is "smart." If your phone is turned off on the scheduled day, it will try to run the backup as soon as possible the next time you turn the phone on.

## 📂 Backup Location (Custom Folder)

By default, backups are saved internally. However, for true safety, you should save them to a location that survives an app uninstall.

1.  Tap **Backup Location** in settings.
2.  The system file picker will open.
3.  **Create or Select a Folder:** Choose a folder on your phone (e.g., `Documents/TrickTrack`).
4.  **Grant Permission:** Tap "Use this Folder" and "Allow" to give TrickTrack permanent permission to write files there.

### ☁️ How to Sync to Cloud (Google Drive / Dropbox)
**TrickTrack** is an offline-first privacy app, so it does not have direct "Sign in with Google" buttons.

**To get Cloud Backups:**
1.  Install the Google Drive / Dropbox / OneDrive app on your phone.
2.  In TrickTrack, select a folder that is **already being synced** by that cloud app (or use a tool like *FolderSync* to watch your TrickTrack folder).
3.  TrickTrack writes the file locally -> Your Cloud App sees the new file -> Uploads it automatically.

# ↩️ How to Restore

1.  Install TrickTrack on your new device.
2.  Go to **Settings** > **Restore** Button.
3.  Select the latest `.json` file from your backup folder.
4.  The app will import your trips and settings.

> **⚠️ Important:** Restoring will add the trips to your current database. It tries to avoid duplicates, but we recommend restoring on a fresh installation for the cleanest results.

---
[🏠 Back to Home](Home)