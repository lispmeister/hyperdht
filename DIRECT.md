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
