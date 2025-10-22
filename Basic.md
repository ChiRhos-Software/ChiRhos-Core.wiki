## Tenants

When you connect to ChiRhos, you will always do so as a 'tenant'. Your tenant will have one or more client/secret pairs that you will use to authenticate. A tenant is the top level of structure within ChiRhos and all your data is stored separately to other tenants.

## Silos

Within your tenant, you will have one or more *silos* of data. A silo is a logical container for data and is isolated from the data in other silos. A silo is specified by sending a 'silo' HTTP header with any request to ChiRhos. If no silo is sent, the default is used: *_default*

You can have as many silos as you like, but it is important to remember that although one user can access data in different silos, you cannot create relationships or joins between data in silos.

## Types

Within a silo you can have data of any number of types. A type is mandatory when creating, updating, deleting or retrieving items or assets. How many types you use is entirely up to you. [Relationships](Relationships) are created between given properties on types (either the same type or a different type).

## Items

In ChiRhos, a JSON document stored is called an [Item](Item).

## Assets

In ChiRhos, a binary data (blob) stored is call an [Asset](Asset).
