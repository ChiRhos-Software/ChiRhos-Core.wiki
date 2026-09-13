At the simplest level, ChiRhos is a data storage for documents (JSON) and assets (binary). Within ChiRhos, generally a JSON document is referred to as an 'item' and an asset is 'attached' to the item.

## Silos

All data stored in ChiRhos is stored within a *silo*. A tenant can have as many silos as they want. A silo is a logical compartment of data that is walled off from the other silos. This could be useful if you are using ChiRhos in a scenario where you want to store your customer data in a siloed manner. Although you are only one tenant in ChiRhos, you can use different silos. For example, you may be in an enterprise scenario where one company or legal entity should have no access to the data in another.

Silos can generally be named whatever you need, however you cannot start a silo name with an underscore (_) as that is reserved for system silos, including the default silo.

Note that your tenant will always have access to *all* silos, but because a silo is a required header on every request, it will ensure that if you are making calls to different silos the data will never be mixed.

## Items (Documents)

Within a silo, all items are stored with a corresponding type. It is not possible to store an item without a type. The type itself is simply a string. Internally, ChiRhos always treats the type lowercase and so it is recommended you do the same.

### Storing items

When storing items, you can choose to either specify the ID yourself or, if you prefer, you can allow ChiRhos to automatically assign a GUID-based ID. Typically, you would choose the ID yourself when integrating to external systems.

To add an item with an automatically-controlled ID you can call:

**PUT** /api/v{version}/item/{type}

To add an item with a specific ID you can call:

**PUT** /api/v{version}/item/{type}/{id}

### Retrieving items

To retrieve a single item, call:

**GET** /api/v{version}/item/{type}/{id}

## Deleting items

To delete an item, call:

**DELETE** /api/v{version}/item/{type}/{id}

## Getting Types

To get a list of types in a silo, call:

**GET** /api/v{version}/schema/type/list

## Type Schemas

Schemas are primary used by the [Graph QL](GraphQL) endpoint. However, you can get a schema type by using:

**GET** /api/v{version}/schema/type/json/{type}

## Assets (Binary)

An asset is always attached to an existing item. There is no such thing as a 'standalone' asset. More details of assets can be found on the [Assets](Assets) page.