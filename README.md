# Dheeraj AI Profile - Static Website

This folder is ready for GitHub Pages, Vercel, Netlify, or any static hosting service.

Files:

- `index.html` - complete standalone website
- `resume.pdf` - resume linked from the website

No Node.js, npm, React, Vite, or build step is required.

## Open locally

Double-click `index.html`, or run:

```bash
python -m http.server 5500
```

Then open:

```text
http://localhost:5500
```

## Host on GitHub Pages

1. Create a new GitHub repository, for example `dheeraj-ai-profile`.
2. Upload `index.html` and `resume.pdf` to the repository root.
3. Go to repository `Settings`.
4. Open `Pages`.
5. Under `Build and deployment`, choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
6. Save.

Your site will become available at:

```text
https://YOUR-GITHUB-USERNAME.github.io/dheeraj-ai-profile/
```

## Host on Vercel

1. Go to Vercel.
2. Create a new project.
3. Import the GitHub repository containing these files.
4. Keep framework preset as `Other` or `Static`.
5. Deploy.

Vercel will serve `index.html` automatically.

## Important

Keep `resume.pdf` in the same folder as `index.html`, because the website links to:

```text
resume.pdf
```
