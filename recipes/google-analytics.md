# Google Analytics (GA4) connector recipe

Service: Google Analytics 4 — Analytics Data API v1beta (+ Admin API for property management)
Purpose: read per-page / per-site traffic (page views, users, sessions) without opening the Analytics console.
Verified against Google's official API references on 2026-11-21.

## API facts

- API hosts: `analyticsdata.googleapis.com` (reports), `analyticsadmin.googleapis.com` (properties/streams)
- Auth: OAuth 2.0 authorization code flow
  - Authorize: `https://accounts.google.com/o/oauth2/v2/auth`
  - Token: `https://oauth2.googleapis.com/token`
  - Revoke: `https://oauth2.googleapis.com/revoke`
  - Scope (least privilege): `https://www.googleapis.com/auth/analytics.readonly`
  - Service accounts also work for the Data API (add the service account email as a Viewer on the GA4 property) — but a service-account key is a signed-request credential and cannot be registered in Muse's secure connector flow.
- Key endpoints:
  - Run a report: `POST /v1beta/properties/{propertyId}:runReport`
    - Body example (page views per page, last 28 days):
      ```json
      {
        "dateRanges": [{ "startDate": "28daysAgo", "endDate": "today" }],
        "dimensions": [{ "name": "pagePath" }],
        "metrics": [{ "name": "screenPageViews" }, { "name": "totalUsers" }],
        "orderBys": [{ "metric": { "metricName": "screenPageViews" }, "desc": true }],
        "limit": 100
      }
      ```
    - `propertyId` is the numeric GA4 property ID — NOT the `G-` measurement ID.
  - Realtime (last 30 min): `POST /v1beta/properties/{propertyId}:runRealtimeReport`
  - Property/stream admin (Admin API): `GET /v1beta/properties/{propertyId}`, `GET /v1beta/properties/{propertyId}/dataStreams`

## Human setup (once, in Google Cloud Console)

1. Create (or pick) a Google Cloud project.
2. Enable the **Google Analytics Data API** (and the **Admin API** if property management is needed).
3. Configure the OAuth consent screen and **publish the app to "In production"** — in "Testing", refresh tokens expire after 7 days.
4. Create an OAuth client (Web application) and register your platform's redirect URI.
5. Connect with a Google account that has Viewer access (or higher) to the GA4 property.

## Official alternative

Google publishes an official **Analytics MCP server** (see developers.google.com/analytics/devguides/MCP). It is read-only and authenticates with Application Default Credentials (`gcloud auth application-default login --scopes=https://www.googleapis.com/auth/analytics.readonly,...`). Prefer it where the platform can run it.

## Known blocker (Muse custom connectors, 2026-11-21)

Same Google OAuth cross-domain limitation as the AdSense recipe: authorize on `accounts.google.com`, token on `oauth2.googleapis.com`, so Muse's secure flow declines registration. Workarounds: browser console checks, a connected hub (Zapier / Composio), or the official MCP server where ADC is available.

## Pitfalls

- Don't confuse the property ID (numeric) with the measurement ID (`G-...`) or the account ID.
- Data API quotas are per project; batch pages into one runReport call instead of one call per page.
- Fresh properties return empty rows for the first hours; absence of rows is not an error.

<details data-fold-guide="1" style="margin:1.5rem auto;max-width:960px;padding:0 1rem;line-height:1.8;"><summary style="cursor:pointer;font-weight:bold;">How to use this recipe, its basis, and caveats</summary><div style="border:1px solid rgba(128,128,128,.45);border-radius:12px;padding:1rem 1.2rem;background:rgba(128,128,128,.08);">
<h3 style="margin:1rem 0 .3rem;font-size:1.05em;">How to use</h3><p style="margin:.3rem 0;">Read per-page and per-site traffic (page views, users, sessions) through the Analytics Data API v1beta, with the Admin API only when property management is needed. An official alternative route is noted in the recipe, so check that before building a custom connector.</p>
<h3 style="margin:1rem 0 .3rem;font-size:1.05em;">Basis</h3><p style="margin:.3rem 0;">Verified against Google&#x27;s official API references on 2026-11-21.</p>
<h3 style="margin:1rem 0 .3rem;font-size:1.05em;">Caveats</h3><p style="margin:.3rem 0;">GA4 data is sampled and thresholded in some reports, so API numbers may not match a naive page-view count. Property and stream IDs must match the site you intend to measure.</p>
</div></details>
