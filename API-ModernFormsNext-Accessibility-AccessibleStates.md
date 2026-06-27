# ModernFormsNext.Accessibility.AccessibleStates

## Fields

### `AlertHigh`

### `AlertLow`

### `AlertMedium`

### `Animated`

The object has a rapidly or constantly changing appearance. Graphics
             that are occasionally animated, but not always, should be defined as
             `ModernFormsNext.Accessibility.AccessibleRole.Graphic`|`ModernFormsNext.Accessibility.AccessibleStates.Animated`.
             This state should not be used to indicate that the object's location
             is changing.

### `Busy`

### `Checked`

### `Collapsed`

### `Default`

### `Expanded`

### `ExtSelectable`

Alters the selection so that all objects between the selection anchor,
             which is the object with the keyboard focus, and this object take on
             the anchor object's selection state. If the anchor object is not
             selected, the objects are removed from the selection. If the anchor
             object is selected, the selection is extended to include this object
             and all the objects in between. You can set the selection state by
             combining this flag with `ModernFormsNext.Accessibility.AccessibleSelection.AddSelection`
             or `ModernFormsNext.Accessibility.AccessibleSelection.RemoveSelection`. This flag does
             not change the focus or the selection anchor unless it is combined with
             `ModernFormsNext.Accessibility.AccessibleSelection.TakeFocus`. The behavior of
             `ModernFormsNext.Accessibility.AccessibleStates.ExtSelectable`|`ModernFormsNext.Accessibility.AccessibleSelection.TakeFocus`
             is equivalent to adding an item to a selection manually by holding down
             the SHIFT key and clicking an unselected object.
             This flag may not be combined with `ModernFormsNext.Accessibility.AccessibleSelection.TakeSelection`.

### `Floating`

### `Focusable`

### `Focused`

### `HasPopup`

### `HotTracked`

### `Indeterminate`

### `Invisible`

### `Linked`

### `Marqueed`

### `Mixed`

### `Moveable`

### `MultiSelectable`

### `None`

### `Offscreen`

### `Pressed`

### `Protected`

### `ReadOnly`

### `Selectable`

### `Selected`

### `SelfVoicing`

### `Sizeable`

### `Traversed`

### `Unavailable`

### `Valid`

