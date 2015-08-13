`tendermint/p2p` provides an abstraction around peer-to-peer communication.

## MConnection

Each peer has one `MConnection` (multiplex connection) instance.

> __multiplex__ *noun* a system or signal involving simultaneous transmission of
several messages along a single channel of communication.

Each `MConnection` handles message transmission on multiple abstract communication
`Channel`s.  Each channel has a globally unique byte id.
The byte id and the relative priorities of each `Channel` are configured upon
initialization of the connection.

There are two methods for sending messages: `Send(ChannelID, Message) -> bool` and `TrySend(ChannelID, Message) -> bool`.
`Send` is a blocking call that waits until `msg` is successfully queued
for the channel with the given `ChannelID`.  `TrySend` is a nonblocking call that returns `false` if the channel's queue is full.  The `Message` is serialized using the [wire protocol](Wire-Protocol).

## Channel
The channels of an `MConnection` are declared with a `ChannelDescriptor`.

The `ChannelDescriptor` is composed of:
- `ID (byte)`: ID of the channel unique per peer.
- `Priority (int)`: Relative priority of the available bandwidth to peer.  Lower is better.
- `SendQueueCapacity (int)`: Maximum number of message items to queue.  Beyond this limit, `TrySend` will do nothing but return `false`.

Channels have relative priorities, so they can be used to ensure fairness or liveness when used judiciously.

## Authenticated Encryption

See [[P2P-Authenticated-Encryption]].

## Switch

The `Switch` handles peer connections and exposes an API to receive incoming messages
on `Reactors`.  Each `Reactor` is responsible for handling incoming messages of one
or more `Channels`.  So while sending outgoing messages is typically performed on the peer,
incoming messages are received on the reactor.

```go
// Declare a MyReactor reactor that handles messages on MyChannelId.
type MyReactor struct{}

func (reactor MyReactor) GetChannels() []*ChannelDescriptor { ... }

func (reactor MyReactor) Receive(chId byte, peer *Peer, msgBytes []byte) {
    r, n, err := bytes.NewBuffer(msgBytes), new(int64), new(error)
    msgString := ReadString(r, n, err)
    fmt.Println(msgString)
}

...

switch := NewSwitch([]Reactor{MyReactor{}})

...

// Send a random message to all outbound connections
for _, peer := range switch.Peers().List() {
    if peer.IsOutbound() {
        peer.Send(MyChannelId, "Here's a random message")
    }
}
```

### PexReactor

A [`PEXReactor`](https://github.com/tendermint/tendermint/blob/develop/p2p/pex_reactor.go) reactor implementation is provided to automate peer discovery.