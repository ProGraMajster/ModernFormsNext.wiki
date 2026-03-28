# Ribbon

[← Back to Control Inventory](Control-Inventory)

## Summary

Represents a Ribbon control. Note the Ribbon control has not been fully developed, and probably does not contain enough functionality to be useful yet.

## Example

```csharp
var ribbon = new Ribbon();
// Add tabs and groups according to your app layout.
```

## Documented Properties

| Name | Summary |
|---|---|
| `DefaultSize` | _No XML summary yet._ |
| `SelectedTabPage` | Gets or sets the currently selected tab page. |
| `SelectedTabPageIndex` | Gets or sets the index of the currently selected tab page. This value will be -1 if there is not a selected tab page; |
| `ShowTabs` | Gets or sets a value indicating if the ribbon tabs are shown. |
| `Style` | _No XML summary yet._ |
| `TabPages` | Gets the collection of tab pages contained by this Ribbon. |

## Documented Methods

| Name | Summary |
|---|---|
| `#ctor` | Initializes a new instance of the Ribbon class. |
| `OnClick` | _No XML summary yet._ |
| `OnMouseLeave` | _No XML summary yet._ |
| `OnMouseMove` | _No XML summary yet._ |
| `OnPaint` | _No XML summary yet._ |
| `OnSelectedTabPageIndexChanged` | Raises the SelectedTabPageIndexChanged event. |

## Documented Events

| Name | Summary |
|---|---|
| `SelectedTabPageIndexChanged` | Raised when the value of the SelectedTabPageIndex property changes. |

## Notes

- This page was generated from the public XML documentation of `ModernFormsNext`.
- Base members inherited from `Control`, `ScrollableControl`, `WindowBase`, or other parent types may not all be repeated here.
