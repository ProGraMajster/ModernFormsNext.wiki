# TrackBar

[← Back to Control Inventory](Control-Inventory)

## Summary

Represents a custom painted TrackBar control.

## Example

```csharp
var trackBar = new TrackBar
{
    Minimum = 0,
    Maximum = 100
};
```

## Documented Properties

| Name | Summary |
|---|---|
| `AutoSize` | Gets or sets whether the control automatically keeps its thickness appropriate for the current orientation. |
| `DefaultSize` | _No XML summary yet._ |
| `LargeChange` | Gets or sets the amount by which the value changes when PageUp/PageDown is used. |
| `Maximum` | Gets or sets the maximum value of the TrackBar. |
| `Minimum` | Gets or sets the minimum value of the TrackBar. |
| `Orientation` | Gets or sets the orientation of the TrackBar. |
| `SmallChange` | Gets or sets the amount by which the value changes using the arrow keys. |
| `Style` | _No XML summary yet._ |
| `TickFrequency` | Gets or sets the spacing between tick marks in value units. |
| `TickStyle` | Gets or sets where tick marks are drawn. |
| `Value` | Gets or sets the current value of the TrackBar. |

## Documented Methods

| Name | Summary |
|---|---|
| `#ctor` | Initializes a new instance of the TrackBar class. |
| `GetPreferredSize` | _No XML summary yet._ |
| `OnKeyDown` | _No XML summary yet._ |
| `OnMouseDown` | _No XML summary yet._ |
| `OnMouseLeave` | _No XML summary yet._ |
| `OnMouseMove` | _No XML summary yet._ |
| `OnMouseUp` | _No XML summary yet._ |
| `OnMouseWheel` | _No XML summary yet._ |
| `OnPaint` | _No XML summary yet._ |
| `OnScroll` | Raises the Scroll event. |
| `OnSizeChanged` | _No XML summary yet._ |
| `OnValueChanged` | Raises the ValueChanged event. |
| `SetBoundsCore` | _No XML summary yet._ |

## Documented Events

| Name | Summary |
|---|---|
| `Scroll` | Raised when the TrackBar is scrolled. |
| `ValueChanged` | Raised when the Value of the TrackBar changes. |

## Notes

- This page was generated from the public XML documentation of `ModernFormsNext`.
- Base members inherited from `Control`, `ScrollableControl`, `WindowBase`, or other parent types may not all be repeated here.
