# HyperDHT for Blood

The native package includes connection payloads, authenticated Noise IK sessions and a persistent IPv4 RPC peer. Build inside the Quince workspace with sibling packages at the paths in package.blood.

Use `Node.bind` with a concrete local IPv4 address. Call `bootstrap` with an explicit seed and a predicate restricting the permitted addresses. Drive `poll` regularly while idle. The blocking `call`, `lookup` and `publish` helpers continue serving requests while waiting on a single transaction. Use `set_deadline` with an absolute monotonic nanosecond time to bound a whole query sequence. Zero restores per-request timeouts only. Call `Node.close` once.

Signed peer records bind the command, target, receiver, token and published peer data. `PeerCache` serves FIND_PEER, LOOKUP, ANNOUNCE and UNANNOUNCE, authenticates updates, caps stored relay addresses at three and supports single-use refresh commitments. Defaults are 65,536 entries with 20-minute lazy expiry and deterministic selection of up to 20 results. The node rotates address tokens every 7.5 seconds.

The isolated test network uses explicit endpoints and static node addresses. Address changes behind NAT, public DHT participation, persistence of the routing table and general mutable or immutable storage are outside the verified behavior. See Quince's interop/dht and interop/noise for live tests against the JavaScript implementation.
