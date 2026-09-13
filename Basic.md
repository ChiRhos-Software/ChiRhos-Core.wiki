## Tenants

When you connect to ChiRhos, you will always do so as a 'tenant'. Your tenant will have one or more client/secret pairs that you will use to authenticate. A tenant is the top level of structure within ChiRhos and all your data is stored separately to other tenants.

## Silos

Within your tenant, you will have one or more *silos* of data. A silo is a logical container for data and is isolated from the data in other silos. A silo is specified by sending a 'silo' HTTP header with any request to ChiRhos. If no silo is sent, the default is used: *_default*

Note that the default silo is disabled for the sandbox and free tenants, and attempts to use it will result in an access error.

You can have as many silos as you like, but it is important to remember that although one user can access data in different silos, you cannot create relationships or joins between data in silos.

## Types

Within a silo you can have data of any number of types. A type is mandatory when creating, updating, deleting or retrieving items or assets. How many types you use is entirely up to you. [Relationships](Relationships) are created between given properties on types (either the same type or a different type). A type name must be alphanumeric and cannot start with a number. This is to adhere to the standard for exposing it using the GraphQL endpoints.

## Items

In ChiRhos, a JSON document stored is called an [Item](Items). All items are stored in a silo.

## Assets

In ChiRhos, a binary data (blob) stored is call an [Asset](Assets). All assets are stored in a silo.

## Point-in-Time

All the retrieval methods for items and assets (such as getting and querying) take an optional point-in-time value on the request string called *pointInTime*. This is an ISO 8601 format date in UTC (e.g. *2025-10-22T09:43:08Z*). When passed in, all data returned (items or assets) will be returned _as they were_ at that point in time, including application of access rights _as they were_ at that point in time.

## Demo Mode

ChiRhos enforces strict point-in-time integrity. However there are times when you may wish to inject information at a point in time, such as ACLs, for demo purposes. *Note that this is irreversible, as the silo may not contain data that is not historically accurate.* You can enable demo mode for a silo by calling:

**PUT** /api/v{version}/schema/silo/demo

This will return a code. To confirm the change, send this back into the same endpoint.

This will return 