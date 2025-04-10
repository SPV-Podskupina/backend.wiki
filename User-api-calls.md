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

** Coming soon **
(2-5 bussiness days)

<a><img src="https://github.com/user-attachments/assets/cc53bc66-04cc-4986-95a2-93416da0a91b" alt="Construction" width="25%"/></a>



