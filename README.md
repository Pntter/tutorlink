
# TutorLink (Static) — HTML/CSS/JS

A fully static prototype of TutorLink with **no backend** (great for quick demos or GitHub Pages).  
Includes:
- `index.html` (homepage)
- `notes.html` (chat-style notes sharing UI)
- `login.html` and `signup.html` (localStorage-based fake auth for demo)
- `/assets/css/styles.css` and `/assets/js/app.js`

## Run locally
Just open `index.html` in a browser, or serve the folder with a simple HTTP server:
```bash
# Python 3
python -m http.server 8000
# then open http://localhost:8000/index.html
```

## Deploy
- **GitHub Pages**: push this folder to a repo, enable Pages (root).  
- **Netlify / Vercel**: drag-drop the folder, or connect the repo.  
- **Any static host** works (since it's just HTML/CSS/JS).

> NOTE: Auth and data are **demo-only** using localStorage. For real users, add a backend (e.g., Supabase/Firebase) to handle accounts and file uploads securely.
