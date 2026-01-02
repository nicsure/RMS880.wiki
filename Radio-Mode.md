# Radio Mode Overview

### Radio mode is the default state of the radio when first powered on, the classic “Walkie-Talkie” experience.

While Radio mode shares many similarities with other radio models and firmware, providing a familiar environment, there are some notable differences in how nicFW operates that may feel unfamiliar at first.

## Positions (VFOs)

The radio can operate on up to three frequencies or channels simultaneously. Historically, these “positions” are called VFOs (Variable Frequency Oscillators) and are labelled A, B, and C from top to bottom.

Each VFO can operate in its own independent mode.

### Operating Modes
* Frequency Mode  
In Frequency Mode, any valid frequency can be manually entered and used. This mode provides full flexibility for direct frequency operation.

* Channel Mode  
The radio can store up to 999 pre-programmed channels. Channel Mode provides access to these stored channels for quick selection and operation.

* Group Mode  
The pre-programmed channels can also be organized into groups (sometimes referred to as “zones” in other radios). Group Mode allows browsing and operating channels according to these groupings for easier management and navigation.


# Controls
## SP-RED
Switches the active position (VFO) between Frequency, Channel, and Group modes.
* To switch to Channel Mode, at least one pre-programmed channel must exist.
* To switch to Group Mode, at least one pre-programmed channel must be assigned to a group.

## SP-#
Cycles the active position (VFO) between A, B, and C.

> Important
> nicFW has historically used the above key combinations consistently across all supported radios.
However, the RT-880’s native firmware implements these functions in reverse. To accommodate this difference, a setting is provided to swap the behavior of SP-RED and SP-#.  
See: Main Menu → Advanced → #/Red Mode

## SP-GREEN
Opens the Main Menu.

## LP-GREEN
Opens the Function Menu.

## UP / DOWN
Behaviour depends on the active mode:
* Frequency Mode : Increases or decreases the active position’s frequency by the configured step size.
See: Main Menu → VFO → Step
* Channel Mode : Selects the next or previous pre-programmed channel.
* Group Mode : Selects the next or previous pre-programmed channel that is a member of the currently selected group.

## PTT
If transmission is permitted, begins transmitting on the selected frequency or channel.

## Numeric Keys (0–9)
(Note: 0 is not used for channel selection in Group Mode)
* Frequency Mode  
Begins entry of a new frequency. The first key pressed becomes the first digit; subsequent keys enter additional digits.  
Press * to enter a decimal point  
Press GREEN or # to confirm the entry  
Press RED to abort entry
* Channel Mode  
Begins entry of a channel number from 1 to 999.  
Press GREEN or # to confirm the selection.
* Group Mode
Functions the same as Channel Mode. If the entered channel is not a member of the selected group, the closest channel within that group will be selected instead.

## 0 and * (Group Mode Only)
Selects the previous or next group.