# Role API Documentation

This documentation provides details about the Role API endpoints for managing roles.

## Get All Roles
### URL: `GET /api/Role`
Gets all roles.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Get Role by ID
### URL: `GET /api/Role/{id}`
Gets a specific role by ID.

#### Parameters
- `id` (string): ID of the role.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Create Role
### URL: `POST /api/Role`
Creates a new role.

#### Request Body
- `name` (string): Name of the role.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Update Role
### URL: `PUT /api/Role/{id}`
Updates an existing role.

#### Parameters
- `id` (string): ID of the role.

#### Request Body
- `name` (string): New name for the role.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Delete Role
### URL: `DELETE /api/Role/{id}`
Deletes a role.

#### Parameters
- `id` (string): ID of the role to delete.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

---

### Note

- This API controller requires authentication with the `Admin` role.

## Data Transfer Objects (DTOs)

No specific DTOs are mentioned in the provided code.

## Response\<T\> Class

The `Response<T>` class is not mentioned in this API controller, but it's used for returning response data and status codes in a consistent manner throughout the application.
