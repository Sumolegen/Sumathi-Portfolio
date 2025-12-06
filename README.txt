SUMATHI K — Portfolio Site
=========================

What is included:
- index.html
- styles.css
- script.js
- photo.jpg (profile picture)
- resume.pdf (copied from your uploaded PDF)

How to use locally:
1. Download and unzip the provided zip file.
2. Open the folder and double-click index.html to view the portfolio in your browser.
   - Or serve it via a local server (recommended) with Python:
     - `python3 -m http.server 8000` then open http://localhost:8000

Deploy to Netlify (recommended for fast deploy):
1. Create a Netlify account (if needed) and a new site from 'Deploy manually' or 'Import from Git'.
2. If you prefer manual deploy:
   - Drag & drop the contents of the unzipped folder to Netlify's "Deploy site" area.
3. If you prefer Git:
   - Push the folder to a GitHub repo and point Netlify to that repo.

How to edit content:
- Open index.html and update the text (About, Projects, Experience).
- Replace photo.jpg with an updated picture (keep filename).
- Replace resume.pdf to update the downloadable resume.

Customization tips:
- To change accent color, edit --accent in styles.css
- Add more projects by copying one of the <article class="card"> blocks.

If you'd like, I can:
- Add more sections (testimonials, blog, gallery)
- Convert this to a React app or a template for Netlify CMS
