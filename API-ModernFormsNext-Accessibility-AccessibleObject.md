# ModernFormsNext.Accessibility.AccessibleObject

## Remarks

This type intentionally describes the ModernFormsNext accessibility tree without depending on
            Windows UI Automation, MSAA, COM, native handles, or any other backend-specific API. Platform
            backends may adapt instances of this class to native accessibility providers.

            The API mirrors the most common WinForms `AccessibleObject` members so that applications
            migrating from WinForms can keep their accessibility metadata and custom accessible objects
            close to their original shape.

## Events

### `ClientNotification`

Occurs when `ModernFormsNext.Accessibility.AccessibleObject.NotifyClients(ModernFormsNext.Accessibility.AccessibleEvents,System.Int32,System.Int32)` is called for this object.

## Methods

### `DoDefaultAction`

### `GetChild(System.Int32)`

#### Parameters

- `index` - The zero-based child index.

#### Returns

The child accessible object, or `null` when the index is invalid.

### `GetChildCount`

### `GetFocused`

#### Returns

The focused object, or `null` when no child object is focused.

### `GetHelpTopic(System.String@)`

#### Parameters

- `fileName` - When this method returns, contains the help file name, if one exists.

#### Returns

The help topic identifier, or `0` when no topic is available.

### `GetSelected`

#### Returns

The selected object, or `null` when no selection is available.

### `HitTest(System.Int32,System.Int32)`

#### Parameters

- `x` - The screen X coordinate in logical pixels.
- `y` - The screen Y coordinate in logical pixels.

#### Returns

The object at the coordinate, or `null` when none is found.

### `Navigate(ModernFormsNext.Accessibility.AccessibleNavigation)`

#### Parameters

- `navdir` - The direction to navigate.

#### Returns

The related object, or `null` when navigation cannot be completed.

### `NotifyClients(ModernFormsNext.Accessibility.AccessibleEvents)`

#### Parameters

- `accEvent` - The event being reported.

### `NotifyClients(ModernFormsNext.Accessibility.AccessibleEvents,System.Int32)`

#### Parameters

- `accEvent` - The event being reported.
- `childID` - The child identifier, or `0` for this object.

### `NotifyClients(ModernFormsNext.Accessibility.AccessibleEvents,System.Int32,System.Int32)`

#### Parameters

- `accEvent` - The event being reported.
- `objectID` - A platform object identifier. Shared ModernFormsNext code normally passes `0`.
- `childID` - The child identifier, or `0` for this object.

### `Select(ModernFormsNext.Accessibility.AccessibleSelection)`

#### Parameters

- `flags` - Selection behavior flags.

## Propertys

### `Bounds`

### `DefaultAction`

### `Description`

### `Help`

### `KeyboardShortcut`

### `Name`

### `Parent`

### `Role`

### `State`

### `Value`

