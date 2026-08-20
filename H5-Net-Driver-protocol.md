After a player joins a lobby, the game starts a listening thread for UDP packets from GS NAT service.

The hierarchy of handlers looks like this:
- `NUI::CMPWaitScreen` -> `*ClientLogic` -> `NUI::CMultiplayerGameInfoListener` -> `CMultiplayerInternal`
- `CMultiplayerInternal` initializes the listener's thread associated with `NNet::CNetDriver`
- `NNet::CNetDriver` uses `CLinksManager` as the direct abstraction above UDP socket

## Packets
The first byte is packet/request ID (range 0-10), then a specific payload follows.

The game can send a response back with 1B ID at the beginning too, but a different value.

Example response for request ID 1:
```
05 03 00 00 00 03 00 00 00
```
| Bytes | Meaning |
|--|--|
| `05` | Response ID |
| `03 00 00 00` | Unknown integer |
| `03 00 00 00` | Response 5's sub-ID (can be 3, 5, 7) |

## Purpose
It is unlikely this protocol is commonly used for client-server game data/P2P traffic exchanges, its function seems connectivity-related only.