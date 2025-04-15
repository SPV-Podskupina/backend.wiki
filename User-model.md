# Code representation

```js
User {
  user_id: ObjectID;
  username: String;
  password: String;
  picture_path: String;
  email: String;
  admin: Boolean;
  balance: Number;
  border: ObjectID;
  banner: ObjectID;
  cosmetics: [ ObjectID ];
  friends: [ ObjectID ];
}
```

# Field descriptions

| **Field**     | **Description**                                                                                                                                  | **Default Value**      |
|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|
| `user_id`     | Reference to the user in the database, generated automatically. Typically not given in API calls except when looking for an instance of the user. Assigned by the system. | N/A                    |
| `username`    | The name chosen by the user to identify themselves within the system. The username is a unique string and is used for logging in and interacting with the platform. | N/A |
| `password`    | Password that user chooses upon logging in to secure their account, stored in the database in its hashed form.                                  | N/A |
| `picture_path`| A string containing the file path or URL to the user's profile picture. This image can be displayed in the user's profile and other areas. User can use a default picture. | Default url |
| `email`       | The user's email address, used for account verification, password recovery, notifications, and other system communications.                      | N/A |
| `admin`       | A boolean value indicating whether the user has administrator privileges.                                                                        | `false`                |
| `balance`     | The user's balance of virtual currency, used for playing games or purchasing cosmetics.                                                         | `0`                    |
| `border`      | Currently equiped border | `null`
| `banner`      | Currently equiped banner | `null`
| `cosmetics`   | An array of ObjectIDs representing the cosmetic items owned by the user. Cosmetics are non-functional items that enhance the user's profile and appear in games. | Empty array `[]`       |
| `friends`     | An array of ObjectIDs representing other users who are friends with this user. The user can add, remove, and interact with friends.              | Empty array `[]`       |
