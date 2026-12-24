# Direct HyperDHT connections in Blood

The direct client targets HyperDHT 6.29.0, DHT-RPC 6.26.2, UDX v1 and
@hyperswarm/secret-stream 6.9.1. See lib/router.js, lib/messages.js and
lib/connect.js for the JavaScript wire paths.

## Opening a connection

Call `direct_connect(seed, remote, peer, deadline_ns)` with a caller-owned
Ed25519 seed, the pinned responder's 32-byte Ed25519 public key, and a
`dht_rpc.Peer` containing an explicit numeric IPv4 endpoint. Wipe the seed
after use. All deadlines use absolute `std.sys.Clock.now()` nanoseconds.
The client owns one UDP socket. Defer `direct_close(move client)` to wipe
the secret stream and close the descriptor on every exit path.

The client sends PEER_HANDSHAKE to the BLAKE2b-256 hash of the pinned key.
It uses one random transaction ID and repeats the same Noise flight up to
twice at 250 ms intervals. It checks the response source, transaction ID,
envelope mode, Noise IK authentication, negotiated v1 features, and UDX
field widths. The socket transfers to UDX after the reply. Up to four
early datagrams for the local stream are retained during negotiation.
The client exposes `local_id`, `remote_id` and the authenticated `remote_key`.

## Exchanging records

- `direct_write(mut client, message)` queues one encrypted record. Check
  its boolean result. The send queue has a 256 KiB capacity shared by
  outstanding data, the opening frame, and the 20-byte per-record overhead.
- `direct_end(mut client)` finishes the write half after queued records.
- `direct_pump(mut client, mut messages, deadline_ns)` processes one
  nonblocking transport batch. It appends authenticated messages to a
  caller-owned `Vec<Vec<u8>>`. Consume messages promptly. Continue on
  `.Progress`, sleep briefly or wait for I/O on `.Idle`, and stop on
  `.Closed`. Keep pumping after local shutdown until both halves finish.
- On errors, release the client. `direct_close` performs local cleanup.
  A graceful close requires `direct_end` and pumping through `.Closed`.

This API handles a single peer per socket and a direct, reachable IPv4
route. It has no default bootstrap list, hostname resolution, NAT punching,
migration or relay fallback. Apply endpoint policy before connecting. The
crypto implementation and Blood runtime are experimental and unaudited.

## Connecting through a rendezvous node

`discovery_connect(seed, remote, local, bootstrap, deadline_ns, allow)` takes
the same keys plus local bind and trusted seed addresses as `dht_rpc.Peer`
values. `allow` filters every contacted peer, including bootstrap contacts
and the server in the relay reply. Use the same end-to-end deadline for the
lookup, handshake and subsequent I/O.

The client boots a temporary Node and sends FIND_PEER to the seed, then to
its bounded set of verified contacts if necessary. A record must contain
the requested public key and come from a node whose ID matches its UDP
source. The client sends PEER_HANDSHAKE through that node. The server
address in the forwarded reply must match an IPv4 address in the server's
authenticated Noise payload. Only that endpoint can advance the direct
UDX stream. `client.endpoint` identifies this endpoint.

The route uses one rendezvous hop and assumes both UDP endpoints are
directly reachable. The client advertises an open firewall. The server
must advertise the observed address in its Noise offer. This path does
not attempt NAT traversal or carry application data through the seed.

## Accepting one incoming connection

`direct_listen(local)` binds an IPv4 `dht_rpc.Peer`. Pass zero for an
ephemeral port and read `listener.port`. Either release the listener with
`direct_listener_close(move listener)`, or transfer it to
`direct_accept(move listener, seed, deadline_ns, allow, authorize)`.

The listener serves FIND_PEER for its own target, handles a direct
PEER_HANDSHAKE, filters each observed datagram source through `allow`,
and submits the Noise-authenticated 32-byte initiator identity to
`authorize`. A denied initiator receives an encrypted error and the accept
call fails with `.Rejected`. The caller owns and wipes the seed. The same
absolute deadline covers waiting, negotiation and authorization checks.

The accepted `DirectClient` has the same duplex record API as the initiator.
Read `remote_key` for the authenticated sender identity and call
`direct_eof(stream)` to check peer shutdown. A successful accept transfers
the socket to this one stream. On error the listener closes. Rebind the
same port for another peer after closing the previous stream.

To service other connections while waiting, put the listener in an
`Option<DirectListener>` and call `direct_accept_poll(mut waiting, seed,
deadline_ns, allow, authorize)`. A turn reads at most 16 datagrams.
On `.None` the listener remains in `waiting`. Success and failure consume
the listener. On cancellation close any remaining listener.

This single-connection listener does not publish an announcement or serve
overlapping clients. Keep pumping the accepted stream during socket handoff.
For up to one second, it replays the original direct handshake reply to
at most two byte-identical retries from the accepted UDP endpoint. Receiving
the first valid UDX packet ends replay early. Forwarded handshakes never
use this cache.

## Paired UDX streams

`direct_release` wipes the SecretStream and returns the bound UDP descriptor after a control stream finishes. Use `paired_connect` to open a second, independent encrypted session on a UDX pair. Each side must supply its local stream ID, the relay's assigned stream ID, the relay endpoint and the pinned end-to-end remote key. This mode frames the two IK flights on the reliable byte stream with a little-endian 16-bit length, limited to 4096 bytes. Extra bytes coalesced with the reply are passed to SecretStream, including any early application records. Both roles return the usual `DirectClient`.

This framing is for Blood peers. JavaScript peers use the standard direct or rendezvous handshake described above.

## Receiving through a rendezvous node

Call `announced_listen(seed, local, bootstrap, deadline_ns)` with a concrete
IPv4 interface address and a trusted persistent seed. Port zero selects
a free local port. The returned `AnnouncedListener.port` is ready only after
the seed has acknowledged a signed self-announcement. Both the token reply
and the announcement acknowledgment must report the bound local address
and port. The registration request uses an ephemeral sender ID policy.
The same nonblocking descriptor receives the handshake and carries UDX.

Transfer the listener to `announced_accept(move listener, seed, deadline_ns,
allow, authorize)` or release it with `announced_listener_close(move listener)`.
The receiver checks the seed's source endpoint, node ID and forwarded
destination. The forwarded initiator endpoint must pass `allow` and appear
in the authenticated Noise offer. The initiator public key must pass
`authorize`. The responder returns the verified local address in its own
Noise payload. The resulting `DirectClient` exchanges encrypted records
directly with the initiator.

This one-shot registration accepts a single routed connection. It has no
NAT mapping, automatic refresh or withdrawal. A subsequent registration
for the same key replaces the route at the seed. Otherwise the route
can persist at the seed until expiry.

## Maintained registrations and NAT negotiation

Use `Registry.new(bootstrap, public_key, refresh_ns)` to retain signed
registrations across sessions. Bind an IPv4 UDP descriptor once. Calls
borrow it and set it nonblocking. Each descriptor must have one reader.
Pass absolute `std.sys.Clock.now()` deadlines and an endpoint filter
covering the configured seeds, their referrals and the remote peer.

1. Call `registry.refresh(socket, seed, deadline_ns, allow)` on startup or
   after the local address changes. True means at least one signed ANNOUNCE
   was acknowledged. Each entry in `registry.relays` contains both the
   forwarding node and its observation of this socket's external mapping.
2. Call `registry.accept(socket, seed, move payload, deadline_ns, allow, authorize)`.
   It refreshes while waiting, keeps NAT mappings active with three-second
   pings, and authenticates a forwarded Noise IK offer before passing the
   initiator key to `authorize`. A timeout leaves the socket and registry
   available for another accept or graceful shutdown. Zero refresh interval
   selects five minutes. Explicit intervals are clamped to 50 ms through
   five minutes.
3. On the initiator, call `negotiate(socket, seed, remote, bootstrap, move payload,
   deadline_ns, allow)`. Discovery sends ephemeral FIND_PEER requests in
   parallel batches, verifies source, TID and node ID, and follows filtered
   referrals in XOR distance order. The walk bounds its queue at 128
   candidates, 48 requests and eight outstanding calls per walk. If a
   forwarding node holds a stale record, an unanswered handshake restarts
   discovery while retaining that node for referrals. Try at most three
   distinct forwarding nodes under one overall deadline. An authenticated
   rejection stops the operation. The responder must match the pinned key.
4. Both sides return a linear `Negotiated` with the authenticated remote
   key, the observed endpoints, the relay and the peer's Noise payload.
   The caller still owns the socket. For stable mappings advertise firewall
   2 and have the responder set `payload.holepunch` to an ID with empty
   relays. Accept fills in the current registered relays. Call
   `coordinated_punch(socket, h, local_public_key, local_id, deadline_ns)`
   on both ends. The ID is ignored on the initiator. While waiting for the
   first authenticated probe, the receiver can repeat its encrypted handshake
   reply twice within one second. The relay, transaction, target, observed
   endpoints and forwarded Noise offer must all match. Two secretbox rounds
   through the chosen relay verify token echoes before either peer issues
   a one-byte UDP probe. Only the authenticated endpoint is probed, at
   most ten times. Unknown and random mappings return false. A failed
   punch leaves the unsplit session available for a trusted relay.
5. For a confirmed route call `negotiated_open(move socket, move h, endpoint,
   deadline_ns)`. Otherwise finish the Noise session via the chosen relay
   and call `negotiated_wipe(move h)`, or wipe it and close the socket.
   After pumping a direct stream through closure, `direct_release(move client)`
   returns the original descriptor. Refresh if a long transfer interrupted
   maintenance. One descriptor serves one negotiated stream at a time.
6. On shutdown call `registry.withdraw(socket, seed, deadline_ns)` and close
   the socket. Withdrawal obtains fresh tokens and signs UNANNOUNCE for the
   active and recently attempted registrations. False indicates missing
   acknowledgments and permits a retry. The registry tracks up to nine
   attempts including its active routes. Unreachable retired routes outside
   this window expire on their forwarding nodes.

Wire references under HyperDHT 6.29.0 include `lib/announcer.js`,
`lib/secure-payload.js`, `lib/router.js`, `lib/connect.js` and `lib/server.js`.
