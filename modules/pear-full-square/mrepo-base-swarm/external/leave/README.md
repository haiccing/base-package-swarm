# leave

Takes a peer out of its swarm's lookup db and tears it down.

## Signature

`leave(exec, { uri })`: requested as `swarm/leave <position>`, the
peer's.

## Returns

`{ left, mrepo }`: the position and the peer's unique URI.

What it does: `rns/leave . <unique URI>` at the master, then
`boot/teardown <position>`.

## Errors

- No peer deployed there: `no peer there`.
- The master: `it does not leave`.
- A step that failed: `the peer not taken out:` and the command's error.
