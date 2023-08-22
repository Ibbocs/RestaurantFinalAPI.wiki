# Table API Documentation

This documentation provides details about the Table API endpoints for managing tables.

## Get All Tables
### URL: `GET /api/Table/GetAllTable`
Gets all tables.

#### Parameters
- `isDelete` (boolean, optional): Flag to include deleted items.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Get Table by ID
### URL: `GET /api/Table/GetTable/{Id}`
Gets a specific table by ID.

#### Parameters
- `Id` (string): ID of the table.
- `isDelete` (boolean, optional): Flag to include deleted items.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Create Table
### URL: `POST /api/Table/CreateTable`
Creates a new table.

#### Request Body
- `model` (TableCreateDTO): Table information.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Update Table
### URL: `PUT /api/Table/UpdateTable`
Updates an existing table.

#### Request Body
- `model` (TableUpdateDTO): Updated table information.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Change Occupied Status for Table
### URL: `PUT /api/Table/tables/{id}/status`
Changes the occupied status for a table.

#### Parameters
- `id` (string): ID of the table.

#### Request Body
- `isOccupied` (boolean): New occupied status.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Delete Table
### URL: `DELETE /api/Table/DeleteTable/{Id}`
Deletes a table.

#### Parameters
- `Id` (string): ID of the table to delete.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

---

### Note

- This API controller includes authentication, and only users with the `Admin` role can access its endpoints.

## Data Transfer Objects (DTOs)

### TableUpdateDTO
- `TableId` (string): ID of the table to update.
- `TableName` (string): Updated name of the table.
- `Capacity` (int): Updated capacity of the table.
- `Description` (string): Updated description of the table.

### TableGetDTO
- `Id` (Guid): ID of the table.
- `TableName` (string): Name of the table.
- `Capacity` (int): Capacity of the table.
- `Description` (string): Description of the table.
- `IsOccupied` (bool): Occupied status of the table.
- `IsReserved` (bool): Reserved status of the table.

### TableCreateDTO
- `TableName` (string): Name of the table.
- `Capacity` (int): Capacity of the table.
- `Description` (string): Description of the table.
