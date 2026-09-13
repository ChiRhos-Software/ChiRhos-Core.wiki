Although the built-in CJQL is native, powerful and flexible, there are times where use of a standard query language could be useful. For that purpose, ChiRhos also supports querying using the standard [Graph QL](https://graphql.org). Nearly all of the CJQL functions are available in GraphQL, with the exception of some more advanced features (such as the ability to use 'Or' filters).

## Schema

Because ChiRhos is inherently schema-less, and GraphQL is inherently based on defining a schema and queries, a schema definition language needs to be used to provide the schema. GraphQL does have it's own schema language called the Schema Definition Language (SDL), however it has limitations that don't make it a good fit for generic data types that can be used in ChiRhos. These limitations are things such as:

* Lack of support for case-sensitive properties as SDL recommends (if not enforces) camelCase
* Lack of support for dictionaries

Before a query is made therefore, the schema for your types needs to be provided using a standard JSON Schema. This schema language uses a more natural JSON format and, crucially, does not force camelCase. This means that GraphQL queries can either be made in camelCase or using case-sensitive [compound filters](#compound-filters).

More information on the schema format and capabilities can be found [in the JSON Schema documentation](https://json-schema.org/).

The schema is set by calling the following endpoint:

**PUT** /api/v{version}/schema/type/json/[Type]

For example, _/schema/type/json/titanic_

A sample schema is shown below.

```
{
  "$id": "sample://titanic",
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Generated schema for Root",
  "type": "object",
  "properties": {
    "PassengerId": {
      "type": "number"
    },
    "Survived": {
      "type": "number"
    },
    "Pclass": {
      "type": "number"
    },
    "Name": {
      "type": "string"
    },
    "Sex": {
      "type": "string"
    },
    "Age": {
      "type": "string"
    },
    "SibSp": {
      "type": "number"
    },
    "Parch": {
      "type": "number"
    },
    "Ticket": {
      "type": "string"
    },
    "Fare": {
      "type": "number"
    },
    "Cabin": {
      "type": "string"
    },
    "Embarked": {
      "type": "string"
    },
    "Colours": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "Pets": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "Type": {
            "type": "string"
          },
          "Name": {
            "type": "string"
          }
        },
        "required": [
          "Type",
          "Name"
        ]
      }
    },
    "PetDict": {
      "type": "object",
      "properties": {}
    },
    "Valuables": {
      "type": "object",
      "properties": {}
    },
    "Quotes":{
        "type": "array",
        "items": {
            "$ref": "#/definitions/quote"
        }
    }
  },
  "definitions":
  {
    "quote":
    {
        "type": "object",
        "properties":{
            "Saying":{
                "type": "string"
            }
        }
    }
  }
}
```


## Getting a Single Item

To get a single item by ID, pass in a single filter for 'id', e.g. if the 'passengerId' was given as the ID property to ChiRhos:

```
{ 
    "query": "{ titanic(id:\"39\") { passengerId, name } }",
    "extensions": {
        "silo": "sample",
        "userId": "graphql-user",
        "bypassSecurity": "true"
    }
}
```

Note that due to the way GraphQL handles results, an array will always be returned, however it will contain either no items or a single item according to the ID passed in.

## Naming

GraphQL conventions dictate that fields start with an underscore or a lowercase letter. Types should start with an underscore or an uppercase letter. These are therefore made GraphQL-safe by ChiRhos. Check to see if the JSON type or property name is updated in GraphQL by reading the GraphQL schema.

## Querying

For a query other than by ID or an aggregate, multiple items can be returned. Querying follows the standard query language for GraphQL. You can either GET or POST to the endpoint, as follows:

**GET** /graphql
(passing the query as a query string parameter)

**POST** /graphql
(passing the query in the body)

The POST version is recommended.

### Pagination

Querying supports pagination, with the following two arguments able to be passed on the root type:

* page
* pageSize

The page must be a value greater than zero, and it defaults to 1 if omitted. The pageSize must be a number between 1 and 1000, and it defaults to 100 if omitted.

### Sorting

Querying supports sorting, with the following argument able to be passed in to the root type:

* orderBy

The orderBy clause contains a comma-delimited list of fully-resolved properties, separated with a colon from the ascending or descending indicator. e.g.

_orderBy:"property1:ascending,property2:descending"_

Note that the property name is dot-separated and case sensitive according to the _original_ data, not the camelCased GraphQL schema.

### Standard Filters

The query can use any of the following filters:

**String or ID properties**

* anyof
* contains
* containscaseinsensitive
* equal
* equalcaseinsensitive
* isnull
* searchcontains
* searchcontainsany
* searchcontainsall

You can also use the 'not' versions of these, which use the GraphQL convention of an 'n' prefix:

* nanyof
* ncontainscaseinsensitive
* nequal
* nequalcaseinsensitive
* nisnull
* nsearchcontains
* nsearchcontainsany
* nsearchcontainsall

**Int, Float, Decimal or DateTime properties**

* anyof
* lessthan
* lessthanorequal
* equal
* greaterthanorequal
* greaterthan
* isnull
* nanyof
* nlessthan
* nlessthanorequal
* nequal
* ngreaterthanorequal
* ngreaterthan
* nisnull

**Boolean properties**

* equal
* isnull
* nequal
* nisnull

**Array properties**

* any
* all
* within
* isnull
* nany
* nall
* nwithin
* nisnull

The function of all these filters is the same as for querying using the [CJQL](Querying), and what each filter does can be found detailed in that documentation. A simple query with a filter might be as follows:

```
{ 
    "query": "{ titanic { name(contains:\"Owen\") } }",
    "extensions": {
        "silo": "sample",
        "userId": "graphql-user",
        "bypassSecurity": "true"
    }
}
```

### Compound Filters

Although standard GraphQL 'nested' property filters can be used, there are times where a query may want to define a property filter at a higher level. One case where this would be used is for dictionaries, where GraphQL queries cannot 'understand' them as they are schema-less. In this case, a compound filter can be used to target a property 'unknown' to the schema. For example, let's say that we are querying some JSON that has the following snippet:

```
{
    ...
    "Valuables": {
        "Necklace": {
            "Metal": "Gold"
        },
        "Bracelet": {
            "Metal": "Silver"
        }
    }
    ...
}

```

If 'Valuables' is a dictionary, there is no way of getting to the properties within using a standard GraphQL query. However, we can query it with a _compound filter_. This both specifies the property and type, as well as the specific filter needed. The filter itself is one of the following:

* string
* integer
* decimal
* boolean
* stringarray
* integerarray
* decimalarray

For the purposes of a compound filter, decimal also covers other floating-point properties such as float and double.

The value of the filter is a compound consisting of the filter type followed by the filter value, separated by a colon. So, for example, to query the example above the following could be used:

```
{
    "query": "{ titanic(string:\"Valuables.Necklace.Metal:equal:Gold\") { name, valuables } }",
    "extensions": {
        "silo": "sample",
        "userId": "graphql-user",
        "bypassSecurity": "true"
    }
}
```

Note the escaping of the quote needed so that the value will be passed in correctly. This filter says that the property 'Valuables.Necklace.Metal' is a string and that the query is looking for where it is 'equal' to 'Gold'. As can be seen, this compound filter goes 'into' the dictionary.

Compound filters can be used for _any_ property, not just dictionary properties. However, they do have some differences to standard GraphQL queries:

* The property definition is case-sensitive
* As they are using an 'unknown' property to the schema, they are more prone to data errors
* The property name is dot-separated and case sensitive according to the _original_ data, not the camelCased GraphQL schema

### Nested object arrays

There is a specific use-case not easily supported in GraphQL where there is an array of objects. In this case, it is hard to query as it is not clear which of the entries in the array are being referred to. As support is limited, there are two special arguments provided called:

* anyEqual
* nanyEqual

The 'n' prefix indicates the 'not' version of the argument. When these arguments are used, a full object is passed in for partial matching. For example, the following query would look in a 'Quotes' array of objects to find one that contains a specific saying:

```
{ titanic { passengerId, name, quotes(anyEqual:{ Saying:"Write a letter" }) { saying } } }
```

Note that the object passed in will be partial matched - that is to say, it doesn't have to match ALL properties of the object, only the ones passed in. You can pass multiple properties in if you wish to match on multiple and ALL provided properties need to match for an entity to be returned (although properties not passed in do not need to match).

### Extensions/Headers

In the query, there are various properties that can (or should) be passed. These can either be passed in the GraphQL extensions or as HTTP headers:

* silo
* userId
* roleIds
* bypassSecurity
* pointInTime

When one of these properties is set in the Header and in the extensions, the header will always take priority. Note that when passing bypassSecurity in the extensions, it should be passed as as string, e.g. "true".

There is also one 'variable' that can be passed in using GraphQL variables, 'includeDeleted'. This is a string variable set to either "true" or "false". If left blank or missing, it will default to false.

## Aggregates

When getting aggregates, the filters can still be defined. However, there are special filters that can be used on the root type:

* count
* sum
* min
* max
* avg
* groupBy

Whenever any of these are used, the special property '_aggregates' should be specified. This will be populated with the results of any aggregates. Other properties can be specified for use as a filter if needed, and compound filters aren't preferred, but they will show in the results as 'null'.

### Count

When 'count' is specified, then sum, min, max and avg are ignored as these are property-based aggregates. The count argument is the name that should be used for the count, otherwise known as an 'as'. See the following example:

```
{
    "query": "{ titanic(count:\"people\") { _aggregates } }",
    "extensions": {
        "silo": "sample",
        "userId": "graphql-user",
        "bypassSecurity": "true"
    }
}
```

You can also group counts by adding a 'groupBy' filter. The value of this filter has two parts separated by a colon; the first part is the property and the second is the 'as'. For example:

```
{
    "query": "{ titanic(count:\"people\",groupBy:\"Sex:sex\") { _aggregates } }",
    "extensions": {
        "silo": "sample",
        "userId": "graphql-user",
        "bypassSecurity": "true"
    }
}
```

### Sum/Min/Max/Avg

All of these aggregates are used together, and you can specify one or more of them at the same time. Each aggregate can also have a comma-delimited list of items which consist of two parts, the property and the 'as', separated by a colon. The property must be numeric for this feature to work as expected. For example:

```
{
    "query": "{ titanic(avg:\"Fare:fare,Pclass:passengerClass\") { _aggregates } }",
    "extensions": {
        "silo": "sample",
        "userId": "graphql-user",
        "bypassSecurity": "true"
    }
}
```

You can also group by, as with the count aggregation. For example:

```
{
    "query": "{ titanic(avg:\"Fare:fare\",groupBy:\"Sex:sex\") { _aggregates } }",
    "extensions": {
        "silo": "sample",
        "userId": "graphql-user",
        "bypassSecurity": "true"
    }
}
```

## Query UI

ChiRhos provides a built-in GraphQL explorer called [Altair](https://altairgraphql.dev/). To access the explorer, go to:

**GET** /graphql/ui

An authorisation pre-request script, headers and environments are already created for you. To get started:

* Set the clientId and clientSecret in the Environments section (go to 'No environment -> Environments' in the top-right corner when you first start the Altair UI).
* If needed, set a 'silo' header in the Set Headers section on the left-hand side
* If needed, set a 'roleIds' header in the Set Headers section on the left-hand side
* If needed, change the default set userId in the Set Headers section (defaults to 'altair-graphql')

Once done, you should be able to click the 'refresh' icon next to Docs and load the schema, provided one has already been set for this silo. If it has not been set yet, you will get an error informing you.




