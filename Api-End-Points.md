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
    * Request:
    ```
    @POST URL/login
    ```
    
    `@BODY`: [Login Request](https://github.com/EverestConsulting/contractor-api/wiki/Login-Request)

    * Response:
    
    [Login Response](https://github.com/EverestConsulting/contractor-api/wiki/Login-Response)



* > Logout
    * Request:
    ```
    @DELETE URL/logout
    ```

    * Response:



* > Password Reset
    * Request:
    ```
    @POST URL/password-reset
    ```
    ```
    @BODY 

    {
    "email":""
    }
    ```

    * Response:




*User Entry Points*

* > Register User
    * Request
    ```
    @POST URL/user 
    ```

    `@BODY` [User Registration](https://github.com/EverestConsulting/contractor-api/wiki/User-Registration-Request)

    * Response: 
    [UserEntity](https://github.com/EverestConsulting/contractor-api/wiki/User-Entity)




* > Get User
    * Request
    ```
    @GET URL/user
    ```

    * Response: 
    [UserEntity](https://github.com/EverestConsulting/contractor-api/wiki/User-Entity)



* > Change User
    * Request
    ```
    @PUT URL/user/{userId}
    ```

    `@BODY` [UserEntity](https://github.com/EverestConsulting/contractor-api/wiki/User-Entity)

    * Response: 
    [UserEntity](https://github.com/EverestConsulting/contractor-api/wiki/User-Entity)



* > Delete User
    * Request
    ```
    @DELETE URL/user/{userId}
    ```

    * Response: 




*Job Entry Points*

* > Create Job
    * Request
    ```
    @POST URL/job
    ```

    `@BODY` [Job Entity](https://github.com/EverestConsulting/contractor-api/wiki/Job-Entity)


    * Response: 
    [Job Entity](https://github.com/EverestConsulting/contractor-api/wiki/Job-Entity)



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

    `@BODY` [Job Entity](https://github.com/EverestConsulting/contractor-api/wiki/Job-Entity)

    * Response: 

    [Job Entity](https://github.com/EverestConsulting/contractor-api/wiki/Job-Entity)



* > Delete User
    * Request:
    ```
    @DELETE URL/user/{jobId}
    ```
    * Response: 

