This is the EDC24 Serial Port Communication Protocol Documentation.

The 1st byte is the packet ID, which indicates what type the packet is.

The 2nd to 5th bytes are the number of bytes of the data.

The 6th byte is a XOR checksum byte, which can be calculated by the program below:

```c
char GetChecksum(const char source[], int count) {
  char checksum = 0;
  for (int i = 0; i < count; ++i) {
    checksum ^= source[i];
  }
  return checksum;
}
```

Both the host and the slaves should calculate the checksum of the data when sending and receiving messages. If the calculated checksum doesn't match the checksum in the message, the message should be dropped in order to prevent unexpected exceptions.

Therefore, every packet shares the identical structure as belows:

| Byte | Type | Notes |
|---|---|---|
| 0 | Byte | The packet ID |
| 1 to 4 | Unsigned Int | The number of bytes of the data (N) |
| 5 | Byte | The checksum of the data |
| 6 to N+5 |  | The data |

## Data Types

| Type | Size (Bytes) | Structure | Notes |
|---|---|---|---|
| Byte | 1 | `None` |  |
| Bool | 1 | `None` | A Byte treated as boolean, 0 is false but anything greater then that is true |
| Int | 4 | `None` |  |
| Unsigned Int | 4 | `None` |  |
| Double | 8 | `None` | A 64-bit double-precision number |
| List&lt;Type&gt; | $\text{Type.Size} \times \text{n} + 4$ | `[n: Int, Type, ...]` | Indeterminate length. `n` is the number of elements in the list. |
| Tuple&lt;Type, N&gt; | $\text{Type.Size} \times \text{N}$ | `[Type, ...]` | Fixed length |
| Position | 8 | `[x: Int, y: Int]` ||
| Rectangle | 16 | `[Position, Position]` ||
| ChargingPile | 8 | `[position: Position]` ||
| Obstacle | 16 | `[Rectangle]` ||
| Order | 25 | `[departure_position: Position, destination_position: Position, scheduled_time: Double, is_taken: Bool]` ||

## Communication Process

We consider 0.1s as a tick.

* When the slave sends **Packet 0x00** to the host, the host will respond with **Packet 0x01** the next tick.
* The slave can always send **Packet 0x02** to the host, but the host will not respond anyway.
* The host sends **Packet 0x05** to the slave per tick unless the slave sends **Packet 0x00** last tick.

> Warning: The slave should ONLY process the packet IDs listed below and DROP other packets, for there are some other packet IDs for debugging not listed.

## Messages

* Get site information

| Packet ID | Send From | Field Name | Field Type | Notes |
|---|---|---|---|---|
| 0x00 | Slave ||| None |

| Packet ID | Send From | Field Name | Field Type | Notes |
|---|---|---|---|---|
| 0x01 | Host | Obstacle List | List&lt;Obstacle&gt; | A list of obstacles |
||| Stage | Byte | 0: None; 1: First half; 2: Second half; 3: Overtime |
||| Duration | Double | The duration of the stage |
||| Own Side's Charging Pile List | List&lt;ChargingPile&gt; | A list of own side's charging piles |
||| Opponent's Charging Pile List | List&lt;ChargingPile&gt; | A list of opponent's charging piles |

* Set a charging pile

| Packet ID | Send From | Field Name | Field Type | Notes |
|---|---|---|---|---|
| 0x02 | Slave | Charging Pile | ChargingPile | The charging pile to set |

* Send status information

| Packet ID | Send From | Field Name | Field Type | Notes |
|---|---|---|---|---|
| 0x05 | Host | Status | Byte | 0: Standby; 1: In progress; 2: Paused |
||| Time | Double | The current time in a stage |
||| Score | Int | The score |
||| Vehicle Position | Position | A list of the position of the vehicle |
||| Mileage | Double | The distance left the vehicle can move |
||| Order List | List&lt;Order&gt; | A list of the orders |