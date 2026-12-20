---
layout: default
title: "Focus Box — FAQ"
---

[← Back to Home](index.md)

## ❓ Frequently Asked Questions

<p align="center">
  <img src="Images/IB-BIM_200X200.png" alt="IB-BIM Logo" width="100">
</p>

---

## Table of Contents

- [General](#general)
- [The Box](#the-box)
- [Element IDs](#element-ids)
- [The 3D View](#the-3d-view)
- [Troubleshooting](#troubleshooting)
- [Data and Privacy](#data-and-privacy)

---

## General

### What is Focus Box?

A one-button Revit add-in: select elements, click Focus Box, and they open in a 3D view inside a section box around them, zoomed to them.
It also works on elements of linked models, and on element IDs pasted from a clash report.

### How is it different from Revit's "Selection Box"?

Revit's Selection Box (BX) sets the section box of a 3D view around the selection — but not for elements of a linked model: pick one with Tab, and Selection Box is greyed out. And it uses the view you are in, if that is a 3D view, and otherwise the default {3D} view. So it overwrites the section box of your own 3D views (also views placed on sheets), and of the default 3D view the whole team shares. And it often leaves the view zoomed out.

Focus Box:

- Never changes **your** 3D views — it works in its own view (one per user in workshared models), which keeps your visibility settings
- **Zooms** straight to the elements
- **Remembers the box height** you set once — every next box, on every floor, opens with the same ceiling space, instead of dragging the box again each time
- Works on elements of **linked models** (picked with Tab) — also mixed with the model's own elements in one selection — and on **element IDs**
- Switches to the **ceiling space** with one more click, and **remembers the height** you set
- Shows the **grids on the box floor**, so you know where you are

### Is it free?

Yes. Focus Box is a free app on the Autodesk App Store.

### Where is the button?

**IB-BIM Tools** tab → **Navigate** panel → **Focus Box**. You can add it to the Quick Access Toolbar and give it a keyboard shortcut — see the [User Guide](UserGuide.md#3-the-focus-box-button).

---

## The Box

### What do "Saved" and "Default" on the button mean?

They show the box height in use. **Default** is a box around the selection; **Saved** is the ceiling space, measured from the level above. Click Focus Box again on the same selection to switch. See [Box Height](UserGuide.md#6-box-height-default-and-saved).

### I dragged the box top. What happens now?

The height is saved at once, measured from the level above the elements, and the button shows **Saved**. Every next selection, on every floor, gets the same ceiling space.

### I selected a pipe near the floor and the box went down to it. Why?

The selected elements are always inside the box. If an element is below the Saved bottom, the box grows to hold it. For low elements, Default is usually the better choice — click again to switch.

### Clicking again does not switch. Why?

The switch works on the **same selection**, in the **Focus Box view**. If you selected other elements, or clicked from another view, Focus Box shows the new selection in the mode in use instead.

### The message says there is no level above. What does it mean?

The Saved height is measured from the level above the elements. On the roof, or in a model with no levels above, only the Default box can be used.

### The box measures from a reference level, not from the slab. How do I fix it?

Mark the real floor levels as **Building Story** (level properties). When any level is marked, Focus Box uses only those.

---

## Element IDs

### Where do I get element IDs?

From a clash report (for example Navisworks), a review comment, a warning, or another tool. In Revit: **Manage → Inquiry → IDs of Selection**.

### Which formats are accepted?

Any separator — commas, spaces, one per line. Lines of a report with "id 452311" or "Element ID: 452311" work too: only the numbers after "id" are taken.

### The IDs were already in the window. Why?

If the clipboard holds element IDs when the window opens, they are filled in for you. Replace or clear them as needed.

### Some IDs were not found.

They may belong to a link that is not loaded, or to a model that is not linked here. Make sure **Also look in the linked models** is ticked. Elements with no 3D extent (a level, a view, a type) cannot be shown in a box.

---

## The 3D View

### Does Focus Box change my views?

No. It works only in its own view, **"IB-BIM Focus Box"**. Your views, also those on sheets, are never changed.

### Can I change how the Focus Box view looks?

Yes — it is a regular 3D view. Set its visual style, filters, Visibility/Graphics or a view template once; every next box keeps them.

### Why are the levels hidden in the Focus Box view?

In a new 3D view, levels run far past a small box. Focus Box hides them once, when it makes the view. To see them: **VV → Annotation Categories → Levels**.

### Can I delete the view?

Yes. The next click makes a new one.

### We work in a workshared model. Do we share one view?

No. Each user gets a view of their own, "IB-BIM Focus Box - &lt;user name&gt;", so you never move each other's box.

---

## Troubleshooting

### The grids are not shown on the box floor.

Check that **Grids on the box floor** is ticked (click Focus Box with nothing selected to see the option). If the Focus Box view has a view template that hides grids, show Grids in the template or remove the template from the view.

### The button disappeared from the Quick Access Toolbar.

If Revit started once without loading the add-in (for example during an update), Revit may remove it from the Quick Access Toolbar. Right-click the button on the IB-BIM Tools tab → **Add to Quick Access Toolbar**.

### How do I go back to the first-run state?

Close Revit and delete `%LOCALAPPDATA%\IB-BIM\FocusBox\BoxMemory.xml`.

### Where is the log?

`%LOCALAPPDATA%\IB-BIM\FocusBox\Logs\FocusBox.log` — it holds the runs of the current Revit session. Please attach it when you report a problem.

---

## Data and Privacy

### Does Focus Box send any data?

No. Focus Box sends no data about you or your models.
Once a week it reads a small public file from GitHub (`version.json` of the FocusBox-Updates repository) to see whether a newer version is on the App Store — that is all it downloads, and without an internet connection it simply skips the check.

### Focus Box said an update is available.

A newer version is on the Autodesk App Store. **Download** opens its page; **Not Now** closes the message — it is shown again only after the next weekly check.

### What does it store?

In your model: only its own 3D view. On your computer: its settings (box height, mode, grids choice, last selection per model) and a count of the boxes you made (for the one-time rating question) in `%LOCALAPPDATA%\IB-BIM\FocusBox\`.

### Focus Box asked me to rate it. Will it ask again?

It asks once, after a week of use. "Maybe later" asks again after 2 days; after "No thanks" twice, or after you rated it, it never asks again.

See the [IB-BIM Privacy Policy](https://itzikb49.github.io/ib-bim-privacy/).

---

<p align="center">
  <strong>© 2026 IB-BIM. All rights reserved.</strong><br>
  <a href="https://github.com/itzikb49">GitHub</a> ·
  <a href="https://apps.autodesk.com/en/Publisher/PublisherHomepage?ID=47V2CLG9KMHPGAHB">Autodesk App Store</a>
</p>
