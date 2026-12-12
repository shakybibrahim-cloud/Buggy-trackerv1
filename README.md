# Buggy Tracker — Android app

A native Android app for the phone in each buggy. It reads GPS and sends it to your Buggy Tracker server over the internet (or Wi-Fi).
**It keeps tracking with the screen locked**: it runs as a foreground service with a "tracking" notification.

- Sends the position every 3 s while moving, and every 10 s when parked
- Big **IN OPERATION / NOT IN OPERATION** button that stays in sync with the dispatch map
- Sends speed, GPS accuracy, phone battery and driver name
- Works with `https://` (recommended) or `http://`. Can trust the server's built-in self-signed certificate after you confirm its fingerprint
- Android 7.0 or newer. No Google Play Services needed

---

## 1. Get the APK file

### Option A: GitHub builds it for you (no Android Studio needed)
1. Create a free account at github.com, then click **New repository** (set it to *Private*).
2. Click **uploading an existing file** and drag in everything from this folder, **including the hidden `.github` folder**.
   Tip: on Windows, upload the folder with GitHub Desktop, or turn on *View → Hidden items* so the `.github` folder shows up.
3. Open the **Actions** tab. The *Build APK* workflow starts by itself (or click **Run workflow**). It takes about 5 minutes.
4. Open the finished run. Under **Artifacts**, download **BuggyTracker-apk** and unzip it to get **BuggyTracker.apk**.

### Option B: Android Studio
1. Install Android Studio, then choose **File → Open** and pick this folder. Let it sync and download the SDK.
2. Choose **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
3. The APK is in `app/build/outputs/apk/`.

### Keep the same signing key (so updates install over the old app)
Without your own key, every GitHub build is signed with a random debug key. To install a newer build you would then have to uninstall the app first. To avoid that, create a key once:
```
keytool -genkeypair -v -keystore buggy.jks -alias buggy -keyalg RSA -keysize 2048 -validity 10000
```
Then add 4 repository secrets (**Settings → Secrets and variables → Actions**):
`KEYSTORE_BASE64` (output of `base64 -w0 buggy.jks`, or on Windows `certutil -encode`), `KEYSTORE_PASSWORD`, `KEY_ALIAS` (=`buggy`), `KEY_PASSWORD`.
Keep `buggy.jks` safe and backed up.

---

## 2. Install on each buggy phone
1. Copy `BuggyTracker.apk` to the phone (WhatsApp/Telegram it to yourself, a USB cable, or a download link).
2. Tap the file. When asked, allow **Install unknown apps** for that app (Files, Chrome or WhatsApp), then tap **Install**.
   If Play Protect warns about an unknown app, tap **More details → Install anyway**.
3. Open **Buggy Tracker**:
   - **Server address**: e.g. `https://buggy.yourresort.com` (see section 3), then tap **Connect & load buggies**.
     If it asks *Trust this server?*, the server is using its built-in certificate. Tap **Trust** only if it is your server.
   - Choose the **Buggy**, then enter the **Driver name** and **Buggy PIN**.
   - Tap **Start tracking** and allow location (**While using the app**, with **Precise** on).
   - When the battery screen opens, tap **Allow** so Android doesn't stop the app.
   - Tap **Allow location "All the time"** and choose **Allow all the time**.
4. A "Buggy 01 — tracking" notification stays visible. You can now lock the phone.

### Counting passengers (version 1.1)
Under the big **IN OPERATION** button there are big **−** and **+** buttons with the count between them, e.g. **3 / 6**:
- Press **+** for each guest who gets on and **−** for each guest who gets off.
- The number after the slash is the buggy's seats, set by the admin in the dashboard (Settings → Buggies). **+** stops working when the buggy is full and the count turns red.
- The buttons work only while the buggy is *In operation*. Setting it *Not in operation* resets the count to 0.
- The notification also shows the count, e.g. "In operation · 3/6 passengers".

### Extra settings for Samsung, Xiaomi, Oppo, Vivo and Huawei phones
These brands stop background apps aggressively:
- **Samsung**: Settings → Battery → Background usage limits → **Never sleeping apps** → add Buggy Tracker.
- **Xiaomi / Redmi**: App info → Battery saver → **No restrictions**; also App info → **Autostart** on.
- **Oppo / Realme / Vivo**: App info → Battery → **Allow background activity**.
- **Huawei**: Battery → App launch → Buggy Tracker → **Manage manually** with all switches on.

Keep the phone on a charger in the buggy. GPS uses about 5–8% battery per hour.

---

## 3. Make the server reachable over the internet
The phones need to reach the server from anywhere, including on mobile data. Pick one option.

**Option 1: Cloudflare Tunnel (recommended, free).** You get a real HTTPS certificate, no router port forwarding, and the server stays hidden.
1. Add your domain to a free Cloudflare account.
2. On the server, install `cloudflared` and log in: `cloudflared tunnel login`.
3. `cloudflared tunnel create buggy`
4. `cloudflared tunnel route dns buggy buggy.yourresort.com`
5. Start the Buggy Tracker server with plain HTTP: `set HTTPS=off` (Windows) / `HTTPS=off` (Linux), then `node server.js`.
6. `cloudflared tunnel run --url http://localhost:3000 buggy` (or install it as a service: `cloudflared service install`).
7. In the app, enter `https://buggy.yourresort.com`.

**Option 2: Port forwarding.** On the resort firewall, forward a public port (e.g. TCP 3443) to the server's port 3443. In the app, enter `https://PUBLIC-IP:3443` and tap **Trust** when asked.
This exposes the server directly to the internet. Change the admin PIN and use strong buggy PINs.

**Wi-Fi only**: enter `https://SERVER-LAN-IP:3443` and tap **Trust**.

---

## Server endpoints used by the app
`POST /api/driver/auth`, `/api/driver/pos`, `/api/driver/status`, `/api/driver/pax` (`{delta: 1 | -1}`, since 1.1), `/api/driver/stop`. Each sends JSON `{id, pin, driver, ...}`. Replies from `auth`, `pos` and `pax` include `pax` (on board) and `capacity` (seats).
`GET /api/state` loads the buggy list.
