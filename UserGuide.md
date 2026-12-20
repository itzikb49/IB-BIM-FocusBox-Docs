---
layout: default
title: "Focus Box — User Guide"
---

[← Back to Home](index.md)

<p align="center">
  <img src="Images/IB-BIM_200X200.png" alt="IB-BIM Logo" width="120">
</p>

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. Installation](#2-installation)
- [3. The Focus Box Button](#3-the-focus-box-button)
- [4. Showing Elements in a Box](#4-showing-elements-in-a-box)
- [5. The Focus Box 3D View](#5-the-focus-box-3d-view)
- [6. Box Height: Default and Saved](#6-box-height-default-and-saved)
- [7. Setting Your Own Height](#7-setting-your-own-height)
- [8. Element IDs](#8-element-ids)
- [9. Grids on the Box Floor](#9-grids-on-the-box-floor)
- [10. Workshared Models](#10-workshared-models)
- [11. Messages](#11-messages)
- [12. Files and Log](#12-files-and-log)
- [13. Tips and Best Practices](#13-tips-and-best-practices)
- [14. Uninstallation](#14-uninstallation)

---

## 1. Overview

**Focus Box** shows the elements you select in a focused 3D box — in one click.

In a congested area — a ceiling full of ducts, pipes and cable trays — a plan or a section rarely tells the whole story.
Select the elements you are looking at, click **Focus Box**, and they open in a 3D view, inside a section box around them, zoomed to them.

- Works on elements of **this model** and of **linked models** (selected with **Tab**)
- With nothing selected, it finds elements by their **IDs** — for example from a clash report
- **Click again** to switch between a box around the selection and the **ceiling space** under the slab above
- **Your views are never changed** — Focus Box works in its own 3D view

<p align="center">
  <img src="Images/FocusBox_Store_01_Select_to_Box.png" alt="Select in plan, then Focus Box" width="900">
</p>

---

## 2. Installation

### From the Autodesk App Store

1. Visit the [Autodesk App Store](https://apps.autodesk.com/en/Publisher/PublisherHomepage?ID=47V2CLG9KMHPGAHB) and search for **Focus Box**
2. Download the installer
3. Close all running Revit instances
4. Run the installer and follow the prompts
5. Launch Revit

### Verifying Installation

After launching Revit, open the **IB-BIM Tools** tab. The **Focus Box** button is on the **Navigate** panel.

If the button does not appear:
- Ensure Revit was fully closed before installation
- Check that your Revit version is supported (2023–2027)
- Try restarting your computer

### Supported Versions

| Revit Version | Status |
|---------------|--------|
| Revit 2023 | ✅ Supported |
| Revit 2024 | ✅ Supported |
| Revit 2025 | ✅ Supported |
| Revit 2026 | ✅ Supported |
| Revit 2027 | ✅ Supported |

---

## 3. The Focus Box Button

Focus Box is **one button**: **IB-BIM Tools** tab → **Navigate** panel → **Focus Box**.

<p align="center">
  <img src="Images/FocusBox_Store_02_Ribbon.png" alt="The Focus Box button" width="800">
</p>

### The button label

The label shows the **box height in use** (see [section 6](#6-box-height-default-and-saved)):

| Label | Meaning |
|-------|---------|
| **Focus Box (Default)** | The box is around the selected elements |
| **Focus Box (Saved)** | The box is the ceiling space — measured from the level above |

The tooltip shows the same at its top ("Box height now: DEFAULT / SAVED").
Hold the mouse over the button a little longer for the full description and a picture of the switch.

<p align="center">
  <img src="Images/tooltip_default.png" alt="Tooltip - Default" width="330">
  &nbsp;&nbsp;
  <img src="Images/tooltip_saved.png" alt="Tooltip - Saved" width="330">
</p>

> 💡 To see the full tooltip at once: **File → Options → User Interface → Tooltip assistance: High**.

### Help

While the tooltip is shown, press **F1** — this user guide opens in your browser.

### Quick Access Toolbar and keyboard shortcut

Focus Box is the kind of command you use dozens of times a day:

- **Quick Access Toolbar:** right-click the Focus Box button → **Add to Quick Access Toolbar**
- **Keyboard shortcut:** **View** tab → **User Interface** → **Keyboard Shortcuts** → search **Focus Box** → assign keys

The Saved / Default label is shown on the Quick Access Toolbar too.

---

## 4. Showing Elements in a Box

1. **Select** the elements in any view — plan, ceiling plan, section, 3D or schedule
   - To pick an element **inside a linked model**, hover over it and press **Tab** until it is highlighted, then click
   - Mix freely: elements of the model and of any of its links can be selected together (**Ctrl** to add) — one box opens around all of them
2. Click **Focus Box**

Focus Box then:

- Opens its own 3D view, **"IB-BIM Focus Box"** (made the first time — see [section 5](#5-the-focus-box-3d-view))
- Sets the **section box** around the elements: a margin on every side, and the height of the mode in use ([section 6](#6-box-height-default-and-saved))
- **Zooms** to the elements
- Keeps the elements **selected**, so you see them highlighted in 3D

Select other elements — in any view, also in the Focus Box view itself — and click again: the same view, a new box.

> 💡 **After dragging the box** the section box itself is selected, not your elements. That is fine: clicking Focus Box in its view still works on the last elements.

### What can be shown

Any element with a 3D extent: ducts, pipes, fittings, equipment, walls, floors, ceilings, structural elements, families, and elements of linked models.
Elements with no 3D extent — a level, a view, a type — cannot be shown in a box.

### Undo

Each run is one Revit transaction named **"Focus Box"** — **Ctrl+Z** returns the previous box.

---

## 5. The Focus Box 3D View

Focus Box works in one 3D view of its own, **"IB-BIM Focus Box"**. It appears in the Project Browser like any 3D view:

<p align="center">
  <img src="Images/project_browser_focus_box_view.png" alt="The Focus Box view in the Project Browser" width="450">
</p>

### Your views are never changed

Focus Box never changes the section box, zoom or settings of **your** views.
So you can select elements in a 3D view that is already placed on a sheet, and click Focus Box without fear — that view stays as it is.

### Your settings stay

The view is made **once**, the first time you click Focus Box in a model:

- Isometric 3D view, detail level **Fine**
- **Scope boxes** and **levels** hidden — in a new 3D view they run far past a small box and spoil the view

From then on the view is **yours**: a view template, Visibility/Graphics, filters, visual style — set them once, and every next box keeps them.
Focus Box only sets the section box (and the grids on the box floor — [section 9](#9-grids-on-the-box-floor)).

> 💡 **Want to see the levels?** In the Focus Box view open **Visibility/Graphics (VV)** → **Annotation Categories** → tick **Levels**. Focus Box will not hide them again.
> Levels of **linked** models may not be cut by the section box — that depends on how the levels are set in the linked file (for example, levels tied to a scope box).

### Deleting the view

You may delete the view. The next click on Focus Box makes a new one, with the settings above.

---

## 6. Box Height: Default and Saved

Focus Box has two box heights. **Click Focus Box again on the same selection** — in the Focus Box view — to switch between them.
The last choice is kept for the next selections, also after Revit is closed.

<p align="center">
  <img src="Images/FocusBox_Store_03_Saved_Default.png" alt="Default and Saved" width="900">
</p>

### Default — a box around the selection

| Side | Margin |
|------|--------|
| Sides | 10% of the selection's largest dimension, at least **300 mm** |
| Above | **600 mm** above the highest selected element |
| Below | **1200 mm** below the lowest selected element |

The height margins do not grow with the width of the selection — a wide selection is not a tall one.
Default works anywhere: low elements, elements on the floor, shafts, models with no levels.

### Saved — the ceiling space

The box top and bottom are measured from the **level above the selected elements** — the slab over the ceiling space.
So the box shows the same ceiling space on every floor, whatever you select.

- **At first:** the top is at the level above, and the bottom is **1200 mm** below it
- **After you drag the box:** your own distances from the level above ([section 7](#7-setting-your-own-height))
- The sides keep the same margin as Default

### Always inside

In both modes the selected elements are **always inside the box**: if an element reaches beyond the Saved top or bottom (for example a pipe near the floor), the box grows to hold it, with at least 50 mm to spare.

### The level above

Focus Box finds the level the selected elements stand on, and the next level above it.
If some levels are marked **Building Story**, only those are used — so reference levels (for example a "top of ceiling" level) are skipped.

If there is **no level above** (for example on the roof), the Saved height cannot be used there: the Default box is shown, and switching shows a message.

---

## 7. Setting Your Own Height

1. Show some elements with Focus Box
2. In the Focus Box view, **drag the arrow on the top or bottom face of the box** — for example the top to just below the slab, the bottom to the suspended ceiling
3. That's it: the height is saved **as soon as you release the box**, and the button changes to **Focus Box (Saved)**

The new distances from the level above are used for **every next selection, on every floor**.
Drag again at any time to set a new height. Only the height is learned — the sides keep their automatic margin.

The first time, a message explains this (it is shown once):

<p align="center">
  <img src="Images/hint_height_remembered_in_view.png" alt="Box height remembered" width="700">
</p>

### Good to know

- **Ctrl+Z** on a drag returns the box, but keeps the saved height
- Dragging the **sides** of the box is not saved — the next box has the automatic side margin again
- The next click on the **same selection** switches to Default; click once more to return to your height

---

## 8. Element IDs

Click Focus Box with **nothing selected** — a window asks which elements:

<p align="center">
  <img src="Images/ids_window_filled.png" alt="The element IDs window" width="480">
</p>

**Help** at the top right of the window (or **F1**) opens this chapter of the user guide.

1. Paste the element IDs
2. Keep **Also look in the linked models** ticked to find elements of linked models too
3. Click **Show**

<p align="center">
  <img src="Images/FocusBox_Store_04_Element_IDs.png" alt="Element IDs to a box" width="900">
</p>

### Accepted formats

| Input | Example |
|-------|---------|
| Comma separated | `452311, 452312, 452313` |
| Spaces or one per line | `452311 452312` |
| Lines of a clash report | `Element ID: 452311` · `id 452311` — only the numbers after "id" are taken |

The IDs can come from any tool that reports them — a Navisworks clash report, Revit's Interference Check, an issue list, a schedule, another add-in.

### Filled in from the clipboard

If the clipboard holds element IDs when the window opens (numbers of 4 digits or more, or report lines with "id"), they are filled in for you.
Replace or clear them as needed. **Show** is available once there are IDs in the box.

### IDs not found

If some IDs are not found, the box is made around the ones that were, and a message lists the rest.
If none is found:

<p align="center">
  <img src="Images/message_ids_not_found.png" alt="None of these IDs was found" width="450">
</p>

Check that the ID belongs to this model or to one of its **loaded** links, and that **Also look in the linked models** is ticked.

---

## 9. Grids on the Box Floor

The grids of the level the elements stand on are shown on the **bottom of the box** — to see at once where you are in the building.
This is most useful with element IDs, when you do not know yet where the elements are.

### Turning it on or off

The choice is in the element IDs window: **Grids on the box floor** (on by default).
It is kept for every box — also for boxes from a selection. To change it, click Focus Box with nothing selected, change the tick, and click **Show** or **Cancel** — the choice is kept either way.

### When the grids do not appear

If the Focus Box view has a **view template** that hides grids, Focus Box cannot show them, and says so.
Show Grids in that template, or remove the template from the view (**Properties → View Template → None**) — the view keeps all the template's settings as its own.

---

## 10. Workshared Models

In a workshared model every user gets **a view of their own**: **"IB-BIM Focus Box - &lt;user name&gt;"**, like Revit's own "{3D - user name}".
So users of the same central model never move each other's box, and never wait for each other's view.

If a view is in use by another user (for example a view from an older version, before views were per user), Focus Box says so — ask them to synchronize with central.

---

## 11. Messages

| Message | Meaning |
|---------|---------|
| **Box height remembered** | The first height you dragged was saved — shown once ([section 7](#7-setting-your-own-height)) |
| **None of these IDs was found** | No element with these IDs in this model or its loaded links ([section 8](#8-element-ids)) |
| **N element(s) shown. Not found: M** | Some IDs were found and shown; the rest are listed |
| **There is no level above these elements** | The Saved height needs a level above; here only Default can be used |
| **Grids could not be shown** | A view template or Visibility/Graphics hides grids in the Focus Box view ([section 9](#9-grids-on-the-box-floor)) |
| **The view ... is in use by another user** | Workshared: ask them to synchronize with central ([section 10](#10-workshared-models)) |
| **The box could not be made around these elements** | An unexpected error — details are in the log ([section 12](#12-files-and-log)) |

---

## 12. Files and Log

Focus Box stores **nothing in your model** except its own 3D view.
Its settings are kept per Windows user:

```
%LOCALAPPDATA%\IB-BIM\FocusBox\BoxMemory.xml
```

| Kept | |
|------|---|
| Box height mode | Saved or Default |
| Saved height | Top and bottom, as distances below the level above |
| Grids on the box floor | On or off |
| Last selection | Per model — so a click right after opening the model knows which elements the box is for |

Deleting the file returns Focus Box to its first-run state.

Next to it, `Analytics.xml` counts the boxes you made — only so that, after a week of use, Focus Box can ask **once** whether you would rate it on the App Store
("Maybe later" asks again after 2 days; "No thanks" twice, and it never asks again). It stays on your computer and is never sent anywhere.

### Updates

Once a week (not in the first Revit session after installing), Focus Box checks in the background whether a newer version is on the App Store — it only reads a small public file and sends nothing.
If there is one, a message tells you at the end of your next Focus Box run: **Download** opens the App Store page, **Not Now** closes it.

### Log

For troubleshooting, Focus Box writes a log:

```
%LOCALAPPDATA%\IB-BIM\FocusBox\Logs\FocusBox.log
```

It holds every run of the current Revit session, and starts again when Revit starts.
When you report a problem, please attach it.

---

## 13. Tips and Best Practices

- **Keep it at hand.** Right-click the button → **Add to Quick Access Toolbar** — Focus Box is then one click away on every tab, not only on IB-BIM Tools
- **Put it on a key.** **View → User Interface → Keyboard Shortcuts** → search **Focus Box** → assign keys: "show me this in 3D" is one key away
- **Set the view once.** Give the Focus Box view the visual style, filters and visibility you like — every next box keeps them
- **Set your ceiling space once.** On a typical floor, drag the box top to just under the slab and the bottom to the suspended ceiling — then switch to Saved anywhere in the building
- **Clash reports:** copy the element IDs of a clash, click Focus Box with nothing selected — the IDs are already filled in
- **Linked models:** press **Tab** to pick an element inside a link, then Focus Box
- **Mark building stories.** If your model has reference levels between floors, mark the real floors as **Building Story** — the Saved height then always measures from the slab above

---

## 14. Uninstallation

### Via Windows Settings
1. Open **Settings → Apps** (or **Control Panel → Programs and Features**)
2. Find **Focus Box** and click **Uninstall**
3. Restart Revit

### Via Autodesk App Store
Use the Autodesk App Store desktop app to manage and remove installed add-ins.

The settings file and the log (in `%LOCALAPPDATA%\IB-BIM\FocusBox\`) can be deleted by hand.
The **"IB-BIM Focus Box"** views stay in your models until you delete them.

---

<p align="center">
  <strong>© 2026 IB-BIM. All rights reserved.</strong><br>
  <a href="https://github.com/itzikb49">GitHub</a> ·
  <a href="https://apps.autodesk.com/en/Publisher/PublisherHomepage?ID=47V2CLG9KMHPGAHB">Autodesk App Store</a>
</p>
