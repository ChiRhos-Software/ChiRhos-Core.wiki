Querying in ChiRhos uses a JSON format to define the query as a set of filters. All the filters within each set are an 'and'. For example, if you were querying for a 'FirstName' of 'John' and a 'LastName' of 'Smith' in the same set of filters then it would only find records for John Smith, and not John Jones or Steve Smith. However, you can have more than one set of filters and 'or' them together in the same query. So you could have a 'FirstName' of 'John' in one 'or' set and a 'LastName' of 'Smith' in the other 'or' set. This would then match John Smith, John Jones and Steve Smith.

## Filters

The following filters are supported in ChiRhos:

* Any Of
  * Gets all items which match any of the given values for the given property.
  * This is the effective opposite of 'within'
  * e.g. _property value 2 is in filter value \[1,2,3\]_
* Within
  * Gets all items which have the given value within the given array property
  * This is the effective opposite of 'any of'
  * e.g. _property value \[1,2,3\] has filter value 2 within it_
* Is Null
  * Gets all items with the given property that is defined and null. Note that this won't return items that don't have this property defined at all.
* Search Contains
  * Gets all items with the given value contained as as full-text search in the given property.
  * e.g. _property value "John Smith" contains filter value "John"_
* Search Contains All
  * Gets all items with all the given values contained as as full-text search in the given property.
  * e.g. _property value "John Smith" contains all of filter value \["John","Smith"\]_
* Search Contains Any
  * Gets all items with any of the given values contained as as full-text search in the given property.
  * e.g. _property value "John Smith" contains any of filter value \["John","Jack","Jill"\]_
