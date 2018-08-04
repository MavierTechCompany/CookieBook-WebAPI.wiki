### User registration

#### Important information
- Available at URI: `http://localhost:5000/user-management/users`
- Type of success response: `201 Created with user data`
- Type of error response: `404 with error message`
- HTTP method type: `POST`

#### Sending data

- Data are sending in the JSON format.
- Request body consists of:
  - **nick**: `string` that must match the regular expression
  - **login**: `ulong` representing the login hash, parsed to the `string` format
  - **password**: `ulong` representing the password hash, parsed to the `string` format
  - **userEmail**: `ulong` representing the user email hash, parsed to the `string` format

Example of the valid JSON request body:
```json
{
    "nick": "BigBear256",
    "login": "1232315685215976525",
    "password": "1201300456785202340",
    "userEmail": "1123224522563205642"
}
```

#### Receiving data

- If all data in JSON response are valid and user was successfully created, then WebAPI returns `201 Created` with user who has just been created:
```json
{
    "userEmail": 3458618104525265484,
    "userImageId": null,
    "userImage": null,
    "id": 6,
    "nick": "BigBear256",
    "login": 4167459186499150703,
    "salt": "1xegbo+6boGt3QOdZzWxZQI4X4cDROuG7dELxmTfYsSl+vv1j4h9Rj+Wb0yBhGUfln+xGLsGjE4sHr8GWdh8axRsnqXdNUl/KBwol4JC5jgTDmVFZZNZ5obN/H6vWedRLqxhWlRILRObKZwcWNg2AI0ILo974BvXSOKQxxvpH80=",
    "passwordHash": "2t+kuXSQlw/3lX/3+syiZSMkPNOLY1kwXc4ipN8Vz3sn+Y5gfONtLn0zghzbIbYC2zxmdQ+F0w3or6+sgYZ5Vg==",
    "role": "user",
    "restoreKey": "C@ry0?5!jZ@F",
    "createdAt": "2018-08-04T08:50:52.0223276Z"
}
````
It also returns headers, with one of them is a relative path to the new resource: `Location →/users/6`

- If data aren't valid or user already exists, the WebAPI returns `404 Bad Request` with error message.

For example, when the WebAPI receives not valid data:
```json
{
    "Nick": [
        "Nick must starts with the letter and can contains only letters and digits."
    ],
    "Login": [
        "The length of 'Login' must be 20 characters or fewer. You entered 21 characters.",
        "Invalid value!"
    ],
    "Password": [
        "The length of 'Password' must be 20 characters or fewer. You entered 21 characters.",
        "Invalid value!"
    ],
    "UserEmail": [
        "The length of 'User Email' must be 20 characters or fewer. You entered 21 characters.",
        "Invalid value!"
    ]
}
````

***