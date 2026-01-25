Welcome to the help center for **TrickTrack**. Since this app runs in the background to record your trips, modern Android systems might sometimes try to stop it to save battery. Here is how to ensure smooth operation.

## 🛑 Tracking stops when I turn off the screen
**The Issue:**
You start a trip, lock your phone, and when you arrive, you notice the tracking stopped minutes after you started driving.

**The Fix (Battery Optimization):**
Android puts "unused" apps to sleep to save battery. You must exclude TrickTrack from these optimizations.

1.  Open **Settings** on your phone.
2.  Go to **Apps** -> **TrickTrack**.
3.  Select **Battery**.
4.  Choose **Unrestricted** (or "Don't Optimize").

> **Samsung/Xiaomi/OnePlus Users:** Your phones are very aggressive at killing background apps. Please visit [dontkillmyapp.com](https://dontkillmyapp.com) to see specific settings for your device manufacturer.

---

## 🚙 Automatic Bluetooth Start isn't working
**The Issue:**
You have enabled "Start on Bluetooth Connection", but the app doesn't start recording when you get in the car.

**Troubleshooting Steps:**
1.  **Check Permissions:** Ensure you have granted "Nearby Devices" permissions in Android Settings.
2.  **Select the Device:** Go to TrickTrack Settings -> *Start on Bluetooth Connection* -> **Select Device**. Make sure your car is actually checked in the list.
3.  **Connection vs. Pairing:** The app starts when the phone *connects* to the car (e.g., audio starts playing). Merely being "paired" but not active is not enough.

---

## 📍 GPS Accuracy / Missing Segments
**The Issue:**
The recorded path looks jagged or jumps in straight lines.

**Explanation:**
TrickTrack relies on your phone's GPS.
* **Tunnels/Garages:** If you lose signal, the app will draw a straight line between where it lost you and where it found you again.
* **Power Saving Mode:** If your phone is in "Low Power Mode", GPS updates are less frequent.
* **Location Permissions:** Ensure the app has **"Allow all the time"** (Background Location) permission, not just "While using the app".

---

## ❓ Frequently Asked Questions

### ☁️ Where is my data stored?
**On your phone.**
TrickTrack is an offline-first app. We do not have a cloud server.
* **Pros:** Your privacy is 100% protected.
* **Cons:** If you uninstall the app without exporting your data, **your trips are lost**.

### 💾 How do I backup my data?
Currently, the best way to backup is to use the **Export** feature.
1.  Go to the main menu.
2.  Select **Export to CSV**.
3.  Save the file to your Google Drive or email it to yourself.
*Note: I am working on a dedicated Backup/Restore feature for future updates.*

### ✏️ Can I edit a trip after saving it?
Yes. Go to the **Trips (History)** page, tap on any trip, and you can edit the addresses, type (Business/Personal), or add notes.

### 🚗 Does it detect when I stop driving?
Yes. The app uses a "Stillness Timer".
* If you stop moving (e.g., at a traffic light), the timer pauses.
* If you remain still for the duration set in settings (default: 4 minutes), the trip automatically ends.