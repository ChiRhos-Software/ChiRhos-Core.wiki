There may be times where you need to bulk load data into ChiRhos. ChiRhos supports the bulk loading of items (JSON documents) of one type or many types. As this is an administrative function, the following apply during bulk loads:

* ACLs are not checked
* 'Referential integrity' is not enforced

ChiRhos will still create the connections between items that it can, based on the defined relationships in the silo, however any 'broken' relationships will not be indicated.

## Specifying ID

When bulk loading, an ID property can be specified. ChiRhos will try to find the ID for every item being bulk loaded, and will prevent the bulk load if one or more items fail that check. If the ID property is specified, then the items will be checked to see if they exist already and, if so, they will be updated. Otherwise, new items will be created. If the ID property is not specified, then all the items will be created with an automatically created ID and no existing items will be updated.

## Single-type Bulk

To bulk load a single type with automatically-assigned IDs, call:

**PUT** /api/v{version}/bulk/list/{type}

To specify the ID property, call:

**PUT** /api/v{version}/bulk/list/{type}/{idProperty}

### Timeline override

There is a special case where you may want to override the date/time of when the item was apparently created. This can be done using the bulk function by sending in a property selector for a date/time property which will be used as the apparent created time for that item:

**PUT** /api/v{version}/bulk/list/{type}/{idProperty}/{timelineProperty}

## File-based uploads

There are also file-based upload versions where the JSON can be attached, rather than sent in the body. These are equivalent to the body-based versions:

**PUT** /api/v{version}/bulk/file/{type}

**PUT** /api/v{version}/bulk/file/{type}/{idProperty}

**PUT** /api/v{version}/bulk/file/{type}/{idProperty}/{timelineProperty}

## Multi Bulk

In the case that multiple types need to be loaded together, the 'multi bulk' feature allows this:

**PUT** /api/v{version}/bulk/multi

Note that because multiple types might have different ID properties, this call takes the ID property (if needed) in the body of the request. If left blank for a type, automatically-assigned IDs will be used.

## Transaction management

For bulk imports, if there are only a few records they will be immediately imported. If there are more than an internal threshold, then the records will be imported using a background transaction. When a bulk job is called, if it returns a Transaction ID in the response then the progress of that transaction can be retrieved by passing the transaction ID to:

**GET** /api/v{version}/bulk/transaction/{transactionId}

A list of all transactions and their statuses can be retrieved by calling:

**GET** /api/v{version}/bulk/transaction

If a transaction is stalled/failed, a silo administrator can try to reprocess it by calling:

**PUT** /api/v{version}/bulk/transaction/reprocess


