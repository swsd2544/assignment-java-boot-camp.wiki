## Shopping API
### Authentication
---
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
200 OK {
    "id": [id],
    "username": [username],
    "email": [email],
    "roles": [[ROLE]]      ---> ENUM(ROLE_USER, ROLE_ADMIN, ROLE_MODERATOR)
}
cookies['X-Access-Token'] = access_token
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
200 OK {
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
```
200 OK {
    "message": "You've been signed out!"
}
DELETE cookies['X-Access-Token']
```

### Product
