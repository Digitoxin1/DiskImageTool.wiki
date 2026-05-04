# Save All Prompt

![Save All Prompt Dialog](assets/Save-All-Dialog.png)

The **Save All Prompt** dialog is shown when a workspace-wide action needs a
per-image answer and allows the user to decide once for all remaining images
rather than being prompted separately for each one.

---

## How to Open

The dialog is not opened directly from the menu. It is used by bulk commands
such as **Save All** and **Close All** when one or more images have unsaved
modifications or otherwise need confirmation.

---

## Overview

The dialog displays a short caption (provided by the caller) describing the
specific question being asked for the current image, such as whether to save
pending modifications.

Five buttons are available:

- **Yes**  
  Apply the action for this image only.
- **No**  
  Skip the action for this image only.
- **Yes to All**  
  Apply the action for this image and every subsequent image affected by the
  same bulk command, without prompting again.
- **No to All**  
  Skip the action for this image and every subsequent image, without
  prompting again.
- **Cancel**  
  Abort the entire bulk operation. Any images that were already processed
  before **Cancel** was clicked retain the results of their prompts; any
  remaining images are untouched.

A question-mark icon is drawn next to the caption to indicate that a decision
is required.

---

## Notes

- The dialog is modal; the user must choose one of the five options before
  the bulk command continues.
- This dialog is a general-purpose multi-button prompt; its exact wording
  depends on the command that invoked it.
