# manhas.online — Manhas Family Site

Static personal family website for **manhas.online** (Tirupati, Andhra Pradesh, India).

Repository: https://github.com/shaikbvalli/manhas-site

## Files
- `index.html` — Landing page with family names, SVG card, location footer, and link to `contact.html`.
- `contact.html` — Contact form powered by Formspree (`xjyrjlyr`) via `@formspree/ajax@1` CDN.
- `README.md` — Project overview, setup notes, and Git/CI/CD workflow.

## Formspree Contact Form
- **Form ID / Endpoint:** `xjyrjlyr` (`https://formspree.io/f/xjyrjlyr`)
- **Integration:** Vanilla JS (Ajax) CDN (`initForm`), so no backend or bundler is required.
- **Spam protection:** Includes a hidden `_gotcha` honeypot field.
- **After deploying:**
  1. Ensure `manhas.online` (and any preview domain) is allowed in your Formspree dashboard settings.
  2. Submit one test message on `contact.html` to confirm inbox delivery and inline status messages.

## Privacy & Indexing
- No phone number or email address is displayed in the HTML.
- Both pages include `<meta name="robots" content="noindex, nofollow">` (optional best-effort crawler hint, not access control).

## CI/CD & Deployment
- CI/CD is already configured for this repository.
- Pushing changes to `main` automatically triggers deployment to **manhas.online**.

## Git Commands

### First Push (Linking a Local Folder & Setting Upstream)
```bash
git remote add origin [https://github.com/shaikbvalli/manhas-site.git](https://github.com/shaikbvalli/manhas-site.git)
git branch -M main
git add index.html contact.html README.md
git commit -m "Add contact form and update README"
git push -u origin main
```

### Later Pushes (Regular Updates — Triggers CI/CD)
```bash
git status
git add index.html contact.html README.md
git commit -m "Add contact form, update index, and add README"
git push
```
