# 🔄 Refresh Token API

## **Endpoint**
```
POST http://<base_url>/aida/api/refreshToken
```

## **Request Headers**
```http
Accept: application/json  
Content-Type: application/json
```

## **Request Body**
```json
{
  "refresh_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
}
```

## **cURL Example**
```bash
curl -X 'POST'   'http://<base_url>/aida/api/refreshToken'   -H 'accept: application/json'   -H 'Content-Type: application/json'   -d '{
    "refresh_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
  }'
```

---

## **Successful Response**
**Code:** `200 OK`  

### Response Body
```json
{
  "status": true,
  "message": "Token valid",
  "auth_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
}
```

### Response Headers
```http
cache-control: no-store,no-cache,must-revalidate
connection: Keep-Alive
content-length: 288
content-type: text/html; charset=UTF-8
date: Tue, 19 Aug 2025 04:27:33 GMT
expires: Thu, 19 Nov 1981 08:52:00 GMT
keep-alive: timeout=5, max=100
pragma: no-cache
server: Apache/2.4.51 (Unix) OpenSSL/1.1.1l PHP/7.3.33 mod_perl/2.0.11 Perl/v5.32.1
x-powered-by: PHP/7.3.33
```

---

## **Usage Notes**
- Use the `refresh_token` received during authentication to get a new `auth_token`.
- The `auth_token` returned here should be used in subsequent API calls until it expires.
- If the refresh token is invalid or expired, you will need to re-authenticate.

## 📘 Note

For more details, users can check the built-in Swagger documentation available in the AIDA application:

```
http://<base_url>/aida/api/api-docs.php
```

### 🔹 Sample Test Instructions with Swagger  
You can also refer to the sample usage guide here:  
[Swagger UI Documentation Guide](https://github.com/AK-Khalis/aida_wiki/wiki/Aida-API-documentation-with-swagger-ui)

