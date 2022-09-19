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

