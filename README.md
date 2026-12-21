# Heerika Infotech website

Original, responsive static company landing page inspired by the *type of sections* on romit.live, not copied from its code or assets.

## Files
- `index.html` — page content and sections
- `styles.css` — responsive dark theme
- `script.js` — mobile menu, year, and mailto contact form

## Customize before publishing
1. Replace demo email `hello@heerikainfotech.com` in `script.js` with your real email.
2. Edit company introduction, services and claims in `index.html` to match what you actually offer.
3. Add your real logo, domain, location, phone number, privacy policy and verified client testimonials when available.
4. The form **does not submit to a server**. It opens the visitor's email client; sending requires their action. For a true hosted form, integrate Formspree or a Vercel serverless endpoint with spam protection.

## Preview locally
Open `index.html` in a browser, or run `python -m http.server 8000` in this folder and visit http://localhost:8000.

## Deploy using GitHub web interface + Vercel
1. Create a new GitHub repository named `heerika-infotech`.
2. Upload `index.html`, `styles.css`, `script.js` and `README.md` to the **root** of the repository (not inside an extra folder).
3. In Vercel select **Add New > Project**, connect GitHub and import `heerika-infotech`.
4. Set **Framework Preset: Other** and leave **Build Command** blank. Keep **Root Directory: ./**. Deploy.
5. Open the generated `*.vercel.app` URL and test navigation and the contact form.
6. For a custom domain, use **Project > Settings > Domains** and follow the DNS records Vercel provides.

Every push to the connected production branch can trigger a new deployment.
