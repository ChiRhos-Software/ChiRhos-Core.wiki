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

## Multi Bulk

In the case that multiple types need to be loaded together, the 'multi bulk' feature allows this:

**PUT** /api/v{version}/bulk/multi

Note that because multiple types might have different ID properties, this call takes the ID property (if needed) in the body of the request. If left blank for a type, automatically-assigned IDs will be used.