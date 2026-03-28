# FlowLayoutPanel

[← Back to Control Inventory](Control-Inventory)

## Summary

Represents a control that positions its children in a sequential layout.

## Example

```csharp
var layout = new FlowLayoutPanel();
layout.Controls.Add(new Button { Text = "One" });
layout.Controls.Add(new Button { Text = "Two" });
```

## Documented Properties

| Name | Summary |
|---|---|
| `FlowDirection` | Gets or sets a value indicating which direction the control's children should be positioned. |
| `LayoutEngine` | _No XML summary yet._ |
| `WrapContents` | Gets or sets a value indicating if the control's children should wrap to new lines if more space is needed. |

## Documented Methods

| Name | Summary |
|---|---|
| `#ctor` | Initializes a new instance of the FlowLayoutPanel class. |
| `GetFlowBreak` | Gets a value indicating if a flow break has been set for the specified control. |
| `SetFlowBreak` | Sets a flow break for the specified control. |

## Documented Events

_No documented members yet._

## Notes

- This page was generated from the public XML documentation of `ModernFormsNext`.
- Base members inherited from `Control`, `ScrollableControl`, `WindowBase`, or other parent types may not all be repeated here.
