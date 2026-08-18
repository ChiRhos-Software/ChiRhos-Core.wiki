In this wiki you will find an overview of ChiRhos Core as well as details of the API interface.

## Overview

ChiRhos is a high-performance AI-enabled enterprise-strength point-in-time store, able to store both documents (in JSON form) and assets (binary). In ChiRhos, time is treated as a 'first-class citizen'. All retrieval API calls for data (documents or assets) are able to take a point-in-time as a parameter, in which case the data returned will be shown exactly as it was at that point, _including restrictions applied using point-in-time access rights_. In other words, not only do you see the data as it was, but you only see what that person could see at that time.

At the simplest level, ChiRhos can be treated as a document store with powerful querying. There are two supported query languages, the powerful built-in ChiRhos JSON Query Language (CJQL) or using the standard [GraphQL](https://graphql.org/). You can also query data by asking questions using the [AI Chat](AI-Chat). For more advanced usage features such as access control lists, data gates, relationships and assets can be used to structure and enrich the data.

## Getting Started

To work with ChiRhos, you need a *tenant*. This is created for you by ChiRhos, who will also provide you with a *client ID* and *client secret* that you can use to authenticate.

### Sandbox

For testing purposes, you can use the *sandbox* credentials provided by ChiRhos:

Token endpoint: **POST** https://login.microsoftonline.com/c46e66e6-6816-454a-bb43-ef79d2b722a0/oauth2/v2.0/token

Form:
* grant_type: client_credentials
* client_id: cbf0ebab-cdae-4edd-9d82-5ff9b34fae19
* client_secret: y658Q~PJDt92Ac1I_GCIWi0BJyItiwmH71eEBaiD
* scope: https://core.chirhos.net/.default

This will return an access token for use as a Bearer token to subsequent calls in the Authorization HTTP header:
* Authorization: Bearer [Access Token]

The sandbox endpoint is usually fairly close to production in terms of service features and stability. However, the sandbox has no guaranteed availability and has significant data limits. It can be reached at:

**https://core-sandbox.chirhos.net**

For the sandbox, you will need to start by creating a Silo Master Pass Key. Read more on this in the [Security](Security) page.

### Free

You can also use the Free shared tenant. This has strict limits on quota, but can be used for simple storage that doesn't require the higher security of a dedicated tenant:

Token endpoint: **POST** https://login.microsoftonline.com/c46e66e6-6816-454a-bb43-ef79d2b722a0/oauth2/v2.0/token

Form:
* grant_type: client_credentials
* client_id: a70a7192-5d24-452b-87bd-3f5d66a4e67c
* client_secret: lWM8Q~vtGzL0bvu8lOa0toVeDY3-vgBQBLrdfddu
* scope: https://core.chirhos.net/.default

This will return an access token for use as a Bearer token to subsequent calls in the Authorization HTTP header:
* Authorization: Bearer [Access Token]

The free endpoint can be found at:

**https://core.chirhos.net**

You will need to start by creating a Silo Master Pass Key. Read more on this in the [Security](Security) page.

## Open API

ChiRhos supports Open API. To start, you may want to look at the Open API documentation at: https://core-sandbox.chirhos.net/swagger

## Explorer

ChiRhos also provides an Explorer where you can view and update your schema, items, assets, gates, ACLs and many other features. You can access the Explorer at https://explorer.chirhos.net.

## More Information

Read more about the different features of ChiRhos in the following pages. If this is your first time here, we suggest you start with [Basic Concepts](Basic).

* [Administration](Administration)
* [AI Chat](AI-Chat)
* [AI MCP Tools](AI-MCP-Tools)
* [Assets](Assets)
* [Authentication](Authentication)
* [Basic Concepts](Basic)
* [Bulk Loading](Bulk)
* [Gates](Gates)
* [Basic Data Storage](Items)
* [Querying: ChiRhos JSON Query Language](Querying)
* [Querying: GraphQL](GraphQL)
* [Relationships](Relationships)
* [Security](Security)
* [Traceability](Traceability)
* [Usage Limits](Usage)
