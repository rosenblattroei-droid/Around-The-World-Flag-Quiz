# 🌍 World Flags Quiz — PWA

## Files
- `index.html` — The quiz app
- `admin.html` — Admin dashboard (track all users)
- `manifest.json` — PWA app manifest
- `sw.js` — Service worker (offline support)
- `icons/` — App icons (all sizes)

## How to Host (Free Options)

### Option 1: Netlify (Easiest — drag & drop)
1. Go to https://netlify.com and sign up free
2. Drag the entire `flags-quiz-pwa` folder onto the Netlify dashboard
3. Your app is live instantly at a URL like `https://your-app.netlify.app`
4. Users can open it on their phone and tap "Add to Home Screen"

### Option 2: GitHub Pages (Free)
1. Create a free account at https://github.com
2. Create a new repository
3. Upload all files
4. Go to Settings → Pages → Deploy from main branch
5. Your app is live at `https://yourusername.github.io/repo-name`

### Option 3: Vercel (Free)
1. Go to https://vercel.com
2. Connect your GitHub repo or drag & drop
3. Instant deployment

## How Users Install It (Android)
1. Open the hosted URL in **Chrome**
2. Tap the menu (⋮) → "Add to Home Screen"
3. The app installs with your icon — works like a real app!

## How Users Install It (iPhone/iPad)
1. Open the hosted URL in **Safari**
2. Tap the Share button → "Add to Home Screen"
3. Done!

## Admin Dashboard
Open `admin.html` in the **same browser** as the quiz to see all player progress.
Since data is stored in localStorage, the admin and quiz must be on the same domain.
