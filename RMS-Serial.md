## RMS Serial Ports & Baud Rate

Communication between the **RMS** and the radio occurs over a **serial programming cable**.  
Although the RT-880 includes a USB-C port, a standard USB-C to USB-A cable **only supports battery charging** and **cannot be used for data communication**.

A **USB cable specifically designed for the RT-880** is required. These are available from Radtel and various online marketplaces.  
Search for: `RT-880 Programming Cable`.

It is recommended to use cables with **quality chipsets**, such as **CH340**.  
Avoid cheaper cables using **Prolific** chipsets, as they are often unreliable.

---

### Note about Prolific and FTDI and why you should boycott their products.

Prolific and FTDI suffered from a counterfeiting problem. Their chips were copied and the market flooded with cheap counterfeit chips. Many of these chips found their way into legitimate products, manufacturers and fabs were often unaware they were purchasing fake chips. Prolific and FTDI responded by hobbling their drivers so that the driver would not function if it detected a counterfeit chip. FTDI even went a step further by deliberately destroying the chip when it detected it.

This is absolutely abhorrent behaviour, it created enormous problems and punished innocent consumers for matters beyond their control. Many consumers didn't even understand what was happening as their devices stopped working, and in some cases were even bricked.

Please do not reward corporate evil, avoid Prolific and FTDI.

[FTDI Gate on Hackaday](https://hackaday.com/tag/ftdi-gate/)  
[FTDI Scandal](https://www.elektroda.com/qa,ftdi-ft232-scandal-driver-bricking-2024.html)  

---

## Port / Baud Controls

The **bottom-right corner** of the RMS application window contains the serial configuration controls.  
These are labeled **`Port/Baud`** and consist of two drop-down selectors.

![text](https://github.com/nicsure/RMS880/blob/main/portbaud.jpg?raw=true)

---

## Port Dropdown

Displays all serial ports currently detected by your computer.

Select the port associated with your RT-880 programming cable.

If multiple ports are listed, an easy way to identify the correct one is:

1. Open the port dropdown  
2. Unplug the programming cable  
3. Note which port disappears  
4. Plug the cable back in and select that port  

---

## Baud Dropdown

Allows selection of the communication speed used between RMS and the radio.

Available baud rates range from:

- **38,400** up to **518,400**

The maximum reliable speed depends on:

- Cable quality  
- Radio tolerances  
- Computer hardware and drivers  

Some experimentation may be required to determine the fastest stable setting.

---

## Firmware Flashing Note

The configurable baud rate **does not apply to firmware flashing**.  
Firmware flashing always uses a **fixed baud rate of 115,200**.

---

## macOS Note

⚠ **Important for macOS users**

On macOS, **38,400 baud** is currently the **only reliable speed**.

Higher baud rates do not function correctly at this time. Investigation into the cause is ongoing.
