# Mission GCELT ’27

A single-page study planner for the GCELT ’27 schedule. It uses plain HTML, CSS, and JavaScript, with Three.js, GSAP, ScrollTrigger, and Lenis loaded from public CDNs. No build step, backend, or environment variables are required. Planner progress and preferences are saved in the browser with `localStorage`.

## Run locally

Open `index.html` in a current browser. An internet connection is needed for the CDN-hosted animation libraries and fonts; the study planner itself has a no-WebGL fallback.

## Deploy with GitHub Pages

The workflow in `.github/workflows/pages.yml` publishes the repository root automatically after pushes to `main`. In the repository, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source if it is not already selected. The first successful workflow run publishes the site at `https://<owner>.github.io/<repository>/`.

## Update the site

Edit `index.html`, commit, and push to `main`. GitHub Actions republishes it. No secrets or `.env` file are used by this static site.

