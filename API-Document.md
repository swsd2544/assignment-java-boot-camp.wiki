## Shopping API

***

### Authentication
#### POST /api/auth/signup
Body: 
```
{
    "username": [username],
    "email": [email],
    "password": [password]
}
```
Responses:
```
200 OK 
{
    "message": "User registered successfully!"
}
```
400 Bad Request: Invalid body (Missing username or password)  

---
#### POST /api/auth/signin
Body:   
```
{
    "username": [username],
    "password": [password]
}
```
Responses:  
```
200 OK 
{
    "id": [id],
    "username": [username],
    "email": [email],
    "roles": [[ROLE]]      ---> ENUM(ROLE_USER, ROLE_ADMIN, ROLE_MODERATOR)
}
cookies['X-Access-Token'] = access_token
```
400 Bad Request: Invalid body (Missing username or password)  
401 Unauthorized: Invalid username or password  

---
#### POST /api/auth/signout
Response:  
```
200 OK 
{
    "message": "You've been signed out!"
}
DELETE cookies['X-Access-Token']
```

***


### Product
#### GET /api/product
Authorization: Bearer  
Responses:  
```
200 OK 
[
    {
        "id": [id],
        "name": [name],
        "description": [description],
        "merchantName": [merchantName],
        "price": [price],
        "amount": [amount]
    },
]
```
401 Unauthorized: No include bearer token / token verification failed

---
#### GET /api/product/{id}
Authorization: Bearer  
Responses:  
```
200 OK 
{
    "id": [id],
    "name": [name],
    "description": [description],
    "merchantName": [merchantName],
    "price": [price],
    "amount": [amount]
}
```
401 Unauthorized: No include bearer token / token verification failed 
404 Not Found: Product ID not found

---
#### POST /api/product/
Authorization: Bearer  
Role: ADMIN or MODERATOR  
Responses:  
```
200 OK 
{
    "id": [id],
    "name": [name],
    "description": [description],
    "merchantName": [merchantName],
    "price": [price],
    "amount": [amount]
}
```
401 Unauthorized: No include bearer token / token verification failed 
403 Forbidden: Not have role required for this endpoint 