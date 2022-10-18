### Data Types

| Type | Size (Bytes) | Structure | Description |
|---|---|---|---|
| Byte | 1 |||
| Int | 4 |||
| Float | 4 |||
| List&lt;Type&gt; | $\text{Type.Size} \times \text{n} + 1$ | `[n: Byte, Type, ...]` | Indeterminate length. `n` is the number of elements in the list. |
| Position | 8 | `[x: Int, y: Int]` ||
| Rectangle | 16 | `[Position, Position]` ||
| GameStage | 1 | `[Byte]` | Pre-match: 0; First half: 1; Second half: 2. |
| GameStatus | 1 | `[Byte]` | Standby: 0; Running: 1. |
| ChargingPile | 8 | `[position: Position]` ||
| Barrier | 16 | `[Rectangle]` ||
| Order | 28 | `[departure_position: Position, destination_position: Position, delivery_time_limit: Int, commission: Float, order_id: Int]` | If no order is generated, order_id is -1. |

### Packet Structure

In a packet, the first 6 bytes are the header and the later bytes are the data.

| Byte | Description |
|---|---|
| 0 to 5 | The header of the packet |
| 6 to N+6 | The data of the packet. N is the length of the data. |

#### Header

There are 6 bytes in the header as explained below:

* The 1st byte is the packet ID, which indicates what type the packet is.

* The 2nd to 5th bytes are a Int, the number of bytes of the data.

* The 6th byte is the XOR checksum byte of the data, which can be calculated by the program below:

```c
char CalculateChecksum(const char data[], int count) {
  char checksum = 0;
  for (int i = 0; i < count; ++i) {
    checksum ^= source[i];
  }
  return checksum;
}
```

If the calculated checksum doesn't match the checksum provided by the header, the packet should be dropped to prevent unexpected exceptions.

| Byte | Type | Description |
|---|---|---|
| 0 | Byte | The packet ID |
| 1 to 4 | Int | The number of bytes of the data (N) |
| 5 | Byte | The checksum of the data |

#### Data

There are various types of packets.

* Get game information

| Packet ID | Send From | Field Name | Field Type | Description |
|---|---|---|---|---|
| 0x00 | Slave ||||

| Packet ID | Send From | Field Name | Field Type | Description |
|---|---|---|---|---|
| 0x01 | Host | Game Stage | GameStage ||
||| Barrier List | List&lt;Barrier&gt; ||
||| Game Half Duration | Int | The duration of the half of game in milliseconds. For pre-match, this field is always 0. |
||| Own Side's Charging Pile List | List&lt;ChargingPile&gt; ||
||| Opponent's Charging Pile List | List&lt;ChargingPile&gt; ||

* Set a charging pile

| Packet ID | Send From | Field Name | Field Type | Notes |
|---|---|---|---|---|
| 0x02 | Slave ||||

* Get status

| Packet ID | Send From | Field Name | Field Type | Notes |
|---|---|---|---|---|
| 0x05 | Host | Game Status | GameStatus ||
||| Game Time | Int ||
||| Score | Float ||
||| Vehicle Position | Position ||
||| Remaining Distance | Int | The distance the vehicle can still go. |
||| Order In Delivery List | List&lt;Order&gt; ||
||| Latest Pending Order | Order | The latest generated order that is pending for taking. |

### Communication Details

The gap between ticks is not fixed, depending on the refresh rate of the host.

* When the slave sends **Packet 0x00** to the host, the host will respond with **Packet 0x01** the next tick.
* The slave can always send **Packet 0x02** to the host, but the host will not respond anyway.
* The host sends **Packet 0x05** to the slave every tick.

> Warning: The slave should ONLY process the packet IDs listed below and DROP other packets, for there are some other packet IDs for debugging not listed.

> Warning: The host will not overwrite the packet generated last tick but not completely sent. Meanwhile, the host will drop packets if the slave send too frequently.