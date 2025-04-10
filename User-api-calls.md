# At a glance

| **Function**         | **Description**    | **Middleware**   | **Parameters**            | **Implemented**        |
|----------------------|--------------------|------------------|---------------------------|------------------------|
| `register`           | Create a new user  | `verifyAge`, `uniqueUsername` | `username`, `password`, `mail`, `photo` | 🛠️
| `login`              | Authenticate user  | None             | `username`, `password`    | 🛠️
| `logout`             | Logout user        | JWTCheck         | None                      | 🛠️
| `get`                | Get user by id     | None             | `user_id`                 | ❓
| `get_all`            | Retrieve all users | None             | None                      | ❌
| `update`             | Update user info   | `JWTCheck`       | `user_id`, `username`, `photo`, `mail`, `admin`, `balance` | ❓
| `delete`             | Delete user        | `JWTCheck`       | `user_id`                 |❓
| `reset_password`     | Change password    | `JWTCheck`       | `old_password`, `new_password` | ❌
| `add_friend`         | Add a friend       | `JWTCheck`       | `username`                | ❌
| `remove_friend`      | Remove a friend    | `JWTCheck`       | `username`                | ❌
| `modify_balance`     | Modify balance     | `JWTCheck`       | `balance_amount`          | ❌
| `buy_cosmetic`       | Buy cosmetic       | `JWTCheck`       | `cosmetic_id`             | ❌
| `get_top_balance`    | Get top users by balance | None         | `count`                   | ❌

✅ - Implemented and fully tested
🛠️ - Implemented and tested by developer
❓ - Implemented but not tested
❌ - Not implemented

# In depth description

### In-depth Description of User API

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
- **Returns:**
    - **Success (201):**
        ```json
        {
            "message": "Created user successfully",
            "token": "<JWT_token>"
        }
        ```
    - **Error (400):**
        ```json
        {
            "message": "Please provide a username, password, and mail"
        }
        ```
    - **Error (401):**
        ```json
        {
            "message": "Username already taken",
            "username": "<existing_username>"
        }
        ```
    - **Error (500):**
        ```json
        {
            "message": "Error when creating user",
            "error": "<error_details>"
        }
        ```

---

#### 2. **POST /login**
- **Function:** `userController.login()`
- **Description:**
    - This endpoint authenticates the user by checking if the provided `username` and `password` match any user in the database.
    - If the credentials are valid, a JWT token is generated and returned to the user for further authenticated requests.
- **Parameters:**
    - `username` (string): The username of the user.
    - `password` (string): The password of the user.
- **Returns:**
    - **Success (200):**
        ```json
        {
            "token": "<JWT_token>",
            "user": {
                "user_id": "<user_id>",
                "username": "<username>",
                "mail": "<email>"
            }
        }
        ```
    - **Error (401):**
        ```json
        {
            "message": "Wrong username or password"
        }
        ```

---

#### 3. **POST /logout**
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
- **Returns:**
    - **Success (200):**
        ```json
        {
            "message": "Logged out user",
            "user_id": "<user_id>"
        }
        ```
    - **Error (403):**
        ```json
        {
            "message": "Not logged in"
        }
        ```


**Coming soon (2-5 bussiness days)**
<a><img src="https://github.com/user-attachments/assets/cc53bc66-04cc-4986-95a2-93416da0a91b" alt="Construction" width="25%"/></a>



