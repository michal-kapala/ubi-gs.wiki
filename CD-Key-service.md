CD Key service validated online key activation and authorized the game for online feature access.

## Protocol
Internally `GSCDKey` service uses the following classes:
- `CMessageBuffer` for message queueing
- `clCDKeyMessage` (a wrapper for `clSimpleMessage`) for data encryption
- `clDataList` for data serialization

## Transaction
There are 5 request/response exchanges with the CD Key service:

1. Challenge
2. Key activation
3. Authorization
4. Validation
5. Player status
