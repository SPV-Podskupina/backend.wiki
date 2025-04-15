# At a glance

| **Call**         | **Description**    | **Middleware**   | **Parameters**            | **Implemented**        |
|----------------------|--------------------|------------------|---------------------------|------------------------|
| [`register`](#register) | Create a new user  | `verifyAge`*, `uniqueUsername` | `username`, `password`, `mail`, `photo` | 🛠️
| [`login`](#login)    | Authenticate user  | None             | `username`, `password`    | 🛠️
| [`logout`](#logout)  | Logout user        | JWTCheck         | None                      | 🛠️
| [`get`](#get)        | Get user by id     | None             | `user_id`                 | 🛠️
| [`get_all`](#getall) | Retrieve all users | None             | None                      | 🛠️
| `update`             | Update user info   | `JWTCheck`       | `user_id`, `username`, `photo`, `mail`, `admin`, `balance` | ❓
| `delete`             | Delete user        | `JWTCheck`       | `user_id`                 |❓
| `reset_password`     | Change password    | `JWTCheck`       | `old_password`, `new_password` | ❌
| `add_friend`         | Add a friend       | `JWTCheck`       | `username`                | ❌
| `remove_friend`      | Remove a friend    | `JWTCheck`       | `username`                | ❌
| `modify_balance`     | Modify balance     | `JWTCheck`       | `balance_amount`          | ❌
| `buy_cosmetic`       | Buy cosmetic       | `JWTCheck`       | `cosmetic_id`             | ❌
| [`get_top_balance`](#get_top_balance)| Get top users by balance | None         | `count`                   | 🛠️

*Note: Verify age is as of now not yet implemented.

| **Legend**                                    |
|-----------------------------------------------|
|✅ - Implemented and fully tested             |
|🛠️ - Implemented and tested by developer      |
|❓ - Implemented but not tested               |
|❌ - Not implemented                          |

# In depth description

### In-depth Description of User API

<a id="register" style="display:none;"></a>

---

#### 1. **POST /register** 
- **Function:** `userController.create()`
- **Description:**
    - This endpoint is responsible for creating a new user.
    - It validates if the required fields (`username`, `password`, and `mail`) are provided.
    - If the username is already taken, it returns an error. If the username is available, the password is hashed and the user is created in the database.
    - A JWT token is generated and returned to the user upon successful registration.
- **Parameters:**
    - `username` (string): The unique username chosen by the user.
    - `password` (string): The user's chosen password (hashed before saving).
    - `mail` (string): The user's email address.
    - `photo` (string, optional): Path to the user's profile picture (defaults to a placeholder if not provided).
- **Example Request:**
    ```bash
    POST /user/register
    Content-Type: application/json

    {
        "username": "john_doe",
        "password": "password123",
        "mail": "john@example.com",
        "photo": "path/to/profile.jpg"
    }
    ```
- **Example Response (Success - 201):**
    ```json
    {
        "message": "Created user successfully",
        "token": "<JWT_token>"
    }
    ```
- **Example Response (Error - 400):**
    ```json
    {
        "message": "Please provide a username, password, and mail"
    }
    ```
- **Example Response (Error - 409):**
    ```json
    {
        "message": "Username already taken",
        "username": "john_doe"
    }
    ```
- **Example Response (Error - 500):**
    ```json
    {
        "message": "Error when creating user",
        "error": "<error_details>"
    }
    ```

<a id="login" style="display:none;"></a>

---
#### 2. **POST /user/login**
- **Function:** `userController.login()`
- **Description:**
    - This endpoint authenticates the user by checking if the provided `username` and `password` match any user in the database.
    - If the credentials are valid, a JWT token is generated and returned to the user for further authenticated requests.
- **Parameters:**
    - `username` (string): The username of the user.
    - `password` (string): The password of the user.
- **Example Request:**
    ```bash
    POST /login
    Content-Type: application/json

    {
        "username": "john_doe",
        "password": "password123"
    }
    ```
- **Example Response (Success - 200):**
    ```json
    {
        "token": "<JWT_token>",
        "user": {
            "user_id": "<user_id>",
            "username": "john_doe",
            "mail": "john@example.com"
        }
    }
    ```
- **Example Response (Error - 401):**
    ```json
    {
        "message": "Wrong username or password"
    }
    ```

<a id="logout" style="display:none;"></a>

---

#### 3. **POST /user/logout**
- **Function:** `userController.logout()`
- **Description:**
    - This endpoint logs the user out by invalidating the current JWT token.
    - The token is added to a blacklist to prevent further use.
    - The user must provide the JWT token in the **Authorization** header as a Bearer token.
    - It also returns the user ID for confirmation of the logged-out user.
- **Parameters:**
    - **Authorization header** (required): The JWT token must be provided in the request's `Authorization` header in the format:
        ```
        Authorization: Bearer <JWT_token>
        ```
- **Example Request:**
    ```bash
    POST /logout
    Authorization: Bearer <JWT_token>
    ```
- **Example Response (Success - 200):**
    ```json
    {
        "message": "Logged out user",
        "user_id": "<user_id>"
    }
    ```
- **Example Response (Error - 401):**
    ```json
    {
        "message": "Not logged in"
    }
    ```
-  [**JWT related responses**](https://github.com/SPV-Podskupina/backend/wiki/JWT-Related-responses)
---

<a id="get" style="display:none;"></a>

---

#### 4. **GET /users/:id**
- **Function:** `userController.show()`
- **Description:**
    - This endpoint retrieves the details of a specific user based on their `id`.
    - It populates the `cosmetics` and `friends` fields of the user for a complete profile.
- **Parameters:**
    - `id` (string): The unique identifier of the user.
- **Example Request:**
    ```bash
    GET /users/user_id_1
    ```
- **Example Response (Success - 200):**
    ```json
    {
       "_id": "67fe82fe89f1f15e6a02e757",
       "username": "john_doe",
       "password": <password_hash>,
       "picture_path": "default",
       "joined": "2025-04-15T16:02:06.972Z",
       "admin": false,
       "balance": 1000,
       "border": null,
       "banner": null,
       "cosmetics": [...],
       "friends": [...],
       "__v": 0
    }
    ```
- **Example Response (Error - 404):**
    ```json
    {
        "message": "No such user"
    }
    ```
- **Example Response (Error - 500):**
    ```json
    {
        "message": "Error when getting user.",
        "error": "<error_details>"
    }
    ```

<a id="getall" style="display:none;"></a>

---

#### 5. **GET /users**
- **Function:** `userController.list()`
- **Description:**
    - This endpoint retrieves a list of all users.
    - It populates the `cosmetics` and `friends` fields of each user for a complete profile.
- **Example Request:**
    ```bash
    GET /users
    ```
- **Example Response (Success - 200):**
    ```json
    [
        {
            "_id": "user_id_1",
            "username": "john_doe",
            "password": <password_hash>,
            "picture_path": "default",
            "joined": "2025-04-15T16:02:06.972Z",
            "admin": false,
            "balance": 1000,
            "border": null,
            "banner": null,
            "cosmetics": [...],
            "friends": [...]
        },
        {
            "_id": "user_id_2",
            "username": "jane_doe",
            "password": <password_hash>,
            "picture_path": "default",
            "joined": "2025-04-15T16:02:06.972Z",
            "admin": false,
            "balance": 800,
            "border": null,
            "banner": null,
            "cosmetics": [...],
            "friends": [...]
        }
    ]
    ```
- **Example Response (Error - 500):**
    ```json
    {
        "message": "Error getting users",
        "error": "<error_details>"
    }
    ```

<a id="get_top_balance" style="display:none;"></a>

---

#### 13. **GET /users/get_top_balance/:count**
- **Function:** `userController.getTopBalance()`
- **Description:**
    - This endpoint retrieves a list of the top `count` users sorted by their `balance` in descending order.
- **Parameters:**
    - `count` (integer): The number of top users to retrieve.
- **Example Request:**
    ```bash
    GET /users/get_top_balance/5
    ```
- **Example Response (Success - 200):**
    ```json
[
        {
            "_id": "user_id_1",
            "username": "john_doe",
            "password": <password_hash>,
            "picture_path": "default",
            "joined": "2025-04-15T16:02:06.972Z",
            "admin": false,
            "balance": 1000,
            "border": null,
            "banner": null,
            "cosmetics": [...],
            "friends": [...]
        },
        {
            "_id": "user_id_2",
            "username": "jane_doe",
            "password": <password_hash>,
            "picture_path": "default",
            "joined": "2025-04-15T16:02:06.972Z",
            "admin": false,
            "balance": 800,
            "border": null,
            "banner": null,
            "cosmetics": [...],
            "friends": [...]
        }
    ]
    ```
- **Example Response (Error - 500):**
    ```json
    {
        "message": "Error getting users.",
        "error": "<error_details>"
    }
    ```


### Notes:

- **JWT Token:** The token is returned in the response body after successful login or registration. It must be included in the `Authorization` header as `Bearer <JWT_token>` for all authenticated requests.
- The **Authorization header** should be included in the request for the `logout` endpoint to successfully log the user out by invalidating the JWT token.

**Coming soon (2-5 bussiness days)**

<a><img src="https://github.com/user-attachments/assets/cc53bc66-04cc-4986-95a2-93416da0a91b" alt="Construction" width="25%"/></a>



