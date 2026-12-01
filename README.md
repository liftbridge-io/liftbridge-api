# Liftbridge API

This repository contains the public API definitions for
[Liftbridge](https://github.com/liftbridge-io/liftbridge). It is primarily
intended for Liftbridge client developers.

> **Moved.** From API v3 on, the API lives in the Liftbridge repository:
> [`api/api.proto`](https://github.com/liftbridge-io/liftbridge/blob/master/api/api.proto),
> with the generated Go code in the Go client module
> ([`github.com/liftbridge-io/liftbridge/client/v3/api`](https://github.com/liftbridge-io/liftbridge/tree/master/client/api))
> and the generated Python code in `api/py`. The v3 files here are kept for
> reference and won't be updated; `github.com/liftbridge-io/liftbridge-api/v3`
> was never tagged and is deprecated. v2 stays on the
> [`release-v2`](https://github.com/liftbridge-io/liftbridge-api/tree/release-v2)
> branch.

## Maintenance

This project is maintained by [Basekick Labs](https://github.com/Basekick-Labs), creators of [Arc](https://github.com/Basekick-Labs/arc).

## Installation

```go
go get github.com/liftbridge-io/liftbridge/client/v3@master
```

```go
import proto "github.com/liftbridge-io/liftbridge/client/v3/api"
```

## gRPC API

The client-facing gRPC API is defined in [api.proto](api.proto). Clients talk
to Liftbridge over gRPC only: Liftbridge runs NATS internally on every node
and doesn't expose it.

## v3

v3 removes what only made sense when clients shared a NATS cluster with
Liftbridge. Streams are identified by name alone.

- `CreateStreamRequest`: `subject` and `group` removed.
- `PublishRequest`: `ackInbox` removed (acks come back on the RPC).
- `PublishToSubject` removed.
- `Message`: `subject`, `replySubject`, `ackInbox`, `correlationId` and
  `ackPolicy` removed (they only existed because `Message` was also the
  publish format over NATS).
- `Ack`: `partitionSubject`, `msgSubject` and `ackInbox` removed; `partition`
  added.
- `StreamMetadata`: `subject` removed.

Removed field numbers are reserved.

### Compatibility

The protobuf package is still `proto`, so the gRPC service path is unchanged:
clients built on v2, in any language, keep working against a v3 server for
everything that still exists (streams by name, publishing, subscribing,
consumer groups, cursors). Fields a v2 client sends that v3 removed are
ignored, and `PublishToSubject` returns `Unimplemented`.

In Go, the v2 and v3 packages can't be linked into the same program (they
register the same protobuf file): move a program to v3 as a whole.

The generated Python code in `py/` needs `protobuf` 7.35.1 or later (it checks
the runtime version at import). The v2 Python code used APIs that protobuf
removed in 5.x.
