# Dungeons Guide protocol

The messages the Dungeons Guide mod and server exchange (protobuf). Both build from these files:

- server: a git submodule at `proto/src/main/proto`
- mod: add it the same way and generate classes with your own protobuf version

`dungeonsguide/v3/realtime.proto`: the realtime WebSocket (`wss://api.dungeons.guide/v3/ws`), binary
`ClientEvent` / `ServerEvent` messages.

Changing a message: keep field numbers, never reuse a removed one, and add new fields as optional, so older
mods and servers keep working.
