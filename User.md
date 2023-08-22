# User API Documentation

This documentation provides details about the User API endpoints for managing users and their roles.

## Create User
### URL: `POST /api/User`
Creates a new user.

#### Request Body
- `model` (CreateUserDto): Create user information.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Update Password
### URL: `PUT /api/User/update-password`
Updates the password for a user.

#### Parameters
- `userId` (string): ID of the user.
- `token` (string): Password reset token.
- `newPassword` (string): New password.

#### Response
- Status Code: `200 OK`

## Get All Users
### URL: `GET /api/User`
Gets all users.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Get Roles to User
### URL: `GET /api/User/get-roles-to-user/{Id}`
Gets the roles assigned to a user.

#### Parameters
- `Id` (string): ID of the user.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Assign Role to User
### URL: `POST /api/User/assign-role-to-user`
Assigns roles to a user.

#### Request Body
- `UserId` (string): ID of the user.
- `Roles` (string[]): Roles to assign.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Update User
### URL: `PUT /api/User/update-user`
Updates user information.

#### Request Body
- `model` (UserUpdateDTO): Updated user information.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Delete User
### URL: `DELETE /api/User/delete-to-user`
Deletes a user.

#### Parameters
- `UserIdOrName` (string): ID or name of the user to delete.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

---

### Note

- This API controller requires authentication.
- Access to certain endpoints is restricted to users with the `Admin` role.

## Data Transfer Objects (DTOs)

### CreateUserDto
- `UserName` (string): Username of the user.
- `FirstName` (string): First name of the user.
- `LastName` (string): Last name of the user.
- `Email` (string): Email of the user.
- `Password` (string): Password of the user.

### UserGetDTO
- `Id` (string): ID of the user.
- `FirstName` (string): First name of the user.
- `LastName` (string): Last name of the user.
- `UserName` (string): Username of the user.
- `Email` (string): Email of the user.
- `BirthDate` (DateTime): Birth date of the user.

### UserUpdateDTO
- `UserId` (string): ID of the user.
- `UserName` (string): Username of the user.
- `FirstName` (string): First name of the user.
- `LastName` (string): Last name of the user.
- `Email` (string): Email of the user.
- `BirthDate` (DateTime): Birth date of the user.
