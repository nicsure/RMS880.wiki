# Remote Protocol Overview

Remote Mode uses a **datagram-based packet protocol**. Communication is **unacknowledged** (except for PING), meaning packets are not guaranteed to arrive and are not retried.

Once Remote Mode is active:

- The radio **no longer responds** to normal serial commands
- Storage read/write operations are disabled
- Only Remote protocol packets are processed

---

# Session Control

## START (HOST → RADIO)

Begins a remote control session.

**Bytes:** `0xAA, 0x51`

Note: It is advisable to perform a BAUD rate change to a faster speed before starting a remote session.
- See: `Technical Information → Serial Protocol → Change BAUD`

## PING (Bidirectional)

To keep the remote session alive, the HOST should send a ping byte **once per second**.

**Bytes:** `0xAA`

The RADIO replies with the same byte (`0xAA`). This keeps both directions active and prevents timeouts.

- If the HOST stops sending pings, the RADIO will terminate Remote Mode after a few seconds.
- The HOST should terminate Remote Mode if ping replies from the RADIO stop arriving.



## EXIT (HOST → RADIO)

Terminates Remote Mode and returns the radio to normal operation.

**Byte:** `0x52`

---

# Display Update Packets (RADIO → HOST)

These packets instruct the HOST to update the remote display.

## TEXT Packet

Instructs the HOST to draw a text string.

| Field | Description |
|---|---|
| `0x55` | Packet signature |
| `0x01` | Packet type |
| 1 byte (unsigned) | X coordinate |
| 2 bytes (unsigned, little-endian) | Y coordinate |
| 2 bytes (unsigned, little-endian) | Background color (RGB565) |
| 2 bytes (unsigned, little-endian) | Foreground color (RGB565) |
| Variable | Null-terminated ASCII text |
| 1 byte (unsigned) | Additive packet checksum |


## RECT Packet

Instructs the HOST to draw a filled rectangle.

| Field | Description |
|---|---|
| `0x55` | Packet signature |
| `0x02` | Packet type |
| 1 byte (unsigned) | X coordinate |
| 2 bytes (unsigned, little-endian) | Y coordinate |
| 1 byte (unsigned) | Rectangle width |
| 2 bytes (unsigned, little-endian) | Rectangle height |
| 2 bytes (unsigned, little-endian) | Rectangle color (RGB565) |
| 1 byte (unsigned) | Additive packet checksum |

## LED Packet

Updates the graphical representation of the radio’s status LED.

| Field | Description |
|---|---|
| `0x55` | Packet signature |
| `0x03` | Packet type |
| 1 byte (unsigned) | LED status * |
| 1 byte (unsigned) | Additive packet checksum |

* LED Status Values
  - `0x00` : LED off (black)
  - `0x01` : Green LED
  - `0x02` : Red LED
  - `0x03` : Green + Red (yellow)

---

# Key Input Packets (HOST → RADIO)

These single-byte packets simulate keypad and button events on the radio.

| Value | Action |
|---|---|
| `0x00` | Keypad 0 pressed |
| `0x01` | Keypad 1 pressed |
| `0x02` | Keypad 2 pressed |
| `0x03` | Keypad 3 pressed |
| `0x04` | Keypad 4 pressed |
| `0x05` | Keypad 5 pressed |
| `0x06` | Keypad 6 pressed |
| `0x07` | Keypad 7 pressed |
| `0x08` | Keypad 8 pressed |
| `0x09` | Keypad 9 pressed |
| `0x0A` | GREEN pressed |
| `0x0B` | UP pressed |
| `0x0C` | DOWN pressed |
| `0x0D` | RED pressed |
| `0x0E` | `*` pressed |
| `0x0F` | `#` pressed |
| `0x10` | Side button S1 pressed |
| `0x11` | Side button S2 pressed |
| `0x12` | Emergency button pressed |
| `0x13` | PTT pressed |
| `0xFE` | PTT released (explicit) |
| `0xFF` | Any key released (except PTT) |
