# RMS Operation Overview

The RMS is organized into a series of tabs, with each tab responsible for configuring a specific aspect of radio operation. You can work with each tab independently, adjusting only the settings you are interested in.

There is also a **Codeplug** tab, which allows you to combine many common configurations into a single file. This is useful for creating backups, sharing configurations, or moving a complete setup between radios.  
See: `RMS → Codeplug`

An important concept is that the RMS does **not** immediately apply changes to the radio. Instead, it maintains its own internal copy of the radio’s storage, think of this as a **working draft**.

As you change settings in the RMS, you are modifying this draft copy, not the radio itself. To apply those changes to the radio, you must explicitly write them.

---

# RMS Tabs – Common Controls

Most RMS tabs include the same four buttons. Understanding what these do will make using the RMS much easier.

## Load
Loads a previously saved `.csv` file into the RMS. This updates the RMS’s working copy and the on-screen settings, but **does not** change anything on the radio.

## Save
Creates a `.csv` file from the current RMS working copy. This is useful for backups or sharing settings. This action **does not** read anything from the radio.

## Read
Reads the relevant settings from the radio into the RMS. This synchronizes the RMS working copy with what is currently stored on the radio.

## Write
Writes the RMS working copy back to the radio. This is the step that actually applies your changes to the device.

---

# Common Tab Tasks

Here's some examples of common tasks you might perform with the RMS tabs.

## Backup of tab configuration
- Switch to the tab responsible for the settings you wish to backup.
- Click `Read` to synchronize the RMS to the radio.
- Click `Save` to create and save a `.csv` file to your computer.

## Restoring a tabs configuration from backup
- Switch to the tab responsible for the settings you wish to restore.
- Click `Load` and select the `.csv` file created previously.
- Click `Write` to apply the backup to the radio.



