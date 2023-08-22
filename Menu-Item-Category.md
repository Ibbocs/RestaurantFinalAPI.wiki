# MenuItemCategory API Documentation

This documentation provides details about the MenuItemCategory API endpoints for managing menu item categories.

## Get All Menu Item Categories
### URL: `GET /api/MenuItemCategory/GetAllMenuItemCategory`
Gets all menu item categories.

#### Parameters
- `isDelete` (boolean, optional): Flag to include deleted categories.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Get Menu Item Category by ID
### URL: `GET /api/MenuItemCategory/GetMenuItemCategory/{Id}`
Gets a specific menu item category by ID.

#### Parameters
- `Id` (string): ID of the menu item category.
- `isDelete` (boolean, optional): Flag to include deleted categories.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Create Menu Item Category
### URL: `POST /api/MenuItemCategory/CreateMenuItemCategory`
Creates a new menu item category.

#### Request Body
- `model` (MenuItemCategoryCreateDTO): Category creation model.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Update Menu Item Category
### URL: `PUT /api/MenuItemCategory/UpdateMenuItemCategory`
Updates an existing menu item category.

#### Request Body
- `model` (MenuItemCategoryUpdateDTO): Category update model.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Delete Menu Item Category
### URL: `DELETE /api/MenuItemCategory/DeleteMenuItemCategory/{Id}`
Deletes a menu item category.

#### Parameters
- `Id` (string): ID of the menu item category to delete.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

---

## Data Transfer Objects (DTOs)

### MenuItemCategoryCreateDTO
- `CategoryName` (string): Name of the menu item category.
- `Description` (string): Description of the category.

### MenuItemCategoryUpdateDTO
- `MenuItemCategoryId` (string): ID of the menu item category to update.
- `CategoryName` (string): Updated name of the menu item category.
- `Description` (string): Updated description of the category.

### MenuItemCategoryGetDTO
- `Id` (Guid): ID of the menu item category.
- `CategoryName` (string): Name of the menu item category.
- `Description` (string): Description of the category.
