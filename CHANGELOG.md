# Changelog

## 1.0.1 (2026-12-20)

- HAProxy's user, the image's own `haproxy` (uid 99) it already ran as, is named in the compose file. The upgrade
  recreates the router once: connections through port 443 drop for a few seconds and their clients connect again.
- compose_app deploys the stack with its default `recreate: auto`; the stack passes it no secrets or files, so
  nothing else changes.
- The tests also run check mode on a fresh host.

## 1.0.0 (2026-12-18)

- HAProxy as a Compose stack, deployed by the compose_app role, that routes TLS connections on port 443 by server name
  to backends on the Docker networks it joins, without decrypting them: exact names and wildcards, the PROXY protocol
  per route, and an optional route for every other name.
- Changes checked by HAProxy itself and applied by a graceful reload; a backend that is down does not stop the router.
- Metrics on the host's loopback; HAProxy pinned to its long-term support branch, updated by Renovate.
- Molecule tests with stub backends and a client outside the host.
