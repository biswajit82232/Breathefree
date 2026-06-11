# Breathe Free — Quit Smoking PWA

A science-backed, offline-capable Progressive Web App to help you quit smoking.

## Features
- 📱 Installable on Android & iOS (Add to Home Screen)
- ⏱ Real-time quit timer — days, hours, minutes, seconds
- 🫁 10 science-backed health milestones with live tracking
- 🔥 5-minute craving timer (based on neurological craving cycle)
- 🌬️ Guided 4-7-8 breathing exercise
- 💰 Money saved calculator (₹)
- 📓 Craving log — wins and slips tracked
- 🔌 Full offline support via Service Worker
- 💾 Data persists in localStorage across sessions

## Deploy to GitHub Pages

1. Fork or push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, root `/`
4. Your app will be live at `https://yourusername.github.io/breathe-free/`

> **Important:** Update `"start_url"` and `"scope"` in `manifest.json` if deploying to a subdirectory (e.g. `/breathe-free/`).

## File Structure

```
/
├── index.html        ← Main app (single file)
├── manifest.json     ← PWA manifest
├── sw.js             ← Service worker (offline + caching)
├── icons/
│   ├── icon-72.png
│   ├── icon-96.png
│   ├── icon-128.png
│   ├── icon-144.png
│   ├── icon-152.png
│   ├── icon-192.png  ← Used for Android home screen
│   ├── icon-384.png
│   └── icon-512.png  ← Used for splash screens
└── README.md
```

## Installing on Android
1. Open the site in Chrome
2. Tap the banner **"Install Breathe Free"** that appears after 5 seconds
3. Or tap Chrome menu → **Add to Home screen**

## Installing on iOS (Safari)
1. Open the site in Safari
2. Tap the **Share** button (box with arrow)
3. Tap **Add to Home Screen**
4. Tap **Add**

## GitHub Pages subdirectory fix

If your Pages URL is `https://user.github.io/repo-name/` (not root), update `manifest.json`:

```json
"start_url": "/repo-name/",
"scope": "/repo-name/"
```

And update `sw.js` cache paths to include the prefix.

---

Built with 💙 — every smoke-free hour counts.
