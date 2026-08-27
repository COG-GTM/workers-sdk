---
"@cloudflare/edge-preview-authenticated-proxy": patch
---

Restrict the destinations the edge preview proxy will fetch to an allowlist of preview hosts

`exchange_url`, the `remote` passed to `/.update-preview-token` and the `X-CF-Remote` raw HTTP header were only checked for being parseable URLs (and `X-CF-Remote` was not checked at all), so the proxy could be pointed at arbitrary hosts. Destinations must now be `https`, free of embedded credentials, on the default port, and on an allowlisted preview host, otherwise the request is rejected with a 403.
