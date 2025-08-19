
## Introduction
The Aida platform provides a set of APIs for managing licenses, subscriptions, and other services.  
To make it easier for developers and administrators to explore and test these APIs, Aida offers a built-in **Swagger UI**.  
This documentation will guide you through the process of using Swagger UI to authenticate, authorize, and test API endpoints effectively.

---

## Accessing Swagger UI
Go to the following URL in your browser:

```
http://<base_url>/aida/api/api-docs.php
```

This will display the Swagger UI-based API documentation as shown in the application.

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/01.png)


---

## Authenticate
1. Expand the **authenticate** tab. 

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/02.png)
 
2. Click the **“Try it out”** button.  

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/03.png)

3. Enter the **username** and **password** of your API user, then click **Execute**.  
4. Swagger will return a response containing both an **auth_token** and a **refresh_token**. 

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/04.png)
 
   - Save both tokens for future use.

---

## Authorize
1. Click on the **Authorize** button in Swagger UI.  

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/05.png)

2. A popup will appear.  

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/06.png)

3. Enter the `auth_token` received during authentication.  
4. Click **Authorize** and close the popup. 

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/06.png)


![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/07.png)
 
   - The token is now active for all subsequent requests.

---

## Requesting Other API Calls
You can now test other API endpoints using Swagger UI.

### Example 1: Channel Control
1. Expand the **channelControl** endpoint.  

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/08.png)

2. Click the **Schema** button to view required request parameters.  

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/09.png)

3. Click **Try it out**.  

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/09.png)

4. Enter the required JSON payload with proper values and click **Execute**. 

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/10.png)
 
5. The response will return in JSON format. 

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/11.png)
 

### Example 2: List All Clusters
1. Expand the **getClusters** endpoint.  

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/12.png)

2. Click **Try it out**.  

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/12.png)

3. Since no parameters are required, simply click **Execute**.  
4. The response will return a list of all clusters in JSON format.  

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/13.png)


---

## Token Expiry
- The `auth_token` is valid only for a limited period (e.g., 15 minutes).  
- Once expired, all requests will fail with a **401 Unauthorized** error.

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/14.png)
  
- At this point, you must refresh the token using the `refresh_token`.  

---

## Refresh Token
The refresh token allows you to generate a new `auth_token` without logging in again.

1. Expand the **refreshToken** endpoint. 

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/15.png)
 
2. Click **Try it out**.  
3. Enter the `refresh_token` obtained during authentication.  

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/16.png)

4. Click **Execute**.  
5. A new `auth_token` will be returned.  

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/swagger/17.png)



⚠️ If the `refresh_token` is invalid or expired, you must **re-authenticate** with your username and password.  

---

## Conclusion
Using Swagger UI, Aida makes it easy to authenticate, authorize, and test API requests without needing external tools.  
- Use the **auth_token** for secure requests.  
- Refresh tokens when they expire.  
- Explore endpoints interactively to understand request/response formats.  

This workflow ensures seamless interaction with the Aida API while maintaining security and efficiency.
