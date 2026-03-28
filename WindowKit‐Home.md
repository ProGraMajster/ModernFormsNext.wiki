# ModernFormsNext.WindowKit

WindowKit is the platform abstraction layer of ModernFormsNext.

It is responsible for:
- window management
- input handling (mouse, keyboard, touch)
- threading (Dispatcher)
- file system access (storage)
- rendering integration (Skia)

---

## Overview

WindowKit separates UI from platform-specific implementations.

```text
ModernFormsNext (UI)
    ↓
WindowKit (abstraction)
    ↓
Platform backend (Windows / Linux / etc.)
```

---

## Core Areas

- Windows & TopLevel
- Threading
- Input
- Storage
- Rendering
- Geometry

---

## Goal

Provide a fast, flexible and platform-independent foundation for UI.
