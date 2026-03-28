# ComboBox

[← Back to Control Inventory](Control-Inventory)

## Summary

Represents a ComboBox control.

## Example

```csharp
var comboBox = new ComboBox();
comboBox.Items.Add("Item 1");
comboBox.Items.Add("Item 2");
comboBox.SelectedIndex = 0;
```

## Documented Properties

| Name | Summary |
|---|---|
| `DefaultCursor` | _No XML summary yet._ |
| `DefaultPadding` | _No XML summary yet._ |
| `DefaultSize` | _No XML summary yet._ |
| `DroppedDown` | Gets or sets whether the drop down portion of the ComboBox is currently shown. |
| `Items` | Gets the collection of items contained by this ComboBox. |
| `SelectedIndex` | Gets or sets the index of the currently selected item. Returns -1 if no item is selected. |
| `SelectedItem` | Gets or sets the currently selected item, if any. |
| `Style` | _No XML summary yet._ |

## Documented Methods

| Name | Summary |
|---|---|
| `#ctor` | Initializes a new instance of the ComboBox class. |
| `Dispose` | _No XML summary yet._ |
| `OnClick` | _No XML summary yet._ |
| `OnDeselected` | _No XML summary yet._ |
| `OnDropDownClosed` | Raises the DropDownOpened event. |
| `OnDropDownOpened` | Raises the DropDownOpened event. |
| `OnKeyUp` | _No XML summary yet._ |
| `OnPaint` | _No XML summary yet._ |
| `OnSelectedIndexChanged` | Raises the SelectedIndexChanged event. |

## Documented Events

| Name | Summary |
|---|---|
| `DropDownClosed` | Raised when the drop down portion of the ComboBox is closed. |
| `DropDownOpened` | Raised when the drop down portion of the ComboBox is opened. |
| `SelectedIndexChanged` | Raised when the value of the SelectedIndex property changes. |

## Notes

- This page was generated from the public XML documentation of `ModernFormsNext`.
- Base members inherited from `Control`, `ScrollableControl`, `WindowBase`, or other parent types may not all be repeated here.
