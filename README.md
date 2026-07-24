# AlgorithmWorx Website

A complete, static (no build step required) website. Plain HTML, CSS, and JavaScript — works on any static host.

## What's included

- `index.html` — Home
- `services.html` — Services (all 6 offerings)
- `solutions.html` — Enterprise / Mid-Market / Industry
- `approach.html` — Deploy-Govern-Scale Framework
- `about.html`, `faq.html`, `contact.html`
- `assessment.html` — Interactive AI Governance Readiness Assessment (self-scoring quiz)
- `insights/` — Blog hub + 5 published articles
- `assets/css/style.css` — Shared design system (colors, type, components)
- `assets/css/assessment.css` — Assessment-tool-specific styles
- `assets/js/main.js` — Mobile nav toggle + footer year

## How to deploy

**Easiest: Netlify or Vercel (free tier works)**
1. Go to netlify.com or vercel.com, sign up/log in
2. Drag the whole `algorithmworx-site` folder onto the deploy area (Netlify: "Deploy manually" / "Drag and drop your site output folder")
3. You'll get a live URL immediately. Add your custom domain (algorithmworx.com) in the site's domain settings — both platforms walk you through updating your DNS/nameservers.

**If Netlify:** the contact form is already written to work automatically once deployed there (it uses Netlify's built-in form handling via the `data-netlify="true"` attribute in `contact.html`). No extra setup needed — submissions will appear in your Netlify dashboard under Forms.

**If Vercel, GitHub Pages, or another host:** the contact form needs a backend to actually receive submissions. Easiest option is Formspree (formspree.io, free tier available) — sign up, get a form endpoint URL, and update the `<form>` tag's `action` attribute in `contact.html`. Full instructions are in a comment at the top of that form in the file.

**Custom domain (algorithmworx.com):**
Once deployed to Netlify/Vercel, you'll update your domain's DNS at your registrar (likely still GoDaddy, even if you're no longer using GoDaddy's website builder) to point to the new host. Both platforms provide exact instructions once you add the domain in their dashboard.

## Before going live — quick checklist

- [ ] Replace `hello@algorithmworx.com` in `contact.html` with your real contact email if different
- [ ] Connect the contact form to a real backend (see above)
- [ ] Connect the "Book a Governance Readiness Call" buttons to a real booking link (Calendly, etc.) if you want direct scheduling instead of the contact form
- [ ] Add real client testimonials/logos once available (currently the site intentionally has no placeholder testimonials — don't add fake ones)
- [ ] Review all copy for accuracy on specifics (years in business, exact service names, etc.)
- [ ] Test the assessment tool end-to-end on mobile

## Editing content later

Every page is plain HTML — open any `.html` file in a text editor and edit the text directly between tags. No CMS, no build process, no framework. To add a new Insights article, copy an existing article file in `insights/` as a template and update the title, meta description, and body content, then add a card for it to `insights/index.html`.
