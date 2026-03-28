# DateTimePicker

[← Back to Control Inventory](Control-Inventory)

## Summary

Represents a control that allows the user to select a date and/or time value.

## Remarks

This implementation is designed for ModernFormsNext and does not depend on the native Win32 DateTimePicker control. The class contains the control state, input handling, layout calculations, and public API, while all drawing logic is delegated to .

## Example

```csharp
var picker = new DateTimePicker
{
    Value = DateTime.Now
};
```

## Documented Properties

| Name | Summary |
|---|---|
| `ButtonRectangle` | Gets the calculated rectangle of the right-side button area. |
| `CheckBoxRectangle` | Gets the calculated rectangle of the checkbox area. |
| `Checked` | Gets or sets a value indicating whether the control is checked. |
| `CustomFormat` | Gets or sets the custom format string used when is . |
| `DefaultSize` | Gets the default size of the control. |
| `DisplayText` | Gets the display text that should be rendered. |
| `Format` | Gets or sets the visual display format of the value. |
| `IsButtonHovered` | Gets a value indicating whether the mouse is hovering the right-side button. |
| `IsButtonPressed` | Gets a value indicating whether the right-side button is currently pressed. |
| `IsDropDownOpen` | Gets a value indicating whether the drop-down is currently open. |
| `MaxDate` | Gets or sets the maximum allowed date. |
| `MaximumDateTime` | Gets the maximum date supported by the current culture calendar and this control. |
| `MinDate` | Gets or sets the minimum allowed date. |
| `MinimumDateTime` | Gets the minimum date supported by the current culture calendar and this control. |
| `PopupWindow` | Gets the active popup window instance, if any. |
| `PreferredHeight` | Gets the preferred control height. |
| `ShowCheckBox` | Gets or sets a value indicating whether a checkbox should be shown on the left side. |
| `ShowUpDown` | Gets or sets a value indicating whether up/down buttons should be shown instead of a drop-down calendar button. |
| `Text` | Gets or sets the formatted text of the current value. |
| `TextRectangle` | Gets the calculated rectangle of the text area. |
| `Value` | Gets or sets the currently selected date/time value. |

## Documented Methods

| Name | Summary |
|---|---|
| `#ctor` | Initializes a new instance of the class. |
| `ApplyDropDownValue` | Applies a date selected from the popup calendar. |
| `CloseDropDown` | Closes the active drop-down popup, if one exists. |
| `EffectiveMaxDate` | Returns the effective maximum date after applying global supported limits. |
| `EffectiveMinDate` | Returns the effective minimum date after applying global supported limits. |
| `GetDisplayText` | Formats the current value as display text according to the selected format. |
| `HandleUpDownClick` | Handles a mouse click in the up/down button area. |
| `OnCloseUp` | Raises the event. |
| `OnDropDown` | Raises the event. |
| `OnFormatChanged` | Raises the event. |
| `OnKeyDown` | Handles keyboard input for value stepping, drop-down toggling, and checkbox toggling. |
| `OnMouseDown` | Handles mouse press interaction for the checkbox and right-side button. |
| `OnMouseLeave` | Clears hover state when the mouse leaves the control. |
| `OnMouseMove` | Updates hover state for the right-side button. |
| `OnMouseUp` | Handles mouse release interaction for the right-side button. |
| `OnMouseWheel` | Handles mouse wheel input to increment or decrement the current value. |
| `OnPaint` | Paints the control using the renderer registered in . |
| `OnResize` | Handles control resize and recalculates internal layout rectangles. |
| `OnValueChanged` | Raises the event. |
| `OnVisibleChanged` | Handles visibility changes. |
| `ResetValue` | Resets the internal value state to its default representation. |
| `StepCustom` | Adjusts the current value when is . |
| `StepValue` | Adjusts the current value according to the active display format. |
| `ToggleDropDown` | Opens or closes the drop-down part of the control. |
| `UpdateLayoutRects` | Updates the internal rectangles used for hit-testing and rendering. |

## Documented Events

| Name | Summary |
|---|---|
| `CloseUp` | Occurs when the drop-down part of the control is closed. |
| `DropDown` | Occurs when the drop-down part of the control is opened. |
| `FormatChanged` | Occurs when changes. |
| `ValueChanged` | Occurs when changes. |

## Notes

- This page was generated from the public XML documentation of `ModernFormsNext`.
- Base members inherited from `Control`, `ScrollableControl`, `WindowBase`, or other parent types may not all be repeated here.
