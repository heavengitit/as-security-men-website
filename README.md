# Alpha Sigma Security Website

This package is a self-contained static website.

## What is included
- `index.html` — complete website, including:
  - hero section
  - Alpha/Sigma product thesis
  - risk-tier governance table
  - stakeholder Q&A tabs
  - interactive "Can You Stop the Agent?" game
  - contact form
  - concept-stage disclosure
- No external frameworks
- No database
- No cookies
- No external JavaScript libraries
- No API keys

## Quick launch
1. Buy your domain.
2. Create a Cloudflare account.
3. Create a GitHub repository.
4. Upload `index.html`.
5. Connect the GitHub repository to Cloudflare Pages or Cloudflare Workers static assets.
6. Attach the custom domain.
7. Verify HTTPS.
8. Open the site and test the navigation, tabs, game, and contact form.

## IMPORTANT: Change the contact email
Inside `index.html`, search for:

    const CONTACT_EMAIL = "contact@alphasigmasecurity.com";

Change it to the email address you actually create.

The current contact form opens the visitor's email client using `mailto:`. This is intentionally simple and avoids collecting sensitive data on the website.

## Recommended next improvement
Once the site is live, replace the mailto contact form with a Cloudflare Worker or trusted form service that:
- validates submissions
- rate-limits abuse
- blocks spam
- does not expose your address
- stores minimal data
- sends notifications securely

## Recommended security headers
Configure these in Cloudflare:
- Content-Security-Policy
- Strict-Transport-Security
- X-Content-Type-Options: nosniff
- Referrer-Policy: strict-origin-when-cross-origin
- Permissions-Policy
- frame-ancestors or X-Frame-Options equivalent

## Security reporting
Create:
    /.well-known/security.txt

Suggested future content:
- Contact: security@yourdomain.com
- Preferred-Languages: en
- Policy: https://yourdomain.com/security

## Privacy
Version 1 of this site intentionally avoids:
- customer accounts
- AI chat widgets
- visitor profiling
- persistent databases
- third-party analytics
- cookies

This supports the company's own data-minimization message.

## Concept-stage disclosure
Keep the disclosure in the footer until Alpha Sigma has functioning commercial product capabilities. It prevents marketing copy from being mistaken for claims of deployed functionality.
