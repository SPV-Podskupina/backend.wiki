- **Example Response (Error - 401):**
    ```json
    {
        "message": "Missing JWT token"
    }
    ```

*Description:* token was not provided.

- **Example Response (Error - 403):**
    ```json
    {
        "message": "Token has been revoked"
    }
    ```

*Description:* provided token was used in a logout operation and is no longer valid.

- **Example Response (Error - 401):**
    ```json
    {
        "message": "Invalid JWT token"
    }
    ```

*Description:* provided token is not valid.
