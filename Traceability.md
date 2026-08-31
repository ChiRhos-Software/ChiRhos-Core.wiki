For every call made to ChiRhos using the HTTP endpoints, a set of headers are returned. These include various information on costs and traceability for auditing purposes. These headers include:

* ChiRhos-Cost
  * The cost of the call in ChiRhos credits
* ChiRhos-Duration
  * The duration of the call on the server. This can be useful to determine whether a slow returning call is the result of time taken on the ChiRhos service side, the client side or in communication latency.
* ChiRhos-TransactionId
  * Every transation has a unique identifier. This is also stamped onto the metadata of any item that is created/updated/deleted. This enables any data change to be traced.
* ChiRhos-XXX
  * There many be any number of other informative headers included.