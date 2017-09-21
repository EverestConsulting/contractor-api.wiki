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
@BODY UserEntity
```
```
Response: UserEntity
```

* > Get User
```
@GET URL/user
```
```
Response: UserEntity
```

* > Change User
```
@PUT URL/user/{userId}
```
```
@BODY UserEntity
```
```
Response: UserEntity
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
@BODY
JobEntity
```
```
Response: JobEntity
```

* > Get Job
```
@GET URL/job
```
```
Response: List<JobEntity>
```

* > Change Job
```
@PUT URL/job/{jobId}
```
```
@BODY JobEntity
```
```
Response: JobEntity
```

* > Delete User
```
@DELETE URL/user/{jobId}
```
```
Response: 
```