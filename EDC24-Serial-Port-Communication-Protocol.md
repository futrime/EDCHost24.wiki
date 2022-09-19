This is the EDC24 Serial Port Communication Protocol Documentation. Every message in the communication is appended with a 8-bit XOR checksum, which can be calculated by the program below:

```c
char GetChecksum(const char source[], int count) {
  char checksum = 0;
  for (int i = 0; i < count; ++i) {
    checksum ^= source[i];
  }
  return checksum;
}
```

Both the host and the slaves should calculate the checksum when sending and receiving messages. If the calculated checksum doesn't match the checksum appended to the message, the message should be dropped in order to prevent unexpected exceptions.

## Data Types

|  | Size (Bytes) | Range | Notes |
|---|---|---|---|
| Byte | 1 | 0 to 255 |  |
| Boolean | 1 | 0 or 1 | A Byte treated as boolean, 0 is false but anything greater then that is true |
| Int | 4 | -2147483648 to 2147483647 |  |
| Unsigned Int | 4 | 0 to 4294967295 |  |
| Double | 8 |  | A 64-bit double-precision number |

## Communication Process

_to be implemented_

## Messages

_to be implemented_