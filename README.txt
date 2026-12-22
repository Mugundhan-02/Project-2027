# Project 2027 (Android-friendly app)

This is an installable, mobile-first web app designed for Android Chrome. It stores your entries locally in the browser on your device.

## Install on Android
1. Extract this ZIP to a folder on your computer.
2. Host the folder on a secure HTTPS static host (for example, a private GitHub Pages site or another static hosting service). A service worker/PWA install requires HTTPS or localhost.
3. Open the hosted `index.html` URL in Chrome on your Android phone.
4. Open Chrome's menu (⋮) and choose **Install app** or **Add to Home screen**.
5. Launch Project 2027 from your home screen.

## Features
- Dashboard with daily calories, protein, study minutes and routine completion.
- Fitness tracker with your Push A, Pull A, Legs, Push B and Pull B exercise lists, sets, reps and weights.
- Nutrition log for food, calories and protein.
- Study session log for DSA, Python, SQL, OOP, Aptitude and Core CS.
- Daily college-day routine checklist and weekend structure.
- Weight history, workout history, JSON export/import and reset.

## Local data
Data is saved in `localStorage` in the browser on this device. It is not synced to an account or server. Use **Progress → Export backup** regularly. Clearing Chrome site data or uninstalling/clearing app data may erase records. Import your JSON backup to restore them.

## Notes
- Nutrition targets start at 2,300 kcal and 100 g protein; adjust these with your actual food labels and portions.
- Food logging is manual: enter calories and protein from labels or your best measured estimate.
- This package is the app source/PWA, not a signed APK. It can be installed on Android through Chrome after HTTPS hosting.
