# base-package-swarm

The swarm protocol: a host's peer management, a swarm made with its master, peers deployed into it and registered.

Listed by the haicc mrepo, used on a host: `swarm/create` makes a swarm
at a position with its master and its lookup db; `swarm/deploy` deploys
a peer below it, brings it into service and registers it; `swarm/status`
says who is registered and active; `swarm/leave` takes a peer out. The
peers are the cell, `haiccing/base-component-peer`; what they run is
theirs (`base-package-rns`).

## Links

- [create](modules/pear-full-square/mrepo-base-swarm/external/create/)
- [deploy](modules/pear-full-square/mrepo-base-swarm/external/deploy/)
- [status](modules/pear-full-square/mrepo-base-swarm/external/status/)
- [leave](modules/pear-full-square/mrepo-base-swarm/external/leave/)
- [types](types/)
- [howto](howto/)
- [test](test/)
- [test-reports](test-reports/)
- [modules](modules/)

## Config

The `swarm` protocol's, in `protocol.js`; each action at a position
below `main`.

| action | at | arguments |
|---|---|---|
| `create` | the swarm's position, `swarms/swarm-1` | a lease in seconds, 15 when none |
| `deploy` | a peer's position below a swarm, `swarms/swarm-1/peer-1` | none |
| `status` | the swarm's position | none |
| `leave` | a peer's position | none |

## Authority

The host is the active authority over the swarms it creates: it deploys
their peers and registers them, each level registering what it created.
One host, one master a swarm.

## Not built

- A swarm removed as a whole: its peers leave one by one, then its
  master is torn down (`boot/teardown`) and its node deleted
  (`crud/delete`).
- A peer on another machine, or in a container; a second master; a peer
  joining a swarm another host created.

## Releases

- **Released with the peer component, in the same pass**: it deploys
  `haiccing/base-component-peer`; released alone, against a manifest
  that names the component it replaced (`base-component-node`),
  `swarm/create` fails, not in the store nor the sources.
- **An existing swarm torn down first**: a peer's persisted names
  changed with the rename to peers (`rns/peer.json`, the lookup db's
  role `peer`, the key named `peer`), so a swarm made before does not
  carry over; no upgrade in place.

## Package

- `protocol.js`: the `swarm` protocol, its config and its actions, from
  `mrepo-base-swarm`.
- `main.js`: the dispatcher, the bundle's main, generated.
