This wiki contains research on Ubisoft's Game Service SDK, its protocols and architecture, aiming to enable online service emulation for legacy titles.

## Services

| Service | Protocol(s) | Description |
|:-:|:-:|:-:|
| GSConnect | HTTP | Online service configuration |
| GSNAT | [SRP](/michal-kapala/gsconnect/wiki/SRP) | Connectivity over NAT |
| IRC | unknown (TCP) | In-game chat  |
| Router | unknown (TCP) | Game data |
| [GSCDKey](/michal-kapala/gsconnect/wiki/CD-Key-service) | CDKM (UDP) | Auth and key validation |
| Proxy | unknown | Ladder scores and persistent data |

## Network protocols

| Protocol | Description |
|:-:|:-:|
| [SRP](/michal-kapala/gsconnect/wiki/SRP) | Low-level protocol implementing reliability-like features on top of UDP |
