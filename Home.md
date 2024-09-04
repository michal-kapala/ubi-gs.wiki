This wiki contains research on Ubisoft's Game Service SDK, its protocols and architecture, aiming to enable online service emulation for legacy titles.

## Services

| Service | Protocol(s) | Description |
|:-:|:-:|:-:|
| GSConnect | HTTP | Online service configuration |
| NAT | [SRP](/michal-kapala/ubi-gs/wiki/SRP), [GSM](/michal-kapala/ubi-gs/wiki/Message) | NAT traversal |
| IRC | [IRC](https://en.wikipedia.org/wiki/IRC) | In-game chat  |
| [Router](/michal-kapala/ubi-gs/wiki/Router-service) | [GSM](/michal-kapala/ubi-gs/wiki/Message) | Service connectivity |
| [CD-Key](/michal-kapala/ubi-gs/wiki/CD%E2%80%90Key-service) | [CDKM](/michal-kapala/ubi-gs/wiki/CDKeyMessage) | Auth and key validation |
| Proxy | [GSM](/michal-kapala/ubi-gs/wiki/Message) | Ladder scores and persistent data |
| Lobby | [GSM](/michal-kapala/ubi-gs/wiki/Message) | Matchmaking |

## Games
Unverified list of titles that may depend on GS is available [here](https://gist.github.com/Joshhhuaaa/94579e63e52eea8c8d2a90f6f8a53b34).
