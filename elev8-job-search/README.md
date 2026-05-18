# Elev8 Job Search

A premium, standalone candidate-facing landing page for **Elev8 Talent Agency** —
focused on candidate readiness, career mobility, and recruiter representation
review. This is not the main Elev8 business-development website and is not a
traditional job board.

## Tech

Dependency-free static site (HTML / CSS / JS). No build step, no backend.

## Files

- `index.html` — full landing page (12 sections, candidate intake form)
- `success.html` — post-submission confirmation page
- `styles.css` — responsive dark-mode brand design system
- `script.js` — mobile navigation and footer year
- `favicon.svg` — favicon placeholder (replace with final brand asset)
- `netlify.toml` — Netlify configuration and security headers
- `robots.txt` — crawler directives
- `package.json` — metadata and a local preview script

## Local preview

```bash
npm run dev
```

This serves the folder at a local URL. Any static file server works.

## Deploying to Netlify

1. Connect the repository to Netlify.
2. If deploying this folder as its own site, set **Base directory** to
   `elev8-job-search` in the Netlify site settings.
3. Build command: leave blank. Publish directory: `.`
4. Deploy. The site works immediately with no backend.

## Netlify Forms

The candidate intake form is named **`candidate-intake`** and is detected
automatically by Netlify on deploy. It supports the resume file upload via
`enctype="multipart/form-data"` and includes a honeypot field for spam
protection. Submissions appear under **Forms** in the Netlify dashboard.

## Stripe payment links

Paid service cards use placeholder hrefs. Before launch, replace each
placeholder in `index.html` with the live Stripe Payment Link URL:

| Placeholder                | Service                          |
| -------------------------- | -------------------------------- |
| `STRIPE_LINK_RESUME`       | Resume Writing Service           |
| `STRIPE_LINK_LINKEDIN`     | LinkedIn Profile Review          |
| `STRIPE_LINK_INTERVIEW`    | Interview Preparation            |
| `STRIPE_LINK_SALARY`       | Salary Negotiation Preparation   |
| `STRIPE_LINK_WEBSITE`      | Custom Candidate Website         |
| `STRIPE_LINK_TESTING`      | Skills Testing / Assessment      |
| `STRIPE_LINK_FULL_PACKAGE` | Full Candidate Ready Package     |

Stripe is integrated via Payment Links only — there is no Stripe backend or API.
