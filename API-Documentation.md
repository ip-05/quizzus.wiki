# `GET /users/{id}`

## Authorization
```
Bearer <JWT AccessToken>
```

## Parameters
### Path
```yaml
id: integer | string
```

## Responses

### 200 (OK)
```json
{
  "id": 0
  "picture": "string"
  "name": "string"
}
```

### 500 (Internal Server Error)
```json
{
  "err": "string"
}
```

# `PATCH /users/me`

## Authorization
```
Bearer <JWT AccessToken>
```

## Request Body
```json
{
  "picture": "string"
  "name": "string"
}
```

## Responses

### 200 (OK)
```json
{
  "id": 0
  "picture": "string"
  "name": "string"
}
```

### 400 (Bad Request)
```json
{
  "err": "string"
}
```

# `DELETE /users/me`

## Authorization
```
Bearer <JWT AccessToken>
```

## Responses

### 200 (OK)
```json
{
  "message": "Successfully deleted"
}
```

# `GET /auth/google`

# `GET /auth/google/callback`

# `GET /games/{id}`

# `GET /games`

# `POST /games/{id}/favorite`

# `PATCH /games`

# `DELETE /games`

# `GET /sessions`

# `GET /sessions/{id}`

# `GET /ws`
