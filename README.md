# MoneyMap Pulse — Marketing website

Static marketing site and Play Store support pages for **MoneyMap Pulse**.

**Live site:** https://moneymappulse.co.uk  
**Privacy policy:** https://moneymappulse.co.uk/privacy.html

---

## Repository

| Item | Value |
|------|--------|
| GitHub | [jimilpatel1982/moneymappulse-website](https://github.com/jimilpatel1982/moneymappulse-website) |
| Clone (SSH) | `git@github.com:jimilpatel1982/moneymappulse-website.git` |
| Clone (HTTPS) | `https://github.com/jimilpatel1982/moneymappulse-website.git` |
| **Primary branch** | `main` |
| Mobile app repo | [portfolio-management-app](https://github.com/jimilpatel1982/portfolio-management-app) |

**Detailed cheat sheet:** [docs/MIGRATION_CHEATSHEET.md](./docs/MIGRATION_CHEATSHEET.md)

---

## Hosting

- Custom domain: `moneymappulse.co.uk` (see `CNAME` in repo root)
- GitHub Pages mirror: https://jimilpatel1982.github.io/moneymappulse-website/

This site does **not** store app user data. The mobile app stores data **only on the user’s device**.

---

## Fresh clone (new PC)

```bash
git clone git@github.com:jimilpatel1982/moneymappulse-website.git
cd moneymappulse-website
git checkout main
git pull origin main
```

---

## Structure (overview)

| Path | Purpose |
|------|---------|
| `index.html`, `features.html`, `faq.html`, `guides.html`, `contact.html`, `privacy.html` | Main pages |
| `*-calculator/index.html` | Calculator guide landing pages |
| `financial-health-snapshot/` | Feature page |
| `css/styles.css` | Global styles |
| `js/` | Client scripts |
| `assets/screenshots/`, `assets/logo/` | Images |
| `CNAME` | Custom domain for GitHub Pages |
| `scripts/build-guide-pages.py` | Optional guide page helper |

---

## License & contact

See app repo for product disclaimer and issue tracker: https://github.com/jimilpatel1982/portfolio-management-app/issues