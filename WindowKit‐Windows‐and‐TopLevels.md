# Windows & TopLevels

This module handles application windows.

---

## Interfaces

### IWindowBaseImpl
Basic window behavior:
- show / hide
- focus
- lifecycle

---

### ITopLevelImpl
Represents top-level window.

Handles:
- rendering surface
- input routing
- DPI

---

### IWindowImpl
Full window implementation.

Handles:
- resize
- state (minimized / maximized)
- title

---

## Notes

These interfaces must be implemented by platform backends.
