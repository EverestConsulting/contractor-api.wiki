# Description of response rules based on HTTP actions against API:

`@POST Request`

* Success

    Status:
    `201 Created`

    Data: 
    `Created Entity`

* Error

    Status:
    `400 Bad Request` OR `500 Internal Server Error`

`@GET Request`

* Success

    Status:
    `200 OK`

    Data: 
    `Requested Entity`

* Error

    Status:
    `404 Resource not found`


`@PUT Request`

* Success

    Status:
    `200 OK`

    Data: 
    `Updated Entity`

* Error

    Status:
    `400 Bad Request` OR `404 Resource not found` OR `500 Internal Server Error`

`@DELETE Request`

* Success

    Status:
    `204 No Content`

    Data: 
    `Updated Entity`
