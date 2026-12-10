# Sanjay Sakamuri — personal website

A lightweight, accessible academic personal website built with plain HTML, CSS, and a small amount of vanilla JavaScript. There is no framework, package manager, or build step.

## Local preview

From the repository root, start a static file server:

```sh
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000). The root `index.html` is the homepage, so the server will render the site rather than a directory listing. Stop the server with `Control-C`.

## Site structure

```text
.
├── index.html        # Homepage
├── css/style.css     # Responsive styles
├── js/main.js        # Small progressive enhancement
└── assets/           # Images, CV, and other static files
```

## Cloudflare Pages

1. Push this repository to GitHub.
2. In Cloudflare Pages, choose **Create a project** and connect `SanjaySakamuri/personal-website`.
3. Use the following settings:
   - Framework preset: **None**
   - Build command: leave blank
   - Build output directory: `.` (the repository root)
4. Save and deploy.

Cloudflare serves `index.html` from the output directory automatically. Add a custom domain only after the initial deployment is working.
