# Mutiat Adepoju portfolio

Static site: `index.html` and `photo.jpg`. No build step.

## Preview
Open `index.html` in a browser, or run `python3 -m http.server` in this folder.

## Deploy (pick one, all free)
- **Netlify:** drag this folder onto app.netlify.com/drop.
- **GitHub Pages:** push these files to a repo (e.g. `Rike12/Rike12.github.io`), then Settings > Pages > Deploy from branch > main / root.
- **Vercel:** `npx vercel` in this folder, accept the defaults.

## After deploying
1. Add your live URL to the `url` field in the JSON-LD block in `index.html`.
2. Make `og:image` an absolute URL (`https://your-domain/photo.jpg`) so link previews show your photo.
3. Optional: attach a custom domain in your host's settings.

## Content to add as you get it
- Issuer, date and verification link for each certificate (Credentials section).
- A hosted demo or screenshots of AutoOps (Featured project > Evidence).
- Outcomes from the Amdari internship you can publish, and any new project case study.
- A downloadable CV: add `cv.pdf` here and a link in the hero.

## Contact form
It validates the fields, then builds a ready-to-send email (opens your email app, with copy as fallback). It does not send mail by itself. For real form delivery, point it at a service such as Formspree or Netlify Forms.
