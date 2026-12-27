# Ansible role: sni_router

[![CI](https://github.com/zapotocnylubos/ansible-role-sni-router/actions/workflows/ci.yml/badge.svg)](https://github.com/zapotocnylubos/ansible-role-sni-router/actions/workflows/ci.yml)

Several services on one address and port 443, each with its own certificates. The router reads the server name a
client asks for (SNI, sent in the clear at the start of TLS) and passes the connection to the service it is routed to,
without decrypting it. Each service still ends TLS itself, Let's Encrypt included.

The router is [HAProxy](https://www.haproxy.org) as a Compose stack, deployed by
[`zapotocnylubos.compose_app`](https://github.com/zapotocnylubos/ansible-role-compose-app). It joins the Docker
networks of the stacks behind it and reaches them there by service name, so they publish nothing on 443 themselves.

## What you get

- **Routes by name:** exact names, and `*.example.com` for every name under one (not `example.com` itself). Exact names
  win over wildcards, and longer wildcards over shorter ones, whatever the order of the list. Names match in any case.
- **The client's address, if a backend wants it:** the PROXY protocol (v2) on the routes that ask for it. The backend
  must trust it only from the router, see [Good to know](#good-to-know).
- **Unknown names refused,** unless one route without names takes them, connections without a name too.
- **Changes without a restart.** A new configuration is checked by HAProxy itself, warnings included, and applied by a
  reload: new connections follow it at once, and connections in progress stay on the old process until they end, or
  for 30 seconds. Long-lived ones are then closed and their clients connect again. A configuration HAProxy refuses
  never replaces the one in force, and a reload a run did not finish is done by the next.
- **A backend that is down** does not stop the router from starting or serving the others. It is checked every 5
  seconds and found again under a new address when its stack is recreated.
- **Long-lived connections** (websockets, VPN control channels) stay open for an hour of silence.
- **A limit on connections** through port 443, 1000 by default, with the router's memory limit following from it, a
  quarter of them at most from one address, and a connection that sends nothing closed after 5 seconds, so a flood
  or idle connections fill the limit rather than the router's memory, see [Good to know](#good-to-know).
- **Locked down:** HAProxy runs as the image's own `haproxy` user (uid 99), read-only, with every capability dropped.
- Metrics for Prometheus on the host's loopback. A pinned version, updated by Renovate. Safe to run again.

## Requirements

- Docker Engine 28 or later with the Compose plugin 2.33 or later, for example from
  [`zapotocnylubos.docker`](https://github.com/zapotocnylubos/ansible-role-docker).
- The stacks behind the router deployed first: the router joins their networks, which must exist.

## Install

```yaml
# requirements.yml
roles:
  - name: zapotocnylubos.sni_router
    src: git+https://github.com/zapotocnylubos/ansible-role-sni-router.git
    version: v1.1.3
  - name: zapotocnylubos.compose_app
    src: git+https://github.com/zapotocnylubos/ansible-role-compose-app.git
    version: v1.0.0
collections:
  - name: community.docker
    version: 5.4.2
```

## Quick start

Two stacks on one host, `shop` and `blog`, each with a service that ends TLS on port 443 and publishes nothing:

```yaml
# host_vars/web.yml
sni_router_routes:
  - names:
      - shop.example.com
      - "*.shop.example.com"
    backend: shop-app-1:443   # the container app of the stack shop, on the network shop
  - names:
      - blog.example.com
    backend: blog-web-1:443
sni_router_networks:
  - name: shop
  - name: blog
```

```yaml
# playbook.yml
- name: Web
  hosts: web
  become: true
  roles:
    - shop                    # the stacks first
    - blog
    - zapotocnylubos.sni_router
```

## Options

| Variable                     | Default  | What it does                                                                |
| ---------------------------- | -------- | --------------------------------------------------------------------------- |
| `sni_router_routes`          | required | Each: `names`, a `backend` as `host:port`, and `proxy_protocol` (default `false`). At most one route has no names and takes every other TLS connection. |
| `sni_router_networks`        | `[]`     | The backends' Docker networks: each a `name`, and an `ipv4_address` to give the router a fixed address there. |
| `sni_router_bind_address`    | `""`     | The address 443 is published on; empty for every address.                   |
| `sni_router_max_connections` | `1000`   | Connections through port 443 at once, at least 100. The router's memory limit follows from it, and one address may hold a quarter of them. |
| `sni_router_version`         | pinned   | HAProxy's exact version, on its long-term support branch.                   |

The stack is `sni-router` in `/srv/sni-router`, its service `proxy`, its network `sni-router`.

**Name backends by their container**, `<stack>-<service>-1`, or another name unique across the networks the router
joins: a service name such as `app` that two stacks both use resolves to either of them.

## Recipes

**Pass the client's address** to a backend that accepts the PROXY protocol, and trust it only from the router's own
address there: any other container on that network could otherwise claim to be anyone. The network needs a fixed
address plan with room outside the range Docker hands out, for example `subnet: 172.30.0.0/24` with
`ip_range: 172.30.0.0/25`:

```yaml
sni_router_routes:
  - names:
      - shop.example.com
    backend: shop-app-1:443
    proxy_protocol: true
sni_router_networks:
  - name: shop
    ipv4_address: 172.30.0.200
```

A backend that trusts the router's address but gets no PROXY header logs the router's address instead of the client's,
without an error, so check its log once after setting this up.

**Open the port** with [`zapotocnylubos.baseline`](https://github.com/zapotocnylubos/ansible-role-baseline):

```yaml
baseline_firewall_open:
  - port: 443
```

**Watch it** with [`zapotocnylubos.monitoring`](https://github.com/zapotocnylubos/ansible-role-monitoring), which
scrapes the metrics on the host's loopback and labels them `job="sni-router"`, after the target's name:

```yaml
monitoring_agent_scrape_targets:
  - name: sni-router
    url: http://127.0.0.1:8405/metrics
```

`haproxy_server_status{state="UP"}` is 1 for a backend that is up and 0 for one that is down, by its route:
`proxy="route0"` for the first in `sni_router_routes`, `route1` for the second. The number is the route's position,
so inserting a route renumbers the ones after it. An alert for a backend down, in a rule file of
`monitoring_center_rules`:

```yaml
groups:
  - name: sni-router
    rules:
      - alert: SniRouterBackendDown
        expr: haproxy_server_status{job="sni-router",state="UP"} == 0
        for: 5m
        annotations:
          summary: "The backend of {{ $labels.proxy }} on {{ $labels.host }} is down."
```

**Know when connections run out.** `haproxy_frontend_current_sessions{proxy="tls"}` is the connections through port
443 now, `haproxy_frontend_limit_sessions{proxy="tls"}` the limit, and `haproxy_frontend_max_sessions{proxy="tls"}` the
peak since the router started. Two more rules for the group above:

```yaml
      - alert: SniRouterConnectionsNearLimit
        expr: >-
          haproxy_frontend_current_sessions{job="sni-router",proxy="tls"}
            / haproxy_frontend_limit_sessions{job="sni-router",proxy="tls"} > 0.8
        for: 10m
        annotations:
          summary: "The router on {{ $labels.host }} holds over 80% of its connections."
      - alert: SniRouterConnectionsRefused
        expr: increase(haproxy_frontend_denied_connections_total{job="sni-router",proxy="tls"}[5m]) > 0
        annotations:
          summary: "The router on {{ $labels.host }} refuses connections from an address over its share."
```

The first warns before the limit is reached; the second fires when one address has used its share and its next
connections are refused. When either fires, raise `sni_router_max_connections`; the router is recreated with the memory that follows from it.
Long-lived connections add up: each device of a VPN coordinated through the router, such as Headscale, keeps its
control connection open, and a second one to its relay when the relay (DERP) is embedded.

## Good to know

- **Port 80 is not routed.** HTTP carries no server name before the request; a service that needs port 80 (an HTTP
  redirect, Let's Encrypt's HTTP-01) publishes it itself.
- **The client's address** reaches backends only by the PROXY protocol. Connections made from the host itself, or from
  another container on it, reach the router from Docker's gateway, not from their own address.
- **The router ties the stacks together.** A network with the router on it cannot be removed: `docker compose down` of
  a backend's stack leaves its network behind with a warning, and a change to that network's address plan fails until
  the router leaves it. Remove the network from `sni_router_networks` and apply first.
- **The router's own network** carries its default route and its published port (`gw_priority`), so clients'
  addresses are not lost to a backend's network.
- **Connections at once** through port 443 are at most `sni_router_max_connections`. Past it, new connections wait
  in the kernel's queue until one in progress ends, and those the queue has no room for are dropped, so their clients
  try again or give up; connections in progress, the metrics and the health check go on as before. The router's
  memory limit follows from it: 64M, and 150K per connection twice over (357M for 1000), sized for typical traffic,
  HAProxy's buffers and the kernel's default socket buffers, in both processes a reload keeps for up to 30 seconds.
  The kernel grows a busy connection's buffers well beyond that, so the limit is not a guarantee for every
  connection at full speed at once. A change of it recreates the router.
- **One address** holds at most a quarter of `sni_router_max_connections`; one more from it is closed at once. During
  a reload, for up to 30 seconds, the new process counts from zero, so one address can briefly hold twice its share.
  Clients that share an address share one quarter: many behind one NAT, connections from the host itself or its other
  containers (Docker's gateway), and, on a host with IPv6, every IPv6 client, which Docker's userland proxy hands to
  the router's IPv4-only network from the gateway's address. Raise `sni_router_max_connections`, or give Docker IPv6
  or turn its userland proxy off, for example with `docker_daemon` of
  [`zapotocnylubos.docker`](https://github.com/zapotocnylubos/ansible-role-docker).
- **A connection that is not TLS** is closed as soon as it sends anything else, and one that sends nothing after 5
  seconds: it holds a place for those 5 seconds, not longer.
- **Configuration** is in `/srv/sni-router/config/haproxy.cfg`; the role writes and checks `haproxy.cfg.next` first.

## Upgrading and rolling back

- **A new HAProxy version,** from Renovate or a new release of the role, recreates the router: connections through
  port 443 drop for a few seconds and their clients connect again. So does a change of what the compose file holds:
  `sni_router_networks`, `sni_router_bind_address` or `sni_router_max_connections`. A change of the routes alone is a
  reload, see [What you get](#what-you-get).
- **Going back** is pinning the previous version, `sni_router_version` or the role's `version` in `requirements.yml`,
  and applying it. It keeps no state of its own, so nothing else moves. The router is recreated only when the HAProxy
  version or the compose file changes with it; between releases with the same of both, such as 1.1.1 and 1.1.0,
  nothing changes on the host.
- **Below 1.1.0** the router has no limit on connections and a fixed memory limit of 256M: enough connections can
  then have the router killed for its memory, every route with it. **Below 1.0.1** the compose file no longer names
  HAProxy's user; it still runs as the image's own `haproxy` user, but only because the image says so.

## Development

```sh
bin/setup                   # the pinned tools in .venv, the collections, and the roles it uses
.venv/bin/yamllint .
.venv/bin/ansible-lint
.venv/bin/molecule test     # a host with Docker inside and a client outside it: needs Docker
```

Molecule runs a Debian 13 host with Docker inside, with two stub backends on networks of their own, and a client
outside the host that reaches the router through its published port, as a client on the internet does. The tests
cover:
- routes by exact name, by wildcard, in any case, and a name that only ends like a wildcard;
- the route without names, for unknown names and none, with the client's real address through the PROXY protocol;
- a backend down when the router starts, then found; its `haproxy_server_status` going to 0 when it stops and back to 1
  when it starts again; and found again when it is recreated under a new address;
- a new route applied by a reload that keeps a held connection open, without a restart;
- unknown names refused without a route without names;
- a reload a run left undone, done by the next run;
- a configuration HAProxy refuses failing the run with HAProxy's reason, the one in force still serving;
- a network that does not exist, a bad name and names given as one string, refused;
- the router's fixed address, its default route, its user, and its metrics;
- its connection limit, a connection that does not begin TLS closed after 5 seconds, and one address's share: one
  more from it closed at once while another address is served;
- too few connections refused;
- the router healthy at the end, never restarted or killed for its memory, with the memory limit that follows from
  its connections;
- the router started again after a crash that follows a reload, and its backends still found after Docker restarts;
- check mode on a fresh host and on a converged one, and idempotence.

## License

MIT
