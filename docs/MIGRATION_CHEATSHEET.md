# MoneyMap Pulse — Website repo cheat sheet

Portable reference for **moneymappulse-website** (static marketing site). Pair with the [app repo cheat sheet](https://github.com/jimilpatel1982/portfolio-management-app/blob/feature/phase-2-profile-and-calculators/docs/MIGRATION_CHEATSHEET.md).

---

## Repository

| Item | Value |
|------|--------|
| GitHub | [jimilpatel1982/moneymappulse-website](https://github.com/jimilpatel1982/moneymappulse-website) |
| Clone (SSH) | `git@github.com:jimilpatel1982/moneymappulse-website.git` |
| Clone (HTTPS) | `https://github.com/jimilpatel1982/moneymappulse-website.git` |
| **Primary branch** | `main` |
| Mobile app repo | [portfolio-management-app](https://github.com/jimilpatel1982/portfolio-management-app) |
| App dev branch | `feature/phase-2-profile-and-calculators` |

---

## Public URLs

| Page | URL |
|------|-----|
| Homepage | https://moneymappulse.co.uk |
| Privacy (Play listing) | https://moneymappulse.co.uk/privacy.html |
| GitHub Pages (mirror) | https://jimilpatel1982.github.io/moneymappulse-website/ |

Custom domain is set via `CNAME` → `moneymappulse.co.uk`.

---

## What is stored where

| Data | Where |
|------|--------|
| Site content | This repo (HTML, CSS, JS, images) |
| App user finances | **Not here** — only on device in the mobile app |
| Privacy policy (hosted) | `privacy.html` (+ legal text also in app `PRIVACY_POLICY.md`) |

No database, no backend, no user accounts on this site.

---

## Repo layout

| Path | Purpose |
|------|---------|
| `index.html` | Homepage |
| `features.html`, `faq.html`, `guides.html`, `contact.html` | Core pages |
| `privacy.html` | Privacy policy (store compliance) |
| `house-budget-calculator/`, `mortgage-calculator/`, etc. | Per-calculator guide pages |
| `financial-health-snapshot/` | Dashboard feature page |
| `css/styles.css` | Styles |
| `js/main.js`, `js/interactive-annotated-screenshot.js` | Behaviour |
| `assets/screenshots/` | Play/marketing screenshots |
| `assets/logo/` | Brand images |
| `CNAME` | Custom domain |
| `scripts/build-guide-pages.py` | Optional content build |

---

## Branches (GitHub)

| Branch | Notes |
|--------|--------|
| `main` | **Use this** for live-aligned content |
| `add-screenshots` | Screenshot homepage work (may be merged) |
| `remove-calculators-screenshot` | Layout/footer polish |
| `website/mobile-navigation` | Mobile nav feature |
| `website/v2-content-refresh` | Content/spotlight refresh |

---

## Relationship to the app

- **Website** = marketing, guides, privacy URL for Google Play.
- **App** = installable product; Phase 2 work on `feature/phase-2-profile-and-calculators`.
- Do not mix repositories; link between them only via URLs and docs.

---

## Not in Git

- DNS / registrar settings for `moneymappulse.co.uk`
- GitHub Pages configuration (repo Settings → Pages)
- SSH key or GitHub PAT for push access

---

## Fresh clone (new PC)

```bash
git clone git@github.com:jimilpatel1982/moneymappulse-website.git
cd moneymappulse-website
git checkout main
git pull origin main
```

Verify: `git status` clean; `git log -1 --oneline` matches GitHub.

---

## Links

- This repo: https://github.com/jimilpatel1982/moneymappulse-website  
- App repo: https://github.com/jimilpatel1982/portfolio-management-app  
- Live site: https://moneymappulse.co.uk