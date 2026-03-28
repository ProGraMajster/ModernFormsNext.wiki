# NumericUpDown

[← Back to Control Inventory](Control-Inventory)

## Summary

Represents a control that displays a numeric value and allows the user to increment, decrement, or manually edit the value.

## Example

```csharp
var numeric = new NumericUpDown
{
    Value = 10
};
```

## Documented Properties

| Name | Summary |
|---|---|
| `AllowDecimalValues` | Gets or sets a value indicating whether decimal values are allowed. When set to , is forced to zero. |
| `AllowManualEdit` | Gets or sets a value indicating whether the text editor can be manually modified. Spinner buttons remain functional even when this property is . |
| `AutoIncrement` | Gets or sets a value indicating whether the increment value is automatically derived from . |
| `DecimalPlaces` | Gets or sets the number of decimal places displayed by the control. A value greater than zero automatically enables decimal values. |
| `DefaultSize` | Gets the default size of the control. |
| `DownButtonBounds` | Gets the bounds of the down button. |
| `DownButtonHovered` | Gets a value indicating whether the down button is hovered. |
| `DownButtonPressed` | Gets a value indicating whether the down button is pressed. |
| `Increment` | Gets or sets the amount by which the value is incremented or decremented. Setting this property disables automatic increment calculation. |
| `Maximum` | Gets or sets the maximum allowed value. |
| `Minimum` | Gets or sets the minimum allowed value. |
| `ReadOnly` | Gets or sets a value indicating whether the embedded editor is read-only. Spinner buttons remain functional even when this property is . |
| `Style` | Gets the style for this control instance. |
| `StyleHover` | Gets the hover style for this control instance. |
| `Text` | Gets or sets the textual representation of the current value. Assigning text attempts to parse and apply the value. |
| `TextBounds` | Gets the bounds of the text area. |
| `ThousandsSeparator` | Gets or sets a value indicating whether group separators are shown. |
| `UpButtonBounds` | Gets the bounds of the up button. |
| `UpButtonHovered` | Gets a value indicating whether the up button is hovered. |
| `UpButtonPressed` | Gets a value indicating whether the up button is pressed. |
| `Value` | Gets or sets the current numeric value. |

## Documented Methods

| Name | Summary |
|---|---|
| `#ctor` | Initializes a new instance of the class. |
| `DownButton` | Decreases the current value. |
| `OnDeselected` | Validates the current text when the control is deselected. |
| `OnKeyDown` | Handles keyboard commands such as Up and Down at the control level. |
| `OnMouseDown` | Handles spinner button press state. |
| `OnMouseLeave` | Clears hover and pressed states when the mouse leaves the control. |
| `OnMouseMove` | Updates spinner hover state. |
| `OnMouseUp` | Applies increment or decrement on mouse release. |
| `OnMouseWheel` | Handles mouse wheel input to increment or decrement the value. |
| `OnPaint` | Paints the control using the registered renderer. |
| `OnSizeChanged` | Updates the embedded editor bounds when the control is resized. |
| `OnValueChanged` | Raises the event. |
| `OnValueCommitted` | Raises the event. |
| `UpButton` | Increases the current value. |

## Documented Events

| Name | Summary |
|---|---|
| `ValueChanged` | Occurs when the property changes. |
| `ValueCommitted` | Occurs when the user explicitly commits the value, such as by pressing Enter or when the editor loses selection. |

## Notes

- This page was generated from the public XML documentation of `ModernFormsNext`.
- Base members inherited from `Control`, `ScrollableControl`, `WindowBase`, or other parent types may not all be repeated here.
