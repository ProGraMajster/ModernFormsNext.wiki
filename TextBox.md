# TextBox

[← Back to Control Inventory](Control-Inventory)

## Summary

Represents a TextBox control.

## Example

```csharp
var textBox = new TextBox
{
    Width = 220,
    Text = "Type here"
};
```

## Documented Properties

| Name | Summary |
|---|---|
| `DefaultPadding` | _No XML summary yet._ |
| `DefaultSize` | _No XML summary yet._ |
| `MaxLength` | Gets or sets a value indicating the maximum length of text the TextBox can hold. |
| `MultiLine` | Gets or sets a value indicating if the TextBox supports multiple lines of text. |
| `PasswordCharacter` | Gets or sets a character to display instead of the actual text. |
| `Placeholder` | Gets or sets text to display if the TextBox contains no text. |
| `ReadOnly` | Gets or sets a value indicating if the text can be edited. |
| `SelectionEnd` | Gets or sets a value indicating the end of the TextBox's selected text. |
| `SelectionStart` | Gets or sets a value indicating the start of the TextBox's selected text. |
| `Style` | _No XML summary yet._ |
| `Text` | _No XML summary yet._ |

## Documented Methods

| Name | Summary |
|---|---|
| `#ctor` | Initializes a new instance of the TextBox class. |
| `Copy` | Copies the selected text of the TextBox to the clipboard. |
| `Cut` | Copies the selected text of the TextBox to the clipboard and removes it from the TextBox. |
| `OnDeselected` | _No XML summary yet._ |
| `OnEnabledChanged` | _No XML summary yet._ |
| `OnKeyDown` | _No XML summary yet._ |
| `OnKeyPress` | _No XML summary yet._ |
| `OnMouseDown` | _No XML summary yet._ |
| `OnMouseMove` | _No XML summary yet._ |
| `OnMouseUp` | _No XML summary yet._ |
| `OnPaint` | _No XML summary yet._ |
| `OnParentChanged` | _No XML summary yet._ |
| `OnSizeChanged` | _No XML summary yet._ |
| `Paste` | Inserts any text on the clipboard into the TextBox. |
| `ScrollToCaret` | Scrolls the TextBox so that the caret is visible. |

## Documented Events

_No documented members yet._

## Notes

- This page was generated from the public XML documentation of `ModernFormsNext`.
- Base members inherited from `Control`, `ScrollableControl`, `WindowBase`, or other parent types may not all be repeated here.
