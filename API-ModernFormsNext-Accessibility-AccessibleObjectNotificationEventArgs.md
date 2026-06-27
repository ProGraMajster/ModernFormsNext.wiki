# ModernFormsNext.Accessibility.AccessibleObjectNotificationEventArgs

Provides data for `ModernFormsNext.Accessibility.AccessibleObject.ClientNotification`.

## Methods

### `#ctor(ModernFormsNext.Accessibility.AccessibleEvents,System.Int32,System.Int32)`

Initializes a new instance of the `ModernFormsNext.Accessibility.AccessibleObjectNotificationEventArgs` class.

#### Parameters

- `eventId` - The accessibility event being reported.
- `objectId` - The platform object identifier, or `0` for platform-neutral notifications.
- `childId` - The child identifier, or `0` for the object itself.

## Propertys

### `ChildId`

Gets the child identifier, or `0` for the object itself.

### `EventId`

### `ObjectId`

Gets the platform object identifier, or `0` for platform-neutral notifications.

