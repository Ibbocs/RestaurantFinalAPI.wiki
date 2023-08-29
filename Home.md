# Restaurant API Documentation

Welcome to the documentation for the Restaurant API. This documentation provides an overview of the API endpoints and features available in the Restaurant application.

## Table of Contents

1. [Introduction](#introduction)
2. [Authentication](#authentication)
3. [Error Handling](#error-handling)
4. [API Azure Deployment](#api-azure-deployment)
5. [API Swagger UI](#api=swagger-ui)
6. [User Management](#user-management)
7. [Menu Item Categories](#menu-item-categories)
8. [Menu Items](#menu-items)
9. [Tables](#tables)
10. [Repository](#repository)
11. [Entity Configuration](#entity-configuration)
12. [Global Exception Handling](#global-exception-handling)

## Introduction <a name="introduction"></a>

The Restaurant API allows you to manage various aspects of a restaurant, including user management, menu items, tables, and more.

## Authentication <a name="authentication"></a>

The API endpoints are protected using authentication and authorization. Certain endpoints are accessible only to users with specific roles. To authenticate and authorize API requests, use the appropriate authentication schemes and roles as described in the respective endpoint documentation.

## Error Handling <a name="error-handling"></a>

The API follows a consistent error response format. When an error occurs, the API returns an error response in JSON format. The response includes the following information:

- `StatusCode`: The HTTP status code indicating the type of error.
- `Message`: A brief description of the error.
- `Title`: A title indicating the type of error.

## API Azure Deployment <a name="api-azure-deployment"></a>

I have deployed my project to Azure! Those who want to use my project can access it from [here](https://restaurantfinalapi20230826185939.azurewebsites.net/).

Please note that you should fill in the remaining part of the URL yourself.

Example: `https://restaurantfinalapi20230826185939.azurewebsites.net/api/Table/GetAllTable?isDelete=false`

## API Swagger UI <a name="api-swagger-ui"></a>

Explore and interact with our API effortlessly using Swagger! Access the API documentation through the [Swagger UI link](https://restaurantfinalapi20230826185939.azurewebsites.net/swagger/index.html). Swagger provides an intuitive interface to test endpoints, review request payloads, and view response data. Simplify your API experience with Swagger and discover seamless ways to integrate with our services.

## User Management <a name="user-management"></a>

The `UserController` provides endpoints for managing users, their roles, and user-related operations. Here are some key endpoints:

- `POST /api/User`: Create a new user.
- `PUT /api/User/update-password`: Update a user's password.
- `GET /api/User`: Get all users.
- `GET /api/User/get-roles-to-user/{Id}`: Get roles assigned to a user.
- `POST /api/User/assign-role-to-user`: Assign roles to a user.
- `PUT /api/User/update-user`: Update user information.
- `DELETE /api/User/delete-to-user`: Delete a user.

## Menu Item Categories <a name="menu-item-categories"></a>

The `MenuItemCategoryController` allows you to manage menu item categories. Here are some key endpoints:

- `GET /api/MenuItemCategory`: Get all menu item categories.
- `GET /api/MenuItemCategory/{Id}`: Get a specific menu item category by ID.
- `POST /api/MenuItemCategory`: Create a new menu item category.
- `PUT /api/MenuItemCategory`: Update an existing menu item category.
- `DELETE /api/MenuItemCategory/{Id}`: Delete a menu item category.

## Menu Items <a name="menu-items"></a>

The `MenuItemController` provides endpoints to manage menu items. Here are some key endpoints:

- `GET /api/MenuItem/GetAllMenuItem`: Get all menu items.
- `GET /api/MenuItem/GetMenuItem/{Id}`: Get a specific menu item by ID.
- `POST /api/MenuItem/CreateMenuItem`: Create a new menu item.
- `PUT /api/MenuItem/UpdateMenuItem`: Update an existing menu item.
- `DELETE /api/MenuItem/DeleteMenuItem/{Id}`: Delete a menu item.

## Tables <a name="tables"></a>

The `TableController` allows you to manage tables in the restaurant. Here are some key endpoints:

- `GET /api/Table/GetAllTable`: Get all tables.
- `GET /api/Table/{Id}`: Get a specific table by ID.
- `POST /api/Table/CreateTable`: Create a new table.
- `PUT /api/Table/UpdateTable`: Update an existing table.
- `PUT /api/Table/tables/{id}/status`: Change the occupied status of a table.
- `DELETE /api/Table/delete-table/{Id}`: Delete a table.

## Repository <a name="repository"></a>

The repository interfaces `IRepository`, `IRepositoryRead`, and `IRepositoryWrite` define methods for accessing and manipulating data entities. They provide methods for querying, adding, updating, and deleting data.

## Entity Configuration <a name="entity-configuration"></a>

Entity configuration classes, such as `MenuItemCategoryConfiguration`, define the configuration settings for entities in the database. These classes define properties like data validation rules, column lengths, and more.

## Global Exception Handling <a name="global-exception-handling"></a>

The `GlobalExceptionHandlerMiddleware` handles exceptions thrown during API request processing. It returns consistent error responses with relevant information, including the HTTP status code and error message. The middleware also logs exceptions for analysis and debugging.

---

This documentation provides a comprehensive overview of the Restaurant API endpoints and features. Use the provided endpoints to manage users, menu items, tables, and more for your restaurant application.

For detailed information about request and response structures, see the individual endpoint documentation above. If you have any questions or need further assistance, please refer to the API documentation or contact our support team.
