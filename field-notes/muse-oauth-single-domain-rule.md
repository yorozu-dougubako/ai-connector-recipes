# Muse custom-connector OAuth requires all endpoints on one issuer domain (blocks every Google API)

Topic: Muse (custom connector registration) × Google OAuth
Verified on 2026-11-21 by direct experiment and the platform's error message.

## Situation

Registering a custom connector for a Google API (Analytics, AdSense) in Muse's secure connection flow, using the API-access registration form.

## What was tried

Registering Google's OAuth endpoints: authorize on `https://accounts.google.com/o/oauth2/v2/auth`, token on `https://oauth2.googleapis.com/token`.

## What happened (the wall)

Registration was declined: **"token_url is on a host outside issuer_domain"**. Muse's flow requires every OAuth endpoint to sit on a single issuer domain (or its subdomains). Google splits its endpoints across `accounts.google.com` and `oauth2.googleapis.com`, so **no Google API can be registered this way** — this one rule blocks AdSense, Analytics, Search Console, YouTube and the rest at once.

## Workaround

None inside that registration flow as of 2026-11-21. Working alternatives, per service:

- Use the signed-in browser session to read the web console.
- Route through an already-connected hub (e.g. Zapier / Composio) when it offers the service.
- Use an official MCP server where one exists (Google publishes one for Analytics, using Application Default Credentials).
- Use a service account where the API supports it (Search Console does; AdSense does not).

## Notes

- The per-service recipes in `recipes/` (google-adsense, google-analytics, google-search-console, youtube-studio) each record this blocker; this note is the shared root cause.
- If you hit a different platform with the same single-domain rule, expect the same result for every Google service.

<details data-fold-guide="1" style="margin:1.5rem auto;max-width:960px;padding:0 1rem;line-height:1.8;"><summary style="cursor:pointer;font-weight:bold;">How to use this note, its basis, and caveats</summary><div style="border:1px solid rgba(128,128,128,.45);border-radius:12px;padding:1rem 1.2rem;background:rgba(128,128,128,.08);">
<h3 style="margin:1rem 0 .3rem;font-size:1.05em;">How to use</h3><p style="margin:.3rem 0;">Before registering a custom connector with OAuth, check whether all endpoints sit on one issuer domain. Google APIs fail this rule, which is why Analytics and AdSense registrations were blocked; API-key routes avoid the issue entirely.</p>
<h3 style="margin:1rem 0 .3rem;font-size:1.05em;">Basis</h3><p style="margin:.3rem 0;">Verified on 2026-11-21 by direct experiment and the platform&#x27;s own error message.</p>
<h3 style="margin:1rem 0 .3rem;font-size:1.05em;">Caveats</h3><p style="margin:.3rem 0;">Single-domain endpoints remove this known blocker but do not guarantee registration succeeds; several recipes mark that step unverified. Prefer official connectors where they exist.</p>
</div></details>
