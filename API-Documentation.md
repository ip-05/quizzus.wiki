# `GET` /users/{id}

___

**Authorization**
```
Bearer <JWT AccessToken>
```
___

**Parameters**

- Path
```yaml
id: integer | "me"
```
___

**Responses**

- 200 (OK)
```json
{
  "id": 0
  "picture": "string"
  "name": "string"
}
```

- 500 (Internal Server Error)
```json
{
  "err": "string"
}
```
___

# `PATCH` /users/me
___
**Authorization**
```
Bearer <JWT AccessToken>
```
___

**Request Body**
```json
{
  "picture": "string"
  "name": "string"
}
```
___

**Responses**

- 200 (OK)
```json
{
  "id": 0
  "picture": "string"
  "name": "string"
}
```

- 400 (Bad Request)
```json
{
  "err": "string"
}
```
___

# `DELETE` /users/me

___
**Authorization**
```
Bearer <JWT AccessToken>
```
___

**Responses**

- 200 (OK)
```json
{
  "message": "Successfully deleted"
}
```
___

# `GET` /auth/google

# `GET` /auth/google/callback

# `GET` /games/{id}

# `GET` /games

# `POST` /games/{id}/favorite

# `PATCH` /games

# `DELETE` /games

# `GET` /sessions

# `GET` /sessions/{id}

# `GET` /ws
