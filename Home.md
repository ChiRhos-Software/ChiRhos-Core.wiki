In this wiki you will find an overview of ChiRhos Core as well as details of the API interface.

## Overview

ChiRhos is a high-performance enterprise-strength point-in-time store, able to store both documents (in JSON form) and assets (binary). In ChiRhos, time is treated as a 'first-class citizen'. All retrieval API calls for data (documents or assets) are able to take a point-in-time as a parameter, in which case the data returned will be shown exactly as it was at that point, _including restrictions applied using point-in-time access rights_. In other words, not only do you see the data as it was, but you only see what that person could see at that time.

At the simplest level, ChiRhos can be treated as a document store with powerful querying. For more advanced usage features such as access control lists, data gates, relationships and assets can be used to structure and enrich the data.

## Getting Started

To work with ChiRhos, you need a *tenant*. This is created for you by ChiRhos, who will also provide you with a *client ID* and *client secret* that you can use to authenticate.

## More Information

Read more about the different features of ChiRhos in the following pages:

* [Basic Concepts](Basic)
* [Items](Items) (basic data storage)
* [Assets](Assets)
* [Querying](Querying)
* [Relationships](Relationships)
* [Security](Security)
  * [Gates](Gates)
* [Bulk Loading](Bulk)
* [Administration](Administration)
