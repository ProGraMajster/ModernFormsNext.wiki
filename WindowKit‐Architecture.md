# Architecture

WindowKit acts as a bridge between UI and the operating system.

---

## Layers

UI Layer (ModernFormsNext)
↓
WindowKit (abstraction)
↓
Platform backend

---

## Flow

1. UI creates window
2. WindowKit creates platform implementation
3. Backend handles OS interaction
4. Events flow back to UI

---

## Key Concepts

- abstraction over platform
- unified input system
- dispatcher-based threading
- rendering via external engine (Skia)
