# The People's Fund — Website

Marketing site for **The People's Fund**, a peer investment network for post-revenue
small businesses (the "Missing Middle," ~$250K–$5M in revenue).

Static site built with hand-written HTML and a shared CSS design system — no build
step required.

## Pages

| Page | File |
|------|------|
| Home | `index.html` |
| How It Works | `how-it-works.html` |
| Membership | `membership.html` |
| About | `about.html` |
| Apply to Join | `join.html` |
| Member Dashboard (mock paywall demo) | `dashboard.html` |

## Running locally

```bash
python3 -m http.server 8080
# then open http://127.0.0.1:8080
```

## Notes

- The waitlist/apply form and the dashboard paywall are **visual demonstrations only** —
  there is no backend; no data is collected or transmitted.
- Dashboard data is sample/illustrative content.
- The People's Fund is not a broker-dealer and does not provide investment advice.
  Nothing on this site constitutes an offer or solicitation of securities.

## Deployment

Published via GitHub Pages from the `main` branch.
