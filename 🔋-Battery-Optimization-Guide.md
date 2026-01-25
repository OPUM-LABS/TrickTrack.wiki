Modern Android versions (Android 10+) are very aggressive about saving battery. By default, they will "kill" apps that run in the background for too long, which causes **gaps in your tracking** or tracking that stops completely when you lock your screen.

To ensure **TrickTrack** records your entire trip, you must manually exclude it from these optimizations.

## 🤖 The "Universal" Fix (Stock Android/Pixel)

1.  Long-press the **TrickTrack** app icon on your home screen.
2.  Tap the **(i) Info** button (App Info).
3.  Scroll down to **App Battery Usage** (or just "Battery").
4.  Change the setting from "Optimized" to **Unrestricted** (or "Don't Optimize").

*Note: This tells Android, "I know what I'm doing, let this app use GPS as long as it needs."*

## 📱 Manufacturer Specifics

Some phone manufacturers add their own "battery savers" on top of standard Android. If the steps above don't work, check your specific brand below:

### Samsung (OneUI)
1.  Go to **Settings > Battery and device care > Battery**.
2.  Tap **Background usage limits**.
3.  Add **TrickTrack** to **Never sleeping apps**.

### Xiaomi / Redmi / POCO
1.  Go to **Security App > Manage Apps > TrickTrack**.
2.  Set **Battery Saver** to **No Restrictions**.
3.  **Crucial:** Open "App Permissions" and enable "Autostart".

### OnePlus / OxygenOS
1.  Go to **Settings > Battery > Advanced Optimization**.
2.  Disable "Deep Optimization" (or add TrickTrack to the exception list).

> **Still having issues?**
> Visit [dontkillmyapp.com](https://dontkillmyapp.com) and find your specific device model for detailed instructions.

---
[🏠 Back to Home](Home)