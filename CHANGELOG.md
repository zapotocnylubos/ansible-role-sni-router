# Changelog

## 1.1.3 (2026-12-27)

- The router finds its backends again after Docker restarts, as an upgrade of Docker does. With `live-restore` the
  router kept running but asked Docker's resolver where it no longer was, so every route stayed down, the router
  healthy, until it was restarted. It asks over TCP now, which connects again.
- On upgrade, the configuration is reloaded; connections in progress stay for up to 30 seconds. Apply it before the next
  upgrade of Docker.

## 1.1.2 (2026-12-27)

- The router starts again after a reboot or a crash that follows a reload. Docker took the reload's signal for a stop
  by hand, so after any change of routes the next reboot left port 443 closed until `docker start sni-router-proxy-1`.
- On upgrade, the router is recreated: port 443 is away for seconds, and open connections are made again.

## 1.1.1 (2026-12-20)

- Nothing changes on a running host: the same configuration and compose file.
- The README says how to alert on a backend that is down with `haproxy_server_status`, and how to upgrade and roll
  back; it no longer claims Let's Encrypt's TLS-ALPN-01 works through the router, which nothing tested.
- The tests also cover a backend's metric going down and up, a backend found again under a new address, a reload a
  run left undone done by the next, and a configuration HAProxy refuses leaving the one in force.

## 1.1.0 (2026-12-20)

- `sni_router_max_connections`, 1000 by default: connections through port 443 at once, where before HAProxy took as
  many as its file descriptors allowed and enough of them could have the router killed for its memory, and every
  route with it. Past the limit new connections wait until one ends.
- The router's memory limit follows from it, 357M for 1000 instead of a fixed 256M. The upgrade recreates the router
  once for it: connections through port 443 drop for a few seconds and their clients connect again. A later change of
  `sni_router_max_connections` recreates it too.
- A connection that is not TLS is closed as soon as it sends anything else, and one that sends nothing after 5
  seconds; before, with a route without names, it held a place for up to an hour.
- One address holds at most a quarter of the connections; one more from it is closed at once. After the upgrade,
  clients that share an address (behind one NAT, or IPv6 clients that Docker's userland proxy hands over from its
  gateway) may be refused: watch `haproxy_frontend_denied_connections_total{proxy="tls"}`, and raise
  `sni_router_max_connections` if it grows.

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
