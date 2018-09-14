### Password update

#### Important information
- Available at URI: `http://localhost:5000/user-management/users/{id}/password`
- Type of success response: `204 No Content`
- Type of error response:
  - `400 with error message`
  - `403 Forbidden`
- HTTP method type: `PUT`

#### Sending data
- The data is sent in JSON format.
- Request body consists of:
  - **password**: `ulong` representing the password hash, parsed to the `string` format


**WORK IN PROGRESS**