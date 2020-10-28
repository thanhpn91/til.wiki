Comparison between GraphQL, RPC and REST

As most software developer know, most common models using to communicate between client and server are REST and RPC.

**REST**:
- REST is web architecture that uses HTTP protocol
- Data can be available in JSON/XML/Text format
- All request follows define URL, to request data from server, communication can be classified as GET, PUT, UPDATE, DELETE
- With a REST API, you would typically gather data by accessing multiple endpoints, these could be "/users/all" or "/users/id", that returns all user or specific user by id

```
GET /users/all
POST /login
UPDATE /user/id/email
DELETE /resource/1
```

**RPC**: 
- the idea is that we can invoke a function/method on a remote server

```
GET /getAllUsers
POST /loginWithCredential
UPDATE /updateUserInfo
DELETE /deleteResource
``` 

**GraphQL**:
- It's more like query language, where you can get specific data. The problem with REST API is that of over and under fetching. An endpoint with specific data is the only way to communicate. Thinking about how many time you get to call multiple endpoint in REST API to get all the data you need. For GraphQL, thinking of getting data in graph, not end points, query multiple data from single query is available.