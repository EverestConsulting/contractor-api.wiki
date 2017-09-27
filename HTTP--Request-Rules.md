# Description of rules while performing api request:

* ### All requests **must** have following headers:

`Accept`:`application/json`

`Content-Type`:`application/json`

`Authorization` : `Bearer tokenReceivedWhilePerformingLogin`

* ### Requests available without `Authorization` header are :

`/login`

`/password-reset`

`/category`

`/version-info`


### * All `@POST` Request **must** have valid Entity sent as json body.

### * All `@PUT` Request **must** have valid Entity sent as json body and follow link rule: `/url/entityId` .

### * All `@DELETE` request must follow link rule: `/url/entityId` .

