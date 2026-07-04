# Going live — status

Repo: **https://github.com/sukuchen/juli-longevity-plan**
Live URL (once pushed): **https://sukuchen.github.io/juli-longevity-plan**

## 1. Images — done

All 11 exercise images are generated, darkened, and sitting in this folder's `images/` subfolder (`dark-female-*.png`), matching exactly what `index.html` points to. Nothing left to do here.

## 2. First push (do this from your machine, in this folder)

```
git init
git config user.name "Kai Workouts"
git config user.email "sukuchen@users.noreply.github.com"
git remote add origin https://github.com/sukuchen/juli-longevity-plan.git
git branch -M main
git add .
git commit -m "Initial commit - Juli's Longevity Plan v1.0"
git push -u origin main
```

## 3. Enable GitHub Pages

In the repo on GitHub: Settings → Pages → Source: branch `main`, folder `/`. Live within about 60 seconds of the first push.

## 4. Push updates later

Once set up, use `push.ps1` or double-click `Push to GitHub.bat` in this folder — both already point to the correct repo and URL.
