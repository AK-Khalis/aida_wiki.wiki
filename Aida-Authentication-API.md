# Authentication API

This API is used to authenticate a user and retrieve an `auth_token` and `refresh_token`.

---

## Endpoint

**POST**  
```
http://<base_url>/aida/api/authenticate
```

---

## Request

### Headers
```http
Accept: application/json
Content-Type: application/json
```

### Body
```json
{
  "username": "123456",
  "password": "password"
}
```

### Example cURL
```bash
curl -X 'POST'   'http://<base_url>/aida/api/authenticate'   -H 'accept: application/json'   -H 'Content-Type: application/json'   -d '{
    "username": "123456",
    "password": "password"
  }'
```

---

## Response

### HTTP Status
`200 OK`

### Body
```json
{
  "responseCode": 1,
  "auth_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
  "refresh_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
  "tokenExpiresOn": "2025-08-19T05:26:28Z"
}
```

---

## Response Fields

| Field          | Type   | Description                                      |
|----------------|--------|--------------------------------------------------|
| `responseCode` | int    | Status of the request (1 = success, 0 = failure) |
| `auth_token`   | string | JWT token used for authenticating requests       |
| `refresh_token`| string | Token used to refresh the `auth_token`           |
| `tokenExpiresOn` | string (ISO 8601) | Expiry timestamp of the token       |

---

## Notes

- Use the `auth_token` in the `Authorization` header for subsequent API calls:
  ```
  Authorization: Bearer <auth_token>
  ```
- The `refresh_token` can be used to obtain a new `auth_token` when it expires.
- Tokens are time-bound and will expire at the `tokenExpiresOn` timestamp.

## 📘 Note

For more details, users can check the built-in Swagger documentation available in the AIDA application:

```
http://<base_url>/aida/api/api-docs.php
```

### 🔹 Sample Test Instructions with Swagger  
You can also refer to the sample usage guide here:  
[Swagger UI Documentation Guide](https://github.com/AK-Khalis/aida_wiki/wiki/Aida-API-documentation-with-swagger-ui)

