# FalconRide X — PWA App Package
**Owned by RAYA GLOBAL VENTURES INC**
© 2026 FalconRide X. All rights reserved.

---

## 📱 What's Included

This package contains everything needed to deploy FalconRide X as a mobile app:

```
falconridex-app/
├── index.html              ← Main app (all-in-one PWA)
├── manifest.json           ← PWA manifest (icons, name, theme)
├── sw.js                   ← Service Worker (offline + caching)
├── offline.html            ← Offline fallback page
├── icons/
│   ├── icon-72x72.png
│   ├── icon-96x96.png
│   ├── icon-128x128.png
│   ├── icon-144x144.png
│   ├── icon-152x152.png
│   ├── icon-192x192.png     ← Used by Android
│   ├── icon-384x384.png
│   ├── icon-512x512.png     ← Used by PWA install
│   ├── icon-maskable-512x512.png  ← Adaptive icon
│   ├── splash-640x1136.png
│   ├── splash-750x1334.png
│   ├── splash-1080x1920.png
│   └── splash-1125x2436.png
└── README.md
```

---

## 🚀 Option 1: Install as PWA (Easiest — No APK Needed)

### Android (Chrome):
1. Host these files on any web server (Netlify, Vercel, GitHub Pages)
2. Open the URL in **Chrome on Android**
3. Tap the **"INSTALL"** banner that appears at the bottom
4. OR tap Chrome menu → **"Add to Home Screen"**
5. App icon appears on home screen — works like a native app!

### iOS (Safari):
1. Open the URL in **Safari**
2. Tap the **Share** button → **"Add to Home Screen"**
3. Tap **Add**

---

## 🤖 Option 2: Build a Real APK (Free)

### Method A — PWABuilder.com (Recommended, Free)
1. Host the app at a public URL (e.g. Netlify free tier)
2. Go to **https://www.pwabuilder.com**
3. Enter your URL → click **Start**
4. Click **Android** → **Generate Package**
5. Download the `.apk` file — ready to install!

### Method B — Capacitor (Developer)
```bash
npm install -g @capacitor/cli
npm init
npm install @capacitor/android
npx cap init "FalconRide X" "com.rayaglobal.falconridex"
npx cap add android
# Copy app files to www/ folder
npx cap copy
npx cap open android
# Build APK in Android Studio
```

### Method C — Bubblewrap (Google TWA)
```bash
npm install -g @bubblewrap/cli
bubblewrap init --manifest https://your-url/manifest.json
bubblewrap build
```

---

## 🔑 App Details

| Field | Value |
|-------|-------|
| App Name | FalconRide X |
| Package ID | com.rayaglobal.falconridex |
| Company | RAYA GLOBAL VENTURES INC |
| Version | 1.0.0 |
| Theme Color | #f0d000 (Gold) |
| BG Color | #060a06 (Black) |
| Blockchain | SidraChain |
| Token | RIDEX |

---

## 🌐 Hosting (Free Options)

| Platform | Steps |
|----------|-------|
| **Netlify** | Drag & drop folder at netlify.com/drop |
| **Vercel** | `npx vercel` in folder |
| **GitHub Pages** | Push to repo → enable Pages |
| **Firebase** | `firebase deploy` |

---

## 📞 Support
**RAYA GLOBAL VENTURES INC**
Powered by SidraChain Blockchain
