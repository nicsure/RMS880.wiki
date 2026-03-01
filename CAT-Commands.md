# CAT Commands

## Overview

**CAT (Computer Aided Transceiver)** allows a radio to be remotely controlled by a host machine over a serial connection using structured command/response messages.

This is distinct from the **Remote** tab of the RMS, which functions as a screen and keypad mirroring system. CAT operates using a command-driven control paradigm instead.

## Connection and framing

Commands are sent as plain text at **38,400 baud** over the standard programming interface and **must** be terminated with a `<CR>` (carriage return, ASCII 13).

## Responses and prompt

Each command returns a text response that is one of the following:

- an **error**
- an **acknowledgement**
- a **reply** to a query

Responses are terminated with `<CR><LF>` (ASCII 13, 10) and followed by the command prompt:

`cmd: `

Each command described below documents its expected responses.

## Communication check

Sending a single `<CR>` with no command returns only the prompt:

`cmd: `

Implementations are encouraged to do this to confirm valid communication before sending commands.

---

> ⚠️ Note: The list below documents all currently available CAT commands.  
> Additional commands may be introduced in future revisions based on user requests.

## RX Frequency

**Command Format:**  
`F [MMMM.KKKHH]`

Sets or queries the currently active VFO's **receive frequency**.

### Setting the RX Frequency

- If the VFO is in **Channel** or **Group** mode, the selected pre-programmed channel’s RX frequency will be permanently updated to the specified value.
- The **TX frequency automatically follows** the RX frequency and preserves any configured offset.
- The frequency **must** be supplied in the exact format shown.
- Leading and trailing zeros are required.
- Invalid input will return a "Invalid Frequency" reply.

**Example:**

```
F 0435.54600
```

Sets the VFO receive frequency to **435.54600 MHz**.

### Querying the RX Frequency

To query the active VFO receive frequency, send:

```
F
```

The radio will return the current receive frequency in the same format used for setting.

---

## TX Frequency

**Command Format:**  
`T [MMMM.KKKHH]`

Sets or queries the currently active VFO's **transmit frequency**.

### Setting the TX Frequency

- If the VFO is in **Channel** or **Group** mode, the selected pre-programmed channel’s TX frequency will be permanently updated.
- The frequency **must** be supplied in the exact format shown.
- Leading and trailing zeros are required.
- Invalid input will return a "Invalid Frequency" reply.

**Example:**

```
T 0443.12350
```

Sets the VFO transmit frequency to **443.12350 MHz**.

### Querying the TX Frequency

To query the active VFO transmit frequency, send:

```
T
```

The radio will return the current transmit frequency in the same format used for setting.

---

## Active VFO

**Command Format:**  
`V [1,2,3 or A,B,C]`

Sets or queries the currently active VFO.

### Setting the Active VFO

The active VFO may be selected using either numeric or letter identifiers:

- `1` or `A` → VFO-A  
- `2` or `B` → VFO-B  
- `3` or `C` → VFO-C  

**Examples:**

```
V 2
```

Switches to **VFO-B**.

```
V A
```

Switches to **VFO-A**.

### Querying the Active VFO

To query the currently active VFO, send:

```
V
```

**Example response:**

```
V 3
```

Indicates that **VFO-C** is currently active.

---

## Active VFO Mode

**Command Format:**  
`M [0,1,2 or V,C,G]`

Sets or queries the operating mode of the currently active VFO.

### Setting the mode

The active VFO's mode may be set using either numeric or letter identifiers:

- `0` or `V` → Frequency Mode  
- `1` or `C` → Channel Mode  
- `2` or `G` → Group Mode

**Examples:**

```
M 2
```

Sets the active VFO to Group Mode.

```
M V
```

Sets the active VFO to Frequency Mode.

### Querying the Active VFO's Mode

To query the currently active VFO's operating mode, send:

```
M
```

**Example response:**

```
M 1
```

Indicates that the active VFO is currently in Channel Mode.

---

## Active VFO Channel Number

**Command Format:**  
`C [001 to 999]`

Sets or queries the channel number of the currently active VFO.  
This command functions only when the VFO is in Channel Mode or Group Mode.  
If the VFO is in Frequency Mode, the response will be the error message `Invalid Mode`.  
If the specified channel number is not programmed, the nearest valid channel will be selected.  
When in Group Mode, the specified channel must belong to the currently selected group; otherwise, the nearest channel within that group will be selected.

### Setting the Channel Number

The active VFO’s channel may be set using a three-digit number with leading zeros.

**Examples:**

```
C 007
```

Sets the active VFO to Channel 7.

```
C 172
```

Sets the active VFO to Channel 172.

### Querying the Active VFO's Channel

To query the currently active VFO’s channel number, send:

```
C
```

**Example response:**

```
C 094
```

Indicates that the active VFO is currently set to Channel 94.

---

## Active VFO Group

**Command Format:**  
`G [A to Z]`

Sets or queries the group of the currently active VFO.  
This command functions only when the VFO is operating in Group Mode.  
If the VFO is in Frequency Mode or Channel Mode, the response will be the error message `Invalid Mode`.  
If the specified group letter is not programmed, the nearest valid group will be selected.

### Setting the Group Letter

The active VFO’s group may be set using a single letter from `A` to `Z`.

**Example:**

```
G H
```

Sets the active VFO to Group H.

### Querying the Active VFO's Group

To query the currently active VFO’s group, send:

```
G
```

**Example response:**

```
G B
```

Indicates that the active VFO is currently set to Group B.
