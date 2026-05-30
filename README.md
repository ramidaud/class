# Class — School Projects

GitHub Pages site for school coursework. Each project lives in its own subfolder.

```
class/
├── index.html                  ← landing page (links to every project)
└── the-earth-remembers/        ← Greenpeace MENA campaign deck
    ├── index.html
    ├── deck-stage.js
    └── assets/
```

## Put it online with GitHub Pages

1. **Make a repo.** On GitHub, create a new repository (e.g. `class`). Keep it public so Pages is free.
2. **Upload these files.** Drag the *contents* of this `class/` folder into the repo (so `index.html` sits at the repo root), or push from your machine:
   ```
   git init
   git add .
   git commit -m "Add class projects"
   git branch -M main
   git remote add origin https://github.com/ramidaud/class.git
   git push -u origin main
   ```
3. **Turn on Pages.** Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → Save.
4. **Visit your site** (live in ~1 min):
   - Landing page: `https://ramidaud.github.io/class/`
   - The deck: `https://ramidaud.github.io/class/the-earth-remembers/`

## Adding the next project

Drop a new folder next to `the-earth-remembers/` (e.g. `class/my-next-project/index.html`), then add a `<li>` link to it in `class/index.html`. Commit and push — Pages redeploys automatically.

## Notes
- Paths are all relative, so it works at any repo path.
- The reel video (`post3-reel.mp4`, ~18 MB) is committed directly — fine for Pages, which allows files up to 100 MB.
