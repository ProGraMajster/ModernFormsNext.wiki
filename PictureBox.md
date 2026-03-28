# PictureBox

[← Back to Control Inventory](Control-Inventory)

## Summary

Represents a PictureBox control.

## Example

```csharp
var pictureBox = new PictureBox
{
    Size = new Size(128, 128)
};
```

## Documented Properties

| Name | Summary |
|---|---|
| `DefaultSize` | _No XML summary yet._ |
| `Image` | Gets or sets the image the PictureBox should display. |
| `ImageLocation` | Gets or sets the path or URL of the image the PictureBox should display. |
| `IsErrored` | Gets a value indicating the requested image could not be loaded. |
| `SizeMode` | Gets or sets a value indicated the sizing mode used. |

## Documented Methods

| Name | Summary |
|---|---|
| `#ctor` | Initializes a new instance of the PictureBox class. |
| `Load` | Loads the image at the specified path or URL and sets ImageLocation to it. |
| `OnPaint` | _No XML summary yet._ |
| `OnSizeModeChanged` | Raises the SizeModeChanged event. |

## Documented Events

| Name | Summary |
|---|---|
| `SizeModeChanged` | Raised when the value of the SizeMode property changes. |

## Notes

- This page was generated from the public XML documentation of `ModernFormsNext`.
- Base members inherited from `Control`, `ScrollableControl`, `WindowBase`, or other parent types may not all be repeated here.
