# Generate Volume Serial Number

![Generate Volume Serial Number Dialog](assets/Volume-Serial-Number-Dialog.png)

The **Generate Volume Serial Number** dialog produces a 32-bit Volume Serial
Number from a user-supplied date and time, matching the way DOS originally
generates the serial when a disk is formatted.

---

## How to Open

The dialog is opened from the [[Edit Boot Sector|Dialog-Edit-Boot-Sector]]
dialog:

- Click the calendar icon next to the **Volume Serial Number** field.

---

## Overview

DOS derives a disk's Volume Serial Number from the system date and time at the
moment the disk is formatted. This dialog lets you reproduce the same
calculation from any date and time, which is useful when:

- Re-creating a disk that originally had a known format date.
- Matching a specific serial number for archival or test purposes.
- Producing a reproducible serial for disks built from templates.

The date and time default to the current system date and time; changing them
changes the serial that will be written back to the boot sector.

---

## Controls

### Date

A date picker that supplies the **date component** used for the serial.

### Time

A time picker that supplies the **time component** (hours, minutes, seconds).

### Milliseconds

A numeric input supplying the **millisecond component** of the time, allowing
finer control over the generated value than the standard time picker provides.

On open, this field defaults to the current system millisecond value.

---

## Buttons

### Ok

Calculates a new Volume Serial Number from the supplied date and time and
returns it to the caller. The serial is displayed in the Edit Boot Sector
dialog and may be committed to the image by saving the boot sector.

### Cancel

Closes the dialog without changing the Volume Serial Number.

---

## Notes

- The Volume Serial Number is only generated here; it is not written to the
  image until the surrounding Edit Boot Sector dialog is committed.
- This dialog does not display the resulting serial; switch back to the Edit
  Boot Sector dialog to see the computed value.
