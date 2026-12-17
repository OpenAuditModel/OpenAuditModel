# 0019 — Full IP address in page statistics

## Status

Accepted — 2026-12-17.

Amends [ADR 0018](0018-cookieless-page-statistics.md), whose line "The server shortens IP addresses
by two bytes" no longer holds. Everything else in 0018 stands.

## Context

With the last two bytes dropped, repeat visits cannot be told apart and a visitor's country and city
cannot be estimated. The maintainers want both to understand which pages are read and from where.

## Decision

- The statistics server stores the visitor's full IP address. It is used to tell visitors apart,
  to recognise repeat visits and to estimate country and city from a local geolocation database;
  nothing is sent to another party.
- Visits are still deleted after 25 months. The server is still Orchesta's own, in Germany.
- The tracker stays cookieless and the basis stays legitimate interest. The site has no consent
  banner, so no cookie is requested or set.
- Each locale's footer states the full IP address in place of the shortened one.

## Consequences

- The statement in every locale changes with this decision; the tracking code is unchanged.
- If the site ever gains a consent banner, cookies for visitors who consent would need their own
  decision.
