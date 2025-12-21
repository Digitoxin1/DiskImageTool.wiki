# Directory and File Panel

![Directory and File Panel](assets/File-Panel.png)

The **Directory and File Panel** displays the contents of the active image’s filesystem.
It presents files and directories in a structured, sortable grid and provides visual
indicators for modification state, errors, and special conditions.

The view is read-only by default and updates automatically when the active image changes.

---

## Layout and Organization

Files are displayed in a tabular grid and are **grouped by directory**.

- The root directory is always shown and labeled **(Root)**
- Subdirectories are listed in the order they are enumerated in the image
- Each directory group displays:
  - The directory name
  - The number of entries it contains

### Directory Group Labels

Examples:

- **(Root) (112 entries)**
- **(Root) (112 entries, Additional Data)**
- **(Root) (112 entries, Boot Sector)**
- **(Root) (112 entries, Boot Sector, Additional Data)**

These labels indicate the presence of non-filesystem data, such as embedded boot
sector copies or other additional data stored within the directory area.

---

## Columns

All columns in the file view are **sortable**.

### Status

- Appears as the **leftmost column**
- Does not have a text header; the header contains a **checkbox**
- The checkbox acts as a **check / uncheck all toggle**
- File entries display:
  - A **#** if the file has been modified
  - Blank if the file is unmodified

This column provides a quick visual indicator of modification state.

---

### Name

- File name
- Displays the short (8.3) filename

---

### Ext

- File extension

---

### Size

- File size in bytes

---

### Last Written

- Last written (modified) date of the file

---

### Cluster

- Starting cluster number for the file

---

### Err

- Displays cluster chain errors when present
- Only shown if an error exists

Possible values:
- **CL** — Cross-linked cluster
- **CC** — Circular cluster chain

---

### Attrib

- Displays file attributes using single-letter flags:
  - **A** — Archive
  - **R** — Read-only
  - **S** — System
  - **H** — Hidden
  - **D** — Directory
  - **V** — Volume Label

Attributes are displayed as letters when set or **“-”** when not set.

Example:

A - - - - -

Indicates only the Archive attribute is set.

---

### CRC32

- CRC32 checksum of the file contents

---

### Created

- File creation date
- Column appears **only if at least one file in the image has a creation date**

---

### Last Accessed

- File last accessed date
- Column appears **only if at least one file in the image has a last accessed date**

---

### Long File Name

- Displays the long file name associated with the file
- Column appears **only if at least one long file name exists in the image**

---

## Sorting

- All columns are sortable
- Sorting applies within the current directory grouping
- Directory order remains fixed based on enumeration order in the image

---

## Notes

- The file view always reflects the **active image**
- Modification indicators are informational and do not imply saved changes
- Presence of additional data or boot sector copies does not imply corruption
- Column visibility adapts automatically based on filesystem features

---

## See Also

- [[UI Overview|UI-Overview]]
- [[Image Summary Panel|UI-Summary-Panel]]
- [[Checksums Panel|UI-Checksums-Panel]]

