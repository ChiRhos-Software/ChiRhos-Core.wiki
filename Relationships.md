Although fundamentally a document store, ChiRhos does support the concept of relationships in a way similar to traditional SQL databases. You can create relationships that represent:

* A 1-1 relationship
* A 1-many relationship
* A many-many relationship

The terminology ChiRhos uses is 'parent' and 'child'. There is no restriction on how many relationships can be created, and so a parent can have many children, and a child can have many parents. In addition, ChiRhos supports the concept of an 'ancestor' which represents an item that is a parent of a parent (and so on). For example, we might have the following:

* A customer with many 'child' orders, but an order with only one 'parent' customer (1 to many)
  * 'CUST1' has two orders 'ORD01' and 'ORD02'
* An order with many 'child' line items, but an order with only one 'parent' order (1 to many)
  * 'ORD01' has two line items 'LINE01' and 'LINE02'
* A line item with a 'parent' order AND a 'parent' product
  * e.g. 'LINE01' belongs to order 'ORD01' and also links to product 'PROD01'

In this case, a line item will have TWO _parents_ (ORD01, PROD01), an order will only have ONE (CUST1). The line item will also have THREE ancestors; it's direct parents ORD01 and PROD01 and _also_ CUST1 - because this is a parent of ORD01.

In this way, it is easy to get, for example, all the line items for CUST1 because you can query them by ancestor as well as direct parent (see the page on [Querying](Querying)).

## How relationships are declared

Relationships are created by linking a property on a parent type to a property on a child type. The concept of 'compound keys' that you would find in SQL is *not* supported. A relationship is a direct mapping on a single property. The call to create a relationship is:

**PUT** /api/v{version}/schema/relationship

You can relate a type to itself to create a 'hierarchy' of content but note that you cannot relate a type to itself on the same property as this could cause loops. You would therefore need to create, for example, a relationship from an 'id' property to a 'parentId' property to create that hierarchy.

It is technically possible to still create loops by using two relationships (e.g. A->B->A), however ChiRhos has built-in protection to prevent these from causing issues with the data. When parents or ancestors are being evaluation, a loop will cause a simple break out. However, it is still recommended to avoid creating possible relationship loops as they may cause inconsistent parent/ancestor data.

Note that 'referential integrity' is only enforced on existing relationships when items are created, and not by the bulk methods. In other words, creating relationships _after_ the data may cause 'orphan' items without a valid parent (as might bulk loading if there is data missing). It is your responsibility to ensure the relationships are created before the data and that the bulk data loads are complete with property parent/child values in order to make use of the 'referential integrity' checks.

All relationships are declared within the scope of a silo, and cannot reach between silos.

## Listing relationships

To see all relationships declared in a silo, call:

**GET** /api/v{version}/schema/relationship

## Deleting relationships

To delete a relationship, call:

**DELETE** /api/v{version}/schema/relationship/{id}

## Pre-validating relationships

If you want to see how many items would be affected by a creating, updating or deleting a relationship, you can pass the parameter 'validateOnly=true' in the query string. You will get the same response returned, but no data will be changed. Note that this _still consumes the full quota of ChiRhos Credits_ as if the items were still being updated.

## Read-only mode

While relationships are being created, updated or deleted the silo will be placed into 'read-only mode' by the system to protect the data integrity. Data can still be read, but no items or assets can be added, updated or deleted.
