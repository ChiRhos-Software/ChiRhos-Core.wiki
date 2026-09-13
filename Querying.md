Querying in ChiRhos with the ChiRhos JSON Query Language ('CJQL') uses a JSON format to define the query as a set of filters. All the filters within each set are an 'and'. For example, if you were querying for a 'FirstName' of 'John' and a 'LastName' of 'Smith' in the same set of filters then it would only find records for John Smith, and not John Jones or Steve Smith. However, you can have more than one set of filters and 'or' them together in the same query. So you could have a 'FirstName' of 'John' in one 'or' set and a 'LastName' of 'Smith' in the other 'or' set. This would then match John Smith, John Jones and Steve Smith.

## Filters

The following filters are supported in ChiRhos:

### When querying array properties
* Within
  * Gets all items which have the given value within the given array property
  * This is the effective opposite of 'any of'
  * e.g. _property value \[1,2,3\] has filter value 2 within it_
  * This supports nested object checking as a value, e.g.: { "Colour": { "Hair": "Black" } }
* Any
  * Gets all items which have any of the given values within the given array property
  * This is the effectively an intersect
  * e.g. _property value \[1,2,3\] has any of filter values \[2,3,4\]_
  * Does _not_ support nested object checking - must be a scalar value
* All
  * Gets all items which have all of the given values within the given array property
  * e.g. _property value \[1,2,3\] has all of filter values \[2,3\]_
  * Does _not_ support nested object checking - must be a scalar value

### When querying single properties of any type (e.g. string, int etc.)
* Is Null
  * Gets all items with the given property that is defined and null. Note that this won't return items that don't have this property defined at all.
* Any Of
  * Gets all items which match any of the given values for the given property.
  * This is the effective opposite of 'within'
  * e.g. _property value 2 is in filter value \[1,2,3\]_
* Equal
  * Gets all item with a given value equal to the given property
* Less Than
  * Gets all item with a given value less than the given property
  * This only has an effect on property types that support this concept, e.g. int, datetime
* Less Than Or Equal
  * Gets all item with a given value less than or equal to the given property
  * This only has an effect on property types that support this concept, e.g. int, datetime
* Greater Than
  * Gets all item with a given value greater than the given property
  * This only has an effect on property types that support this concept, e.g. int, datetime
* Greater Than Or Equal
  * Gets all item with a given value greater than or equal to the given property
  * This only has an effect on property types that support this concept, e.g. int, datetime

### When querying single properties of type date (datetime)
* Age
  * Gets all items that are a given age (either by days, months or years)
  * e.g. _property value "01/01/1900" is more than 50 years older than filter value "01/01/2000"_
* Anniversary
  * Gets all items that have an anniversary date on a given value (either by days or months)
  * e.g. _property value "01/01/2030" has an anniversary month of filter value "01"_

### When querying single properties of type string
* Contains
  * Gets all items with the given value contained as in the given property.
  * e.g. _property value "John Smith" contains filter value "John"_
* Contains (Case Insensitive)
  * Gets all items with the given value contained as in the given property, with case ignored.
  * e.g. _property value "John Smith" contains filter value "JOHN"_
* Equal (Case Insensitive)
  * Gets all items where the given value exactly matches the given property, with case ignored.
  * e.g. _property value "John Smith" equals filter value "JOHN SMITH"_
* Search Contains
  * Gets all items with the given value contained as as full-text search in the given property.
  * e.g. _property value "John Smith" contains filter value "John"_
* Search Contains All
  * Gets all items with all the given values contained as as full-text search in the given property.
  * e.g. _property value "John Smith" contains all of filter value \["John","Smith"\]_
* Search Contains Any
  * Gets all items with any of the given values contained as as full-text search in the given property.
  * e.g. _property value "John Smith" contains any of filter value \["John","Jack","Jill"\]_

### Filters that apply to the item and not a property
* Has Parent
  * Gets all items that have any of the given parents.
  * e.g. _LINE01 has a parent of type 'order' and id 'ORD01'_
* Has Ancestors
  * Gets all items that have any of the given ancestors.
  * e.g. _LINE01 has a parent of type 'customer' and id 'CUST01'_

*Note that all filters, with the exception of Has Parents and Has Ancestors, support a NOT on the filter*

## Types of Query

There are several types of CJQL query.

### Item Query

An item query returns a list of items that can be paged and sorted:

**POST** /api/v{version}/query/{type}/items

### Count Query

A count query returns a count of items that match the filter sets.

**POST** /api/v{version}/query/{type}/items/count

### Count Query (Grouped)

A count query returns a count of items that match the filter sets, grouped by given properties.

**POST** /api/v{version}/query/{type}/items/count/grouped

### Aggregate Query

An aggregate query returns more or one aggregates (sum, max, min, avg) on data that matches the filter sets.

**POST** /api/v{version}/query/{type}/items/aggregate

### Aggregate Query (Grouped)

An aggregate query returns more or one aggregates (sum, max, min, avg) on data that matches the filter sets, and groups them by given properties.

**POST** /api/v{version}/query/{type}/items/aggregate/grouped

### Grouping by Ancestor

There is a special case where you may want to group results by an Ancestor type. For example, you might have an Office that contains Departments, and these contain Meetings. You might want to group by the direct parent (Department) or an ancestor (Office). To query this, on the Aggregate Group set the property to the name of the type and set the PropertyAsAncestorType property to true.

## Historical

There are times when you want to get a series of results over time. All of the query types (count, grouped count, aggregate, grouped aggregate) have a 'historical' equivalent. Append '/historical' to the URL and pass through the required interval:
* From: the date to start the historical reporting
* To: the date to end the reporting
* Interval: one of day, week, month, year
* multiplier: the multiplier for the interval (e.g. **5** days, **2** weeks)

