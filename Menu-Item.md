# MenuItem API Documentation

This documentation provides details about the MenuItem API endpoints for managing menu items.

## Get All Menu Items
### URL: `GET /api/MenuItem/GetAllMenuItem`
Gets all menu items.

#### Parameters
- `isDelete` (boolean, optional): Flag to include deleted items.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Get Menu Item by ID
### URL: `GET /api/MenuItem/GetMenuItem/{Id}`
Gets a specific menu item by ID.

#### Parameters
- `Id` (string): ID of the menu item.
- `isDelete` (boolean, optional): Flag to include deleted items.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Create Menu Item
### URL: `POST /api/MenuItem/CreateMenuItem`
Creates a new menu item.

#### Request Body
- `model` (MenuItemCreateDTO): Item creation model.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Update Menu Item
### URL: `PUT /api/MenuItem/UpdateMenuItem`
Updates an existing menu item.

#### Request Body
- `model` (MenuItemUpdateDTO): Item update model.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Get All Menu Items by Category
### URL: `GET /api/MenuItem/by-category/{id}`
Gets all menu items by a specific category.

#### Parameters
- `id` (string): ID of the menu item category.
- `isDelete` (boolean, optional): Flag to include deleted items.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Delete Menu Item
### URL: `DELETE /api/MenuItem/DeleteMenuItem/{Id}`
Deletes a menu item.

#### Parameters
- `Id` (string): ID of the menu item to delete.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

---

## Data Transfer Objects (DTOs)

### MenuItemUpdateDTO
- `MenuItemId` (string): ID of the menu item to update.
- `MenuItemName` (string): Updated name of the menu item.
- `Description` (string): Updated description of the item.
- `Price` (int): Updated price of the item.
- `MenuItemCategoryId` (string): ID of the category the item belongs to.

### MenuItemGetDTO
- `Id` (Guid): ID of the menu item.
- `MenuItemName` (string): Name of the menu item.
- `Description` (string): Description of the item.
- `Price` (int): Price of the item.
- `MenuItemCategoryId` (string): ID of the category the item belongs to.
- `MenuItemCategoryName` (string): Name of the category the item belongs to.

### MenuItemCreateDTO
- `MenuItemName` (string): Name of the menu item.
- `Description` (string): Description of the item.
- `Price` (int): Price of the item.
- `MenuItemCategoryId` (string): ID of the category the item belongs to.
