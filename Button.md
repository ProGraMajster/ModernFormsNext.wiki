# Button

[← Back to Control Inventory](Control-Inventory)

## Summary

Represents a Button control.

## Example

```csharp
var button = new Button
{
    Text = "Click me",
    Size = new Size(120, 40)
};

button.Click += (s, e) => Console.WriteLine("Clicked");
```

## Documented Properties

| Name | Summary |
|---|---|
| `AutoEllipsis` | Gets or sets a value indicating if text will be truncated with an ellipsis if it cannot fully fit in the . |
| `AutoSizeMode` | Allows the control to optionally shrink when is . |
| `DefaultCursor` | _No XML summary yet._ |
| `DefaultSize` | _No XML summary yet._ |
| `DialogResult` | Gets or sets a value that is returned to the parent form when the button is clicked. |
| `Image` | Gets or sets the image displayed on the . |
| `ImageAlign` | Gets or sets the alignment of the image on the . |
| `ImageIndex` | Gets or sets the index of the image in the to display on the . |
| `ImageKey` | Gets or sets the key of the image in the to display on the . |
| `ImageList` | Gets or sets the that contains the image to display on the . |
| `Style` | _No XML summary yet._ |
| `StyleHover` | _No XML summary yet._ |
| `TextAlign` | Gets or sets the alignment of the text on the . |
| `TextImageRelation` | Gets or sets the alignment of the text relative to the image on the . |

## Documented Methods

| Name | Summary |
|---|---|
| `#ctor` | Initializes a new instance of the Button class. |
| `OnClick` | _No XML summary yet._ |
| `OnKeyUp` | _No XML summary yet._ |
| `OnPaint` | _No XML summary yet._ |
| `PerformClick` | Generates a Click event for the Button. |
| `ToString` | _No XML summary yet._ |

## Documented Events

_No documented members yet._

## Notes

- This page was generated from the public XML documentation of `ModernFormsNext`.
- Base members inherited from `Control`, `ScrollableControl`, `WindowBase`, or other parent types may not all be repeated here.
