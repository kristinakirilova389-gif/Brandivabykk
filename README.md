# Brandiva PWA prototype

This is an early installable-web-app prototype.

## Included
- Responsive landing page and content drafting UI
- English and Bulgarian template output
- Web app manifest
- Service worker for basic offline shell caching
- App icon

## Important limitations
- The generator uses local templates, not a live AI model.
- No user accounts, cloud storage, payment processing, analytics or publishing integrations.
- The PWA install prompt appears only in supported browsers when served over HTTPS (or localhost).
- This bundle is not yet a production-ready public service.

## Run locally
Use a local static web server and open the served URL. For example:
`python -m http.server 8000`
Then visit `http://localhost:8000`.

Before public launch, choose and verify a domain and trademark, add a secure backend and AI provider, implement authentication, privacy/terms, billing, rate limits and abuse protection.
