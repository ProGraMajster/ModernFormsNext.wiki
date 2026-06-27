# ModernFormsNext.Accessibility.AccessibleEvents

## Fields

### `AcceleratorChange`

### `Create`

`EVENT_OBJECT_CREATE`
             Sent when an object has been created.
             The system sends this event for the following user interface elements:
             caret, header control, list-view control, tab control, toolbar control, tree view control,
             and window object. Server applications send this event for their accessible objects.

### `DefaultActionChange`

### `DescriptionChange`

### `Destroy`

`EVENT_OBJECT_DESTROY`
             Sent when an object has been destroyed.
             The system sends this event for the following user interface elements:
             caret, header control, list-view control, tab control, toolbar control, tree view control,
             and window object. Server applications send this event for their accessible objects.

### `Focus`

### `HelpChange`

### `Hide`

`EVENT_OBJECT_HIDE`
             Sent when an object is hidden.
             The system sends this event for the following user interface elements: caret and cursor.
             Server applications send this event for their accessible objects.
             When this event is generated for a parent object, all child objects are already hidden.
             Server applications do not send this event for the child objects.

### `LocationChange`

### `NameChange`

### `ParentChange`

### `Reorder`

`EVENT_OBJECT_REORDER`
             Sent when a container object has added, removed, or reordered its children.
             The system sends this event for the following user interface elements:
             header control, list-view control, toolbar control, and window object.
             Server applications send this event as appropriate for their accessible objects.

### `Selection`

### `SelectionAdd`

### `SelectionRemove`

### `SelectionWithin`

### `Show`

`EVENT_OBJECT_SHOW`
             Sent when a hidden object is shown.
             The system sends this event for the following user interface elements:
             caret, cursor, and window object. Server applications send this event for their accessible objects.
             Clients assume that when this event is sent by a parent object, all child objects are already displayed.
             Therefore, server applications do not send this event for the child objects.

### `StateChange`

### `SystemAlert`

`EVENT_SYSTEM_ALERT`
             Sent when an alert needs to be given to the user. MessageBoxes generate
             alerts for example.

### `SystemCaptureEnd`

`EVENT_SYSTEM_CAPTUREEND`
             Sent when a window releases the capture.

### `SystemCaptureStart`

`EVENT_SYSTEM_CAPTURESTART`
             Sent when a window takes the capture.

### `SystemContextHelpEnd`

`EVENT_SYSTEM_CONTEXTHELPEND`
             Sent when a window leaves context sensitive help mode.

### `SystemContextHelpStart`

`EVENT_SYSTEM_CONTEXTHELPSTART`
             Sent when a window enters context sensitive help mode.

### `SystemDialogEnd`

`EVENT_SYSTEM_DIALOGEND`
             Sent when a dialog just before it goes away.

### `SystemDialogStart`

`EVENT_SYSTEM_DIALOGSTART`
             Sent when a dialog comes up.

### `SystemDragDropEnd`

`EVENT_SYSTEM_DRAGDROPEND`
             Sent when a window leaves drag drop mode.

#### Remarks

is the matching start event.

              It is up to apps and OLE to generate this, since the system doesn't know.
              Like `EVENT_SYSTEM_SOUND`, it will be a while before this is prevalent.

### `SystemDragDropStart`

`EVENT_SYSTEM_DRAGDROPSTART`
             Sent when a window enters drag drop mode.

#### Remarks

is the matching end event.

              It is up to apps and OLE to generate this, since the system doesn't know.
              Like `EVENT_SYSTEM_SOUND`, it will be a while before this is prevalent.

### `SystemForeground`

`EVENT_SYSTEM_FOREGROUND`
             Sent when the foreground (active) window changes, even if it is changing
             to another window in the same thread as the previous one.

### `SystemMenuEnd`

`EVENT_SYSTEM_MENUEND`
             Sent when leaving from menu mode (system, app bar, and track popups).

### `SystemMenuPopupEnd`

`EVENT_SYSTEM_MENUPOPUPEND`
             Sent when a menu popup just before it is taken down.

#### Remarks

is the matching start event.

              For a call to TrackPopupMenu(), a client will see `EVENT_SYSTEM_MENUSTART`
              followed almost immediately by `EVENT_SYSTEM_MENUPOPUPSTART` for the popup being shown.

### `SystemMenuPopupStart`

`EVENT_SYSTEM_MENUPOPUPSTART`
             Sent when a menu popup comes up.

#### Remarks

is the matching end event.

              For a call to TrackPopupMenu(), a client will see `EVENT_SYSTEM_MENUSTART`
              followed almost immediately by `EVENT_SYSTEM_MENUPOPUPSTART` for the popup being shown.

### `SystemMenuStart`

`EVENT_SYSTEM_MENUSTART`
             Sent when entering into menu mode (system, app bar, and track popups).

### `SystemMinimizeEnd`

`EVENT_SYSTEM_MINIMIZED`
             Sent when a window minimizes and just before it restores.

### `SystemMinimizeStart`

`EVENT_SYSTEM_MINIMIZESTART`
             Sent when a window minimizes and just before it restores.

### `SystemMoveSizeEnd`

`EVENT_SYSTEM_MOVESIZEEND`
             Sent when a window leaves move-size dragging mode.

### `SystemMoveSizeStart`

`EVENT_SYSTEM_MOVESIZESTART`
             Sent when a window enters move-size dragging mode.

### `SystemScrollingEnd`

`EVENT_SYSTEM_SCROLLINGEND`
             Sent when ending the tracking of a scrollbar in a window, and also for scrollbar controls.

### `SystemScrollingStart`

`EVENT_SYSTEM_SCROLLINGSTART`
             Sent when beginning the tracking of a scrollbar in a window, and also for scrollbar controls.

### `SystemSound`

`EVENT_SYSTEM_SOUND`
             Sent when a sound is played. Currently nothing is generating this, we
             are going to be cleaning up the SOUNDSENTRY feature in the control panel
             and will use this at that time. Assistive technologies can use this
             notification to query a non-visual object that describes the sound.

### `SystemSwitchEnd`

`EVENT_SYSTEM_SWITCHEND`
             Sent when ending alt-tab mode with the switch window.

### `SystemSwitchStart`

`EVENT_SYSTEM_SWITCHSTART`
             Sent when beginning alt-tab mode with the switch window.

### `ValueChange`

