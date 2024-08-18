This wiki contains research on Ubisoft's Game Service SDK, its protocols and architecture, aiming to enable online service emulation for legacy titles.

## Services

| Service | Protocol(s) | Description |
|:-:|:-:|:-:|
| GSConnect | HTTP | Online service configuration |
| NAT | [SRP](/michal-kapala/gsconnect/wiki/SRP) | Connectivity over NAT |
| IRC | unknown (TCP) | In-game chat  |
| [Router](/michal-kapala/gsconnect/wiki/Router-service) | [GSM](/michal-kapala/gsconnect/wiki/Message) (TCP) | Game data |
| [CD-Key](/michal-kapala/gsconnect/wiki/CD%E2%80%90Key-service) | CDKM (UDP) | Auth and key validation |
| Proxy | unknown | Ladder scores and persistent data |

## Network protocols

| Protocol | Description |
|:-:|:-:|
| [SRP](/michal-kapala/gsconnect/wiki/SRP) | Low-level protocol implementing reliability-like features on top of UDP |
| CD-Key messages | Used by [CD-Key](/michal-kapala/gsconnect/wiki/CD%E2%80%90Key-service) service; [DataList](/michal-kapala/gsconnect/wiki/Data-types#cldatalist)-based |
| [GS messages](/michal-kapala/gsconnect/wiki/Message) | Used by [router](/michal-kapala/gsconnect/wiki/Router-service) service; [DataList](/michal-kapala/gsconnect/wiki/Data-types#cldatalist)-based |

## Games
Unverified list of titles that may depend on GS is available [here](https://gist.github.com/Joshhhuaaa/94579e63e52eea8c8d2a90f6f8a53b34).
