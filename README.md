# Wickliff Orina — recruiter portfolio

A static, GitHub Pages-ready recruiter portfolio for Wickliff Orina.

## What is included

- Recruiter-focused hero section and positioning
- Verified project cards for AgriFlow, RetailIQ, Retail Demand Forecasting, Email Marketing Experiments, Kenya Inventory Optimizer, Aquaguard GeoML, and Customer Behavioral Segmentation
- Certifications and learning section covering analytics, cloud, machine learning, experimentation, time series, SQL, Linux foundations, and Docker
- HackerRank SQL and LeetCode problem-solving evidence
- Skills, experience, and a print-friendly CV page
- Responsive navigation and accessible mobile layout
- Lightweight CSS animation with `prefers-reduced-motion` support
- SEO metadata, Open Graph tags, canonical URLs, `robots.txt`, and `sitemap.xml`
- No framework or build step; the site is plain HTML, CSS, and JavaScript

## Local preview

```bash
python3 -m http.server 3000
```

Open `http://localhost:3000`.

## Redeploy to GitHub Pages

This site is designed for the existing repository:

```text
https://github.com/Wickliffo/wickliffo.github.io
```

From the project folder, copy the files into your local clone of that repository, then run:

```bash
git add index.html cv.html styles.css script.js assets/avatar.jpg robots.txt sitemap.xml README.md
git commit -m "Redesign recruiter portfolio"
git push origin main
```

In GitHub, open **Settings → Pages** and set:

- **Source:** Deploy from a branch
- **Branch:** `main`
- **Folder:** `/ (root)`

The site should publish at:

```text
https://Wickliffo.github.io/
```

GitHub Pages can take a few minutes to rebuild after the push. If the previous site is still cached, open the deployment workflow or Pages settings and wait for the latest deployment to finish.

## Content maintenance

Only feature projects with a working public URL and inspectable evidence. If a repository is renamed, update the project link and card copy in `index.html`. Keep the limitations visible: AgriFlow uses simulated payments, Kenya Inventory Optimizer is a local analytical prototype, and Aquaguard GeoML is a research prototype using synthetic benchmark evidence.
