This is the EDC24 Serial Port Communication Protocol Documentation.

The first byte of every message is the packet ID, which indicates what type the packet is.

The second and the third byte of every message is the number of bytes of the data.

Every message in the communication is appended with a 8-bit XOR checksum, which can be calculated by the program below:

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

Therefore, every packet shares the identical structure as belows:

| Byte | Type | Notes |
|---|---|---|
| 0 | Byte | The packet ID |
| 1 and 2 | Int | The number of bytes (N) |
| 3 to N+2 |  | The data |
| N+3 | Byte | The checksum |

> Note: The slave should ONLY process the packet IDs listed below and DROP other packets, for there are some other packet IDs for debugging not listed.

## Data Types

| Type | Size (Bytes) | Range | Notes |
|---|---|---|---|
| Byte | 1 | 0 to 255 |  |
| Boolean | 1 | 0 or 1 | A Byte treated as boolean, 0 is false but anything greater then that is true |
| Int | 4 | -2147483648 to 2147483647 |  |
| Unsigned Int | 4 | 0 to 4294967295 |  |
| Double | 8 |  | A 64-bit double-precision number |
| Position | 8 | (0 to 254, 0 to 254) | A position vector containing two Ints |
| Array<Type> | (The size of the type) * (The number) + 2| An array, whose first two bytes are the number of elements in the array |

## Communication Process

_to be implemented_

## Messages

* Get site information

| Packet ID | Send From | Field Name | Field Type | Notes |
|---|---|---|---|---|
| 0x00 | Slave ||| None |

| Packet ID | Send From | Field Name | Field Type | Notes |
|---|---|---|---|---|
| 0x01 | Host | Obstacle Position List | Array<Position> | A list of the positions of obstacles |
||| Own Side's Charging Pile Position List | Array<Position> | A list of the positions of own side's charging piles |
||| Opponent's Charging Pile Position List | Array<Position> | A list of the positions of opponent's charging piles |

* Set a charging pile

| Packet ID | Send From | Field Name | Field Type | Notes |
|---|---|---|---|---|
| 0x02 | Slave | Charging Pile Position | Position | The position of the charging pile to set |

* Send status information

| Packet ID | Send From | Field Name | Field Type | Notes |
|---|---|---|---|---|
| 0x05 | Host | Vehicle Position | Position | A list of the position of the vehicle |
||| Departure Position List | Array<Position> | A list of the positions of the departures of the orders |
||| Destination Position List | Array<Position> | A list of the positions of the destinations of the orders, with the same number of items as the previous field |