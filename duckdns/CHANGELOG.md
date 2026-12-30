# Changelog since 2.1.0
- Query DuckDNS name servers for the TXT propagation check (#13)

The deploy_challenge hook waited for the TXT record using the local
resolver, and failed if the record did not show up within 120s. With a
resolver that serves stale answers or overrides the domain, this aborted
every renewal before Let's Encrypt was asked to validate, until the
certificate expired.

Query the authoritative DuckDNS name servers directly, and only use the
local resolver if none of them can be reached. Treat a timeout as a
warning, since Let's Encrypt does the actual validation.

Co-authored-by: Claude Opus 5.6 <noreply@anthropic.com> 
- Update home-assistant/base image to 3.24-2026.12.0 (#15)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Call the Supervisor API over its Unix socket (#10)

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com> 
