# Changelog

## 1.0.0 (2026-12-18)

- HAProxy as a Compose stack, deployed by the compose_app role, that routes TLS connections on port 443 by server name
  to backends on the Docker networks it joins, without decrypting them: exact names and wildcards, the PROXY protocol
  per route, and an optional route for every other name.
- Changes checked by HAProxy itself and applied by a graceful reload; a backend that is down does not stop the router.
- Metrics on the host's loopback; HAProxy pinned to its long-term support branch, updated by Renovate.
- Molecule tests with stub backends and a client outside the host.
