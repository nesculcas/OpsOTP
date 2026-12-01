# OpsOTP by Wingz website

Static website for OpsOTP, the on-time performance solution for airline operations. One page in English (`/`) and European Portuguese (`/pt/`), with a light theme by default and a dark option.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | English page (also switches to Portuguese in place) |
| `pt/index.html` | Portuguese page, for links sent to Portuguese-speaking airlines |
| `favicon.svg`, `apple-touch-icon.png` | Browser tab and phone home-screen icons |
| `og-image.png` | Preview card shown when the link is shared (LinkedIn, Teams, WhatsApp) |
| `robots.txt`, `sitemap.xml` | Search engine instructions (sitemap only when a site address was set at build) |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are |
| `CNAME` | Custom domain, present only when one was set at build |

Everything is self-contained HTML, CSS and JavaScript. The only outside request is the Nunito Sans font from Google Fonts. Nothing is stored on a server: the contact form prepares an email in the visitor's email app, and the language and theme choices are kept in the visitor's own browser.

## Publish on GitHub Pages

1. Create a repository (for example `opsotp-site`). Public works on any GitHub plan; Pages on a private repository needs GitHub Pro, Team or Enterprise.
2. Upload every file in this folder to the root of the `main` branch, keeping the `pt/` folder. In the web browser: **Add file > Upload files**, drag the folder contents in, **Commit changes**. The `.nojekyll` file is hidden on a Mac (press Cmd+Shift+. in Finder to show it); if it is missed, the site still works.
3. **Settings > Pages**: under "Build and deployment" choose **Deploy from a branch**, branch `main`, folder `/ (root)`, **Save**.
4. Wait one to two minutes. The address appears at the top of the Pages settings, normally `https://<account>.github.io/opsotp-site/`.

## Custom domain (optional)

1. Verify the domain for the account or organisation first (GitHub settings > Pages > Verified domains).
2. In the repository: **Settings > Pages > Custom domain**, enter the domain, **Save**. Do this before changing DNS.
3. At the domain registrar: for an apex domain add A records for `@` to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (optionally the AAAA records listed in the GitHub docs); for `www` add a CNAME to `<account>.github.io`.
4. When the check turns green (DNS can take up to 24 hours), tick **Enforce HTTPS**.
5. Rebuild with the final address so the canonical, language and social-card links are absolute: `python3 build_github.py https://your-domain` in the source folder, then upload the new files.

## Test checklist

Run these on the GitHub address, on a laptop and on a phone.

- [ ] Page opens in light mode; the sun/moon button switches to dark and back; after a reload the last choice is kept.
- [ ] EN/PT switches every section, including the simulations, calculator and form; `/pt/` always opens in Portuguese.
- [ ] Hero: after about 3 seconds the rotation switches to "With OpsOTP"; both buttons work.
- [ ] How it works: "Play the event" walks through the 8 steps and the blue dot moves along the stations; clicking a step jumps to it.
- [ ] OCC day: each of the 4 events opens its card; "Approve" shows the outcome.
- [ ] Calculator: sliders and presets update the value, bars and the worked sum.
- [ ] Menu links scroll to each section; on a phone the menu hides and the header still fits on one line.
- [ ] Contact form: empty name or bad email shows the warning; a valid entry shows "Your request is ready" and the link opens a pre-filled email.
- [ ] Footer link to OpsKPI opens opskpi.com.
- [ ] Browser tab shows the Wingz icon; pasting the address into LinkedIn Post Inspector or a Teams chat shows the preview card (needs the absolute address build, step 5 above).
- [ ] Browser console (right-click > Inspect > Console) shows no red errors.

OpsOTP is a Wingz solution. © 2026 Wingz.
