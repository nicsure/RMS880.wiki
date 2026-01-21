# KISS Mode Overview

When **KISS Mode** is enabled, the radio operates as a **TTNC (Transceiver and Terminal Node Controller)**. This mode requires a serial connection to a host system using the standard programming cable and software capable of communicating via the **KISS protocol**.

See: [Main Menu → APRS → KISS Mode](https://github.com/nicsure/RMS880/wiki/APRS-Menu#kiss-mode)

---

# Operation

When KISS Mode is active, the radio’s display switches to a simplified layout showing:

- A text indicator confirming **KISS Mode** is active  
- The current **working frequency**

The working frequency may be changed by keying in a new frequency, using the same method as in [VFO Frequency Mode](https://github.com/nicsure/RMS880/wiki/Radio-Mode#vfo-modes).

Regardless of the setting configured in  
[Main Menu → APRS → Hear Tones](https://github.com/nicsure/RMS880/wiki/APRS-Menu#hear-tones),  
**no audible tones** are produced while operating in KISS Mode.

The LCD backlight may be turned off to preserve battery charge by pressing `#`

---

# Packet Handling

- Incoming **AX.25 packets** received on the working frequency are decoded by the radio and forwarded to the host system using standard **KISS encoding**
- The host system may send **KISS-encoded AX.25 packets** to the radio, which are then transmitted on the working frequency

The **transmit power level** used in KISS Mode is inherited from the VFO’s [TX Power](https://github.com/nicsure/RMS880/wiki/Channel-Menu#tx-power) setting at the moment KISS Mode is entered.

---

# Exiting KISS Mode

To exit KISS Mode and return to normal radio operation, press the **RED** key on the radio.
