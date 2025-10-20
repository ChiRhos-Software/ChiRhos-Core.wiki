In this wiki you will find an overview of ChiRhos Core as well as details of the API interface.

## Overview

ChiRhos is a high-performance enterprise-strength point-in-time store, able to store both documents (in JSON form) and assets (binary). In ChiRhos, time is treated as a 'first-class citizen'. All retrieval API calls for data are able to take a point-in-time as a parameter, in which case the data returned will be shown exactly as it was at that point, _including restrictions applied using point-in-time access rights_. In other words, not only do you see the data as it was, but you only see what that person could see at that time.

At the simplest level, ChiRhos can be treated as a document store with powerful querying. For more advanced usage, access control lists, data gates and relationships can be used to structure and enrich the data.

Read more about the different features of ChiRhos in the following pages:

* [Items](Items) (basic data storage)
* [Assets](Assets)
* [Querying](Querying)
* [Relationships](Relationships)
* [Security] (Security)
  * [Access Control] (Access Control)
  * [Gates] (Gates)
* [Bulk Loading] (Bulk Loading)
