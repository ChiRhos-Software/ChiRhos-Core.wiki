At the simplest level, ChiRhos is a data storage for documents (JSON) and assets (binary). Within ChiRhos, generally a JSON document is referred to as an 'item' and an asset is 'attached' to the item.

## Items (Documents)

All items are stored with a corresponding type. It is not possible to store an item without a type. The type itself is simply a string. Internally, ChiRhos always treats the type lowercase and so it is recommended you do the same.

When storing items, you can choose to either specify the ID yourself or, if you prefer, you can allow ChiRhos to automatically assign a GUID-based ID. Typically, you would choose the ID yourself when integrating to external systems.

## Assets (Binary)

An asset is always attached to an existing item. There is no such thing as a 'standalone' asset. More details of assets can be found on the [Assets](Assets) page.