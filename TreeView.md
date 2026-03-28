# TreeView

[← Back to Control Inventory](Control-Inventory)

## Summary

Represents a TreeView control.

## Example

```csharp
var tree = new TreeView();
// Add items according to your tree model setup.
```

## Documented Properties

| Name | Summary |
|---|---|
| `DefaultSize` | _No XML summary yet._ |
| `DrawMode` | Gets or sets a value indicating who will perform the tree node painting. |
| `Items` | Gets the collection of items contained by this TreeView. |
| `SelectedItem` | Gets or sets the currently selected TreeViewItem. |
| `ShowDropdownGlyph` | Gets or sets a value indicating the drop down glyph should be shown. |
| `ShowItemImages` | Gets or sets a value indicating item images should be shown. |
| `Style` | _No XML summary yet._ |
| `VirtualMode` | Gets or sets a value indicating if TreeViewItem nodes will be resolved when expanded. |

## Documented Methods

| Name | Summary |
|---|---|
| `#ctor` | Initializes a new instance of the TreeView class. |
| `FindString` | Finds the index of the next item after startIndex that begins with the specified string. This search is case-insensitive. |
| `GetItemAtLocation` | Returns the TreeViewItem at the specified location. |
| `OnBeforeExpand` | Raises the BeforeExpand event. |
| `OnClick` | _No XML summary yet._ |
| `OnDoubleClick` | _No XML summary yet._ |
| `OnDrawNode` | Raises the event. |
| `OnItemSelected` | Raises the ItemSelected event. |
| `OnKeyDown` | _No XML summary yet._ |
| `OnMouseWheel` | _No XML summary yet._ |
| `OnPaint` | _No XML summary yet._ |
| `SetBoundsCore` | _No XML summary yet._ |

## Documented Events

| Name | Summary |
|---|---|
| `BeforeExpand` | Raised before a node is expanded. |
| `DrawNode` | Raised when TreeView needs an owner drawn node painted. |
| `ItemSelected` | Raised when an item is selected. |

## Notes

- This page was generated from the public XML documentation of `ModernFormsNext`.
- Base members inherited from `Control`, `ScrollableControl`, `WindowBase`, or other parent types may not all be repeated here.
