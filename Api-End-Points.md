****Api End Points****

> Contractor Api URL:

```
{{ip}}/contractor-api/api/v1
```

> Headers

```
"Accept" : "application/json" 
"Content-Type" : "application/json"
"Authorization" : "Bearer {{token}}"
```

**Session Entry Points:**

* > Login

```
@POST URL/login
```
```
@BODY 

{
"email":"",
"password": ""
}
```
```
Response:
{
"token":"",
"created":"",
"validUntil":""
}
```
* > Logout
```
@DELETE URL/logout
```

* > Password Reset
```
@POST URL/password-reset
```
```
@BODY 

{
"email":""
}
```
```
Response:

```

*User Entry Points*

* > Register User
```
@POST URL/user 
```
```
@BODY [UserEntity](https://github.com/EverestConsulting/contractor-api/wiki/User-Entity)
```
```
Response: [UserEntity](https://github.com/EverestConsulting/contractor-api/wiki/User-Entity)
```

* > Get User
```
@GET URL/user
```
```
Response: [UserEntity](https://github.com/EverestConsulting/contractor-api/wiki/User-Entity)
```

* > Change User
```
@PUT URL/user/{userId}
```
```
@BODY [UserEntity](https://github.com/EverestConsulting/contractor-api/wiki/User-Entity)
```
```
Response: [UserEntity](https://github.com/EverestConsulting/contractor-api/wiki/User-Entity)
```

* > Delete User
```
@DELETE URL/user/{userId}
```
```
Response: 
```

*Job Entry Points*

* > Create Job
```
@POST URL/job
```
```
@BODY [Job Entity](https://github.com/EverestConsulting/contractor-api/wiki/Job-Entity)
```
```
Response: [Job Entity](https://github.com/EverestConsulting/contractor-api/wiki/Job-Entity)
```

* > Get Job
    * Request
```
@GET URL/job
```
    * Response: 
    List<[Job Entity](https://github.com/EverestConsulting/contractor-api/wiki/Job-Entity)>


* > Change Job
    * Request:
```
@PUT URL/job/{jobId}
```
```
@BODY [Job Entity](https://github.com/EverestConsulting/contractor-api/wiki/Job-Entity)
```
    * Response: 

    [Job Entity](https://github.com/EverestConsulting/contractor-api/wiki/Job-Entity)


* > Delete User
    * Request:
    ```
    @DELETE URL/user/{jobId}
    ```
    * Response: 

