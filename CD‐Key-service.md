CD-Key service validated online key activation and authorized the game for online feature access.

## Protocol
Internally CD-Key service uses the following classes:
- `clDataList` for data serialization
- `clCDKeyMessage` (a wrapper for `clSimpleMessage`) for data encryption
- `CMessageBuffer` for message queueing

## Transaction
There are 5 request/response exchanges with the CD Key service:

1. Challenge
2. Key activation
3. Authorization
4. Validation
5. Player status

### Challenge Request

#### Request
```cpp
struct cdKeyActivationChallenge {
  unsigned char msgType;
  unsigned int size;
  unsigned char encDataList[16];
  unsigned short decryptBufSize;
};
```

#### Response
