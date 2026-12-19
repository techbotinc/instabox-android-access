# InstaBox Android Access — Launcher Page

Nouman ke liye chhota sa static frontend: ek link, ek bara "Android Kholein"
button, aur 5 qadam ka tareeqa. Button InstaBox dashboard
(https://dashboard.instabox.sh/machines) kholta hai jahan Google login
(therealnomi1@gmail.com) ke baad machine **warm-fern-4644** ke Computer tab
me Android 14 ki screen milti hai.

**Zaroori:** Phone screen ka koi public direct link nahi hai — wo sirf
dashboard ke andar login ke baad milti hai. Is page me koi API key, secret
ya API call nahi hai, aur kabhi dalni bhi nahi (public page hai).

## Files
- `index.html` — pura page (koi external dependency nahi, inline CSS/SVG)

## Deploy — GitHub Pages (browser steps, parent agent ke liye)
1. GitHub par (techbotinc account) naya **public** repo banayein:
   `instabox-android-access` (README/gitignore initialize na karein).
2. Is folder ki `index.html` (aur ye `README.md`) web upload se `main`
   branch ke root par commit karein.
3. Repo **Settings → Pages → Build and deployment: Deploy from a branch →
   `main` / (root)** → Save.
4. 1–3 minute baad verify karein:
   `https://techbotinc.github.io/instabox-android-access/` 200 de aur
   "Android Kholein" button nazar aaye.

## Notes
- Machine 30 minute idle par pause ho jati hai; dashboard se Resume.
- Android me Play Store/Google services nahi; apps APK se install hoti hain.
- Machine ka naam badle to index.html me `warm-fern-4644` update kar dein.
