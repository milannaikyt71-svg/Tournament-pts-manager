# 📱 FreeFire Tournament Hub — PWA

A fully offline-capable Progressive Web App for managing Free Fire tournaments.

---

## 🚀 How to Install on Your Phone

### Option 1: Host on GitHub Pages (FREE, recommended)

1. Create a free account at **github.com**
2. Create a new repository (e.g. `ff-tournament-hub`) — make it **Public**
3. Upload all these files to the repository:
   - `index.html`
   - `sw.js`
   - `manifest.json`
   - `icon-192.png`
   - `icon-512.png`
4. Go to **Settings → Pages → Source → Deploy from branch → main / root**
5. Your app will be live at: `https://YOUR-USERNAME.github.io/ff-tournament-hub`
6. Open that URL on your phone browser

### Option 2: Host on Netlify (drag & drop, FREE)

1. Go to **app.netlify.com**
2. Sign up free, then drag the entire folder onto the Netlify dashboard
3. Get your live URL instantly
4. Open on your phone

---

## 📲 Add to Home Screen

### Android (Chrome):
- Open the app URL in Chrome
- Tap the **⋮ menu → "Add to Home screen"**
- Tap **Add** — it installs like a real app!
- OR tap the **INSTALL** banner inside the app

### iPhone (Safari):
- Open the URL in **Safari** (not Chrome — must be Safari)
- Tap the **Share button** (box with arrow)
- Scroll down and tap **"Add to Home Screen"**
- Tap **Add**

---

## ✅ Features

- 🏆 Create unlimited tournaments (2–16 teams)
- ⚔️ Enter match results with placement + kill tracking
- 📊 Auto-calculated points (rank + kill points)
- 👑 Match MVP + Top 3 Eliminators
- 📈 Overall standings across all matches
- 📜 Full tournament history with search & filter
- 💾 Export data as CSV
- 📴 **Works fully offline** after first load
- 💿 **Data stored on your device** via IndexedDB (never deleted unless you clear browser data)

---

## 💾 Data Storage

All data is saved directly to your phone using **IndexedDB** — a built-in browser database. Your data:
- ✅ Persists across app restarts
- ✅ Works offline
- ✅ Never sent to any server
- ⚠️ Tied to the browser — clearing browser data will erase it (use CSV export to backup)
