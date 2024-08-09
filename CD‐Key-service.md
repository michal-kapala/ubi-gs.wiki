CD-Key service validated online key activation and authorized the game for online feature access.

## Protocol
Internally CD-Key service uses the following classes:
- `clDataList` for data serialization
- `clCDKeyMessage` (a wrapper for `clSimpleMessage`) for data encryption
- `CMessageBuffer` for message queueing

## Transaction
There are 5 request/response exchanges with the CD Key service:

1. [Challenge](#Challenge-request)
2. Key activation
3. Authorization
4. Validation
5. Player status

## Challenge Request
Initial handshake with the server.

### Request

#### Payload
```cpp
struct cdKeyActivationChallenge {
  unsigned char msgType;
  unsigned int size;
  unsigned char encDataList[16];
  unsigned short decryptBufSize;
};
```

Note:
1. `msgType` is 0xD3
2. `size` is big-endian
3. After decryption, the data list contains:
    - message ID (string)
    - hardcoded 1 value (string)
    - hardcoded 1 value (string)
    - empty data list

### Response
