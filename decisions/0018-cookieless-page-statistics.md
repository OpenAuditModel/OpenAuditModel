# 0018 — Cookieless page statistics on the website

## Status

Accepted — 2026-12-17. The IP-address handling is amended by [ADR 0019](0019-full-ip-address-in-page-statistics.md).

Amends [ADR 0010](0010-official-domain-and-canonical-identifiers.md) decision 5, which describes the
website as having "no analytics". The no-cookies part of that decision is unchanged.

## Context

The website is the project's public face, and nothing tells the maintainers which pages are read or
in which languages. The wish is to count page views without cookies, without a third-party service
that profiles visitors, and without adding a runtime dependency to the site.

## Decision

The generated landing pages load Matomo, a self-hosted statistics tool run by Orchesta on its own
server in Germany at `analytics.orchesta.io`.

- Cookies are disabled before the first request, so nothing is stored on the visitor's device.
- One page view is counted per page load; the pages are static, so there is no client-side
  navigation to track. Outbound-link clicks are counted.
- The server shortens IP addresses by two bytes and deletes visits after 25 months.
- The basis is legitimate interest in knowing which pages are read.
- Each locale's footer states this. The statement is part of the locale files, so a change to the
  tracking code and a change to the statement are reviewed together.

## Consequences

- The site makes one request to a host other than its own. The schema documents, which are the
  site's primary job, load nothing and are unaffected.
- A visitor who blocks the request loses nothing; the page does not depend on it.
- If a content security policy is ever added, it must allow `https://analytics.orchesta.io` for
  `script-src` and `connect-src`. Requests are sent as POST so they count as connections.
- ADR 0010's phrase "no analytics" is no longer true. That ADR is not edited; this one records the
  change.

## Alternatives considered

- **No statistics.** Keeps the site free of any third-party request, but leaves the maintainers
  without any signal about use.
- **A hosted analytics service.** Rejected: it would hand visitor data to a third party.
- **Server access logs only.** Possible, but the site sits behind a proxy and the logs are not kept
  for this purpose.
