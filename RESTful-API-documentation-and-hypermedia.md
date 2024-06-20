# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must document their RESTful API. The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand connectedness and/or hypermedia</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is recommended that all your resources are connected (linking to other resources). <strong>Anyhow, you cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 3. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 15 points)</strong>
</summary>

<bloquote>
You can get a maximum of 15 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## Resource relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Include a state diagram of your application, with all the application states. Each resource must be an application state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/">draw.io or <a href="https://www.lucidchart.com/">lucidchart</a> to create the diagrams. You have an example in the following image

<img src="uploads/448d6edbd82d4784e9aff04dcbb1c60c/Forum_state_diagram.png"></img>

</bloquote>

</details>

---

### Introduction to HATEOAS in the API

The API uses the HATEOAS principle to make the API self-discoverable. It returns relevant hypermedia links with each response, allowing clients to navigate the available actions and resources without prior knowledge of the API structure. This document details the hypermedia implementation for each entity: `Budget`, `Category`, `Transaction`, `User`, and `Bill`.

### Hypermedia Implementation

#### User

- **URI**: `/users/{userId}`
- **Attributes**: ID, activated, created date, last modified date, created by, first name, last name, login, password hash, email.
- **Links**:
  - `self`: Link to the user's own resource.
  - `bills`: Link to the user's bills.
  - `budgets`: Link to the user's budgets.
  - `transactions`: Link to the user's transactions.

#### Category

- **URI**: `/categories/{categoryId}`
- **Attributes**: ID, name, icon, description, parent ID.
- **Links**:
  - `self`: Direct link to this category.
  - `parentCategory`: Link to the parent category, if any.

#### Budget

- **URI**: `/budgets/{budgetId}`
- **Attributes**: ID, amount, currency, title, category ID, description.
- **Links**:
  - `self`: Link to the budget's own resource.
  - `category`: Link to the associated category.

#### Transaction

- **URI**: `/transactions/{transactionId}`
- **Attributes**: ID, amount, due, date, currency, city, country, title, description, primary category ID, secondary category ID, type.
- **Links**:
  - `self`: Link to the transaction's own resource.
  - `primaryCategory`: Link to the transaction's primary category.
  - `secondaryCategory`: Link to the transaction's secondary category, if any.

#### Bill

- **URI**: `/bills/{billId}`
- **Attributes**: ID, amount, tenure, user ID, category ID.
- **Links**:
  - `self`: Direct link to the bill's resource.
  - `user`: Link to the associated user.
  - `category`: Link to the associated category.

![](https://github.com/brhn-me/xpnsr/blob/main/wiki/images/PWP.hypermedia.diagram.png)

### Navigating the API

Clients start at a root URI and use the provided links to navigate the API. For example, retrieving a user's details provides links to their bills, budgets, and transactions. Each entity's response includes a `self` link for direct access to the entity and other relevant links based on the entity's relationships.

### Implementing Hypermedia in Responses

The API uses the Spring HATEOAS library to embed links in responses dynamically. For example, when returning a `Transaction` entity, the API includes hypermedia links to the transaction itself, its categories, and other related resources. This is achieved using the `EntityModel` wrapper, which enhances the response with `_links`:

```java
EntityModel<TransactionDTO> entityModel = EntityModel.of(transactionDTO);
entityModel.add(linkTo(methodOn(TransactionApi.class).get(transactionDTO.getId())).withSelfRel());
entityModel.add(linkTo(methodOn(CategoryApi.class).getCategory(transactionDTO.getPrimaryCategoryId())).withRel("primaryCategory"));
// Additional links as necessary
```


---

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---


This documentation outlines the RESTful API developed using Spring Boot and Spring Data REST, designed to manage financial records including bills, budgets, transactions, and user accounts. The API adheres to the OpenAPI version 3 specification, enabling a standardized interface for interacting with the service. The API documentation is accessible in JSON format at the path `[server_url]/v3/api-docs/`. For ease of validation and testing, a Swagger UI interface is available at `[server_url]/swagger-ui.html`, providing a user-friendly way to explore and test the API's endpoints.

![Swagger UI](https://github.com/brhn-me/xpnsr/blob/main/wiki/images/swagger-ui.png)

# XPNSR API Documentation

This documentation outlines the RESTful API developed using Spring Boot and Spring Data REST, designed to manage financial records including bills, budgets, transactions, and user accounts. The API adheres to the OpenAPI version 3 specification, enabling a standardized interface for interacting with the service. The API documentation is accessible in JSON format at the path `[server_url]/v3/api-docs/`. For ease of validation and testing, a Swagger UI interface is available at `[server_url]/swagger-ui.html`, providing a user-friendly way to explore and test the API's endpoints.

![Swagger UI](https://github.com/brhn-me/xpnsr/blob/main/wiki/images/swagger-ui.png)

## API Authentication

All requests to the API endpoints under `/api/` require authentication via an API key. You must include this API key in the request header as follows:

- **Header Name**: `XPNSR-API-KEY`
- **Sample API Key for Testing**: `c779c66a194f4ddfbc22a9e2dacb5835`

## Endpoints

### Bills API

#### Get All Bills
- **GET** `/api/bills`
- **Description**: Retrieves a paginated list of all bills. Allows sorting and paging through bills.
- **Query Parameters**:
  - `page` (optional): Zero-based page index (0..N). Defaults to 0.
  - `size` (optional): The size of the page to be returned. Defaults to 20.
  - `sort` (optional): Sorting criteria in the format: `property,(asc|desc)`. Supports multiple criteria. Default sort order is ascending.
- **Responses**:
  - `200 OK`: Successfully returns a paginated list of bills.
    - **Content-Type**: `application/hal+json`, `application/x-spring-data-compact+json`, `text/uri-list`
    - **Body**: 
      ```json
      {
        "_embedded": {
          "bills": [
            {
              "tenure": 12,
              "amount": 100.00,
              "categoryId": "utilities",
              "_links": {
                "self": {
                  "href": "/bills/1"
                }
              }
            }
          ]
        },
        "_links": {
          "self": {
            "href": "/bills"
          }
        },
        "page": {
          "size": 20,
          "totalElements": 1,
          "totalPages": 1,
          "number": 0
        }
      }
      ```
  - `401 Unauthorized`: Unauthorized access.
  - `400 Invalid pagination parameters`: If the pagination parameters are invalid.
  - `500 Internal Server Error`: If there is an internal server error.

#### Get Bill by ID
- **GET** `/api/bills/{id}`
- **Description**: Retrieves a specific bill by its ID.
- **Path Parameters**:
  - `id` (required): The unique identifier of the bill.
- **Responses**:
  - `200 OK`: Successfully returns the details of the requested bill.
    - **Content-Type**: `application/json`
    - **Body**: Detailed information about the bill identified by the provided ID.
  - `401 Unauthorized`: Unauthorized access.
  - `404 Not Found`: If the requested bill does not exist.
  - `500 Internal Server Error`: If there is an internal server error.

#### Create Bill
- **POST** `/api/bills`
- **Description**: Creates a new bill record in the system.
- **Request Body** (application/json): 
  - **Schema**: `BillDTO`
  - **Required**: `amount`, `categoryId`, `tenure`, `user`
  - **Example**:
    ```json
    {
      "amount": 100.00,
      "categoryId": "utilities",
      "tenure": 12,
      "user": "user123"
    }
    ```
- **Responses**:
  - `201 Created`: Bill created successfully. Returns the created bill details.
    - **Content-Type**: `application/json`
    - **Body**: 
      ```json
      {
        "tenure": 12,
        "amount": 100.00,
        "categoryId": "utilities",
        "_links": {
          "self": {
            "href": "/bills/1"
          }
        }
      }
      ```
  - `400 Invalid input data`: If the input data is invalid.
  - `401 Unauthorized`: Unauthorized access.
  - `404 Category not found`: If the specified category does not exist.
  - `500 Internal Server Error`: If there is an internal server error.

#### Update Bill
- **PUT** `/api/bills/{id}`
- **Description**: Updates an existing bill in the system.
- **Path Parameters**:
  - `id` (required): The unique identifier of the bill to be updated.
- **Request Body** (application/json):
  - **Schema**: `BillDTO`
  - **Example**:
    ```json
    {
      "amount": 120.00,
      "categoryId": "utilities",
      "tenure": 12,
      "user": "user123"
    }
    ```
- **Responses**:
  - `200 OK`: Bill updated successfully. Returns the updated bill details.
    - **Content-Type**: `application/json`
    - **Body**: Contains the updated bill information.
  - `400 Invalid input data`: If the input data is invalid.
  - `401 Unauthorized`: Unauthorized access.
  - `404 Bill or category not found`: If the specified bill or category does not exist.
  - `500 Internal Server Error`: If there is an internal server error.

#### Delete Bill
- **DELETE** `/api/bills/{id}`
- **Description**: Deletes a bill from the system.
- **Path Parameters**:
  - `id` (required): The unique identifier of the bill to be deleted.
- **Responses**:
  - `204 No Content`: Bill deleted successfully.
  - `401 Unauthorized`: Unauthorized access.
  - `404 Not Found`: If the requested bill does not exist.
  - `500 Internal Server Error`: If there is an internal server error.

### Budgets API

#### Get All Budgets
- **GET** `/api/budgets`
- **Description**: Retrieves a paginated list of all budgets. Allows sorting and paging through budgets.
- **Query Parameters**: Similar to "Get All Bills".
- **Responses**:
  - `200 OK`: Successfully returns a paginated list of budgets.
    - **Content-Type**: `application/hal+json`
    - **Body**: Similar structure to the bills endpoint, adapted for budgets.
  - `401 Unauthorized`: Unauthorized access.
  - `400 Invalid pagination parameters`: If the pagination parameters are invalid.
  - `500 Internal Server Error`: If there is an internal server error.

#### Get Budget by ID
- **GET** `/api/budgets/{id}`
- **Description**: Retrieves a specific budget by its ID.
- **Path Parameters**:
  - `id` (required): The unique identifier of the budget.
- **Responses**:
  - `200 OK`: Successfully returns the details of the requested budget.
    - **Content-Type**: `application/json`
    - **Body**: Detailed information about the budget identified by the provided ID.
  - `401 Unauthorized`: Unauthorized access.
  - `404 Not Found`: If the requested budget does not exist.
  - `500 Internal Server Error`: If there is an internal server error.

#### Create Budget
- **POST** `/api/budgets`
- **Description**: Creates a new budget record in the system.
- **Request Body** (application/json):
  - **Schema**: `BudgetDTO`
  - **Required**: `amount`, `category`, `title`, `user`
  - **Example**:
    ```json
    {
      "title": "Monthly Savings",
      "description": "Savings for emergency fund",
      "amount": 500.00,
      "currency": "USD",
      "category": "savings",
      "user": "user123"
    }
    ```
- **Responses**:
  - `201 Created`: Budget created successfully. Returns the created budget details.
    - **Content-Type**: `application/json`
    - **Body**: Similar to the bill creation response, adapted for budgets.
  - `400 Invalid input data`: If the input data is invalid.
  - `401 Unauthorized`: Unauthorized access.
  - `404 Category or user not found`: If the specified category or user does not exist.
  - `500 Internal Server Error`: If there is an internal server error.

#### Update Budget
- **PUT** `/api/budgets/{id}`
- **Description**: Updates an existing budget in the system.
- **Path Parameters**:
  - `id` (required): The unique identifier of the budget to be updated.
- **Request Body** (application/json):
  - **Schema**: `BudgetDTO`
  - **Example**:
    ```json
    {
      "title": "Monthly Savings",
      "description": "Savings for emergency fund",
      "amount": 500.00,
      "currency": "USD",
      "category": "savings",
      "user": "user123"
    }
    ```
- **Responses**:
  - `200 OK`: Budget updated successfully. Returns the updated budget details.
    - **Content-Type**: `application/json`
    - **Body**: Contains the updated budget information.
  - `400 Invalid input data`: If the input data is invalid.


  - `401 Unauthorized`: Unauthorized access.
  - `404 Budget or category or user not found`: If the specified budget, category, or user does not exist.
  - `500 Internal Server Error`: If there is an internal server error.

#### Delete Budget
- **DELETE** `/api/budgets/{id}`
- **Description**: Deletes a budget from the system.
- **Path Parameters**:
  - `id` (required): The unique identifier of the budget to be deleted.
- **Responses**:
  - `204 No Content`: Budget deleted successfully.
  - `401 Unauthorized`: Unauthorized access.
  - `404 Not Found`: If the requested budget does not exist.
  - `500 Internal Server Error`: If there is an internal server error.

### Categories API

#### Get All Categories
- **GET** `/api/categories`
- **Description**: Retrieves a list of all categories, supporting pagination.
- **Query Parameters**: Similar to "Get All Bills".
- **Responses**:
  - `200 OK`: Successfully returns a list of categories.
    - **Content-Type**: `application/hal+json`
    - **Body**: Similar structure to the bills endpoint, adapted for categories.
  - `401 Unauthorized`: Unauthorized access.
  - `400 Invalid pagination parameters`: If the pagination parameters are invalid.
  - `500 Internal Server Error`: If there is an internal server error.

#### Get Category by ID
- **GET** `/api/categories/{id}`
- **Description**: Retrieves a specific category by its ID.
- **Path Parameters**:
  - `id` (required): The unique identifier of the category.
- **Responses**:
  - `200 OK`: Successfully returns the details of the requested category.
    - **Content-Type**: `application/json`
    - **Body**: Detailed information about the category identified by the provided ID.
  - `401 Unauthorized`: Unauthorized access.
  - `404 Not Found`: If the requested category does not exist.
  - `500 Internal Server Error`: If there is an internal server error.

#### Create Category
- **POST** `/api/categories`
- **Description**: Adds a new category to the system.
- **Request Body** (application/json):
  - **Schema**: `CategoryDTO`
  - **Required**: `name`, `type`
  - **Example**:
    ```json
    {
      "name": "Utilities",
      "type": "EXPENSE",
      "description": "Monthly utility bills",
      "icon": "utilities-icon"
    }
    ```
- **Responses**:
  - `201 Created`: Category created successfully. Returns the created category details.
    - **Content-Type**: `application/json`
    - **Body**: Similar to the bill creation response, adapted for categories.
  - `400 Invalid input data`: If the input data is invalid.
  - `401 Unauthorized`: Unauthorized access.
  - `500 Internal Server Error`: If there is an internal server error.

#### Update Category
- **PUT** `/api/categories/{id}`
- **Description**: Updates an existing category in the system.
- **Path Parameters**:
  - `id` (required): The unique identifier of the category to be updated.
- **Request Body** (application/json):
  - **Schema**: `CategoryDTO`
  - **Example**:
    ```json
    {
      "name": "Utilities",
      "type": "EXPENSE",
      "description": "Monthly utility bills",
      "icon": "utilities-icon"
    }
    ```
- **Responses**:
  - `200 OK`: Category updated successfully. Returns the updated category details.
    - **Content-Type**: `application/json`
    - **Body**: Contains the updated category information.
  - `400 Invalid input data`: If the input data is invalid.
  - `401 Unauthorized`: Unauthorized access.
  - `404 Category not found`: If the requested category does not exist.
  - `500 Internal Server Error`: If there is an internal server error.

#### Delete Category
- **DELETE** `/api/categories/{id}`
- **Description**: Deletes a category from the system.
- **Path Parameters**:
  - `id` (required): The unique identifier of the category to be deleted.
- **Responses**:
  - `204 No Content`: Category deleted successfully.
  - `401 Unauthorized`: Unauthorized access.
  - `404 Not Found`: If the requested category does not exist.
  - `500 Internal Server Error`: If there is an internal server error.

### Users API

#### Get All Users
- **GET** `/api/users`
- **Description**: Retrieves a paginated list of users. Supports sorting and paging.
- **Query Parameters**: Similar to "Get All Bills".
- **Responses**:
  - `200 OK`: Successfully returns a list of users.
    - **Content-Type**: `application/hal+json`
    - **Body**: Adapt the structure to users, including relevant user fields.
  - `401 Unauthorized`: Unauthorized access.
  - `400 Invalid pagination parameters`: If the pagination parameters are invalid.
  - `500 Internal Server Error`: If there is an internal server error.

#### Get User by ID
- **GET** `/api/users/{id}`
- **Description**: Retrieves a specific user by their ID.
- **Path Parameters**:
  - `id` (required): The unique identifier of the user.
- **Responses**:
  - `200 OK`: Successfully returns the details of the requested user.
    - **Content-Type**: `application/json`
    - **Body**: Detailed information about the user identified by the provided ID.
  - `401 Unauthorized`: Unauthorized access.
  - `404 Not Found`: If the requested user does not exist.
  - `500 Internal Server Error`: If there is an internal server error.

#### Create User
- **POST** `/api/users`
- **Description**: Registers a new user in the system.
- **Request Body** (application/json):
  - **Schema**: `UserDTO`
  - **Required**: `firstName`, `login`, `passwordHash`
  - **Example**:
    ```json
    {
      "login": "newuser",
      "passwordHash": "hashedpassword",
      "firstName": "John",
      "lastName": "Doe",
      "email": "johndoe@example.com",
      "activated": true
    }
    ```
- **Responses**:
  - `201 Created`: User created successfully. Includes the user's details.
    - **Content-Type**: `application/json`
    - **Body**: Returns the newly created user's details, excluding sensitive information like the password hash.
  - `400 Invalid input data`: If the input data is invalid.
  - `401 Unauthorized`: Unauthorized access.
  - `409 User already exists`: If the user already exists.
  - `500 Internal Server Error`: If there is an internal server error.

#### Update User
- **PUT** `/api/users/{id}`
- **Description**: Updates an existing user in the system.
- **Path Parameters**:
  - `id` (required): The unique identifier of the user to be updated.
- **Request Body** (application/json):
  - **Schema**: `UserDTO`
  - **Example**:
    ```json
    {
      "login": "newuser",
      "firstName": "John",
      "lastName": "Doe",
      "email": "johndoe@example.com",
      "activated": true
    }
    ```
- **Responses**:
  - `200 OK`: User updated successfully. Returns the updated user details.
    - **Content-Type**: `application/json`
    - **Body**: Contains the updated user information.
  - `400 Invalid input data`: If the input data is invalid.
  - `401 Unauthorized`: Unauthorized access.
  - `404 User not found`: If the requested user does not exist.
  - `409 User already exists`: If the user already exists.
  - `500 Internal Server Error`: If there is an internal server error.

#### Delete User
- **DELETE** `/api/users/{id}`
- **Description**: Deletes a user from the system.
- **Path Parameters**:
  - `id` (required): The unique identifier of the user to be deleted.
- **Responses**:
  - `204 No Content`: User deleted successfully.
  - `401 Unauthorized`: Unauthorized access.
  - `404 Not Found`: If the requested user does not exist.
  - `500 Internal Server Error`: If there is an internal server error.

### Transactions API

#### Get All Transactions
- **GET** `/api/transactions`
- **Description**: Retrieves a paginated list of transactions. Allows sorting and paging.
- **Query Parameters**: Similar to "Get All Bills".
- **Responses**:
  - `200 OK`: Successfully returns a paginated list of transactions.
    - **Content-Type**: `application/hal+json`
    - **Body**: Adapted structure for transactions, including relevant fields.
  - `401 Unauthorized`: Unauthorized access.
  - `400 Invalid pagination parameters`: If the pagination parameters are invalid.
  - `500 Internal Server Error`: If there is an internal server error.

#### Get Transaction by ID
- **GET** `/api/transactions/{id}`
- **Description**: Retrieves a specific transaction by its ID.
- **Path Parameters**:
  - `id` (required): The unique identifier of the transaction.
- **Responses**:
  - `200 OK`: Successfully returns the details of the requested transaction.
    - **Content-Type**: `application/json`
    - **Body**: Detailed information about the transaction identified by the provided ID.
  - `401 Unauthorized`:

 Unauthorized access.
  - `404 Not Found`: If the requested transaction does not exist.
  - `500 Internal Server Error`: If there is an internal server error.

#### Create Transaction
- **POST** `/api/transactions`
- **Description**: Records a new transaction in the system.
- **Request Body** (application/json):
  - **Schema**: `TransactionDTO`
  - **Required**: `amount`, `currency`, `date`, `primaryCategory`, `secondaryCategory`, `type`, `user`
  - **Example**:
    ```json
    {
      "date": "2023-01-15T00:00:00Z",
      "type": "EXPENSE",
      "amount": 150.00,
      "currency": "USD",
      "title": "Groceries",
      "primaryCategoryId": "groceries",
      "secondaryCategoryId": "",
      "user": "user123",
      "description": "Weekly groceries"
    }
    ```
- **Responses**:
  - `201 Created`: Transaction added successfully. Returns the details of the added transaction.
    - **Content-Type**: `application/json`
    - **Body**: Similar to the bill creation response, adapted for transactions.
  - `400 Invalid input data`: If the input data is invalid.
  - `401 Unauthorized`: Unauthorized access.
  - `500 Internal Server Error`: If there is an internal server error.

#### Update Transaction
- **PUT** `/api/transactions/{id}`
- **Description**: Updates an existing transaction in the system.
- **Path Parameters**:
  - `id` (required): The unique identifier of the transaction to be updated.
- **Request Body** (application/json):
  - **Schema**: `TransactionDTO`
  - **Example**:
    ```json
    {
      "date": "2023-01-15T00:00:00Z",
      "type": "EXPENSE",
      "amount": 150.00,
      "currency": "USD",
      "title": "Groceries",
      "primaryCategoryId": "groceries",
      "secondaryCategoryId": "",
      "user": "user123",
      "description": "Weekly groceries"
    }
    ```
- **Responses**:
  - `200 OK`: Transaction updated successfully. Returns the updated transaction details.
    - **Content-Type**: `application/json`
    - **Body**: Contains the updated transaction information.
  - `400 Invalid input data`: If the input data is invalid.
  - `401 Unauthorized`: Unauthorized access.
  - `404 Transaction not found`: If the requested transaction does not exist.
  - `500 Internal Server Error`: If there is an internal server error.

#### Delete Transaction
- **DELETE** `/api/transactions/{id}`
- **Description**: Deletes a transaction from the system.
- **Path Parameters**:
  - `id` (required): The unique identifier of the transaction to be deleted.
- **Responses**:
  - `204 No Content`: Transaction deleted successfully.
  - `401 Unauthorized`: Unauthorized access.
  - `404 Not Found`: If the requested transaction does not exist.
  - `500 Internal Server Error`: If there is an internal server error.

---

## Schemas

### UserDTO
```json
{
  "type": "object",
  "required": ["email", "firstName", "lastName"],
  "properties": {
    "id": {
      "type": "integer",
      "format": "int64"
    },
    "firstName": {
      "type": "string",
      "maxLength": 50,
      "minLength": 0
    },
    "lastName": {
      "type": "string",
      "maxLength": 50,
      "minLength": 0
    },
    "email": {
      "type": "string"
    },
    "activated": {
      "type": "boolean"
    }
  }
}
```

### TransactionDTO
```json
{
  "type": "object",
  "required": ["amount", "currency", "date", "primaryCategoryId", "type"],
  "properties": {
    "id": {
      "type": "integer",
      "format": "int64"
    },
    "date": {
      "type": "string",
      "format": "date-time"
    },
    "type": {
      "type": "string",
      "enum": ["EARNING", "EXPENSE"]
    },
    "amount": {
      "type": "number",
      "minimum": 0
    },
    "due": {
      "type": "number",
      "minimum": 0
    },
    "title": {
      "type": "string",
      "maxLength": 100,
      "minLength": 0
    },
    "currency": {
      "type": "string",
      "maxLength": 10,
      "minLength": 1
    },
    "city": {
      "type": "string",
      "maxLength": 100,
      "minLength": 0
    },
    "country": {
      "type": "string",
      "maxLength": 100,
      "minLength": 0
    },
    "description": {
      "type": "string",
      "maxLength": 255,
      "minLength": 0
    },
    "tags": {
      "type": "string",
      "maxLength": 255,
      "minLength": 0
    },
    "primaryCategoryId": {
      "type": "string"
    },
    "secondaryCategoryId": {
      "type": "string"
    }
  }
}
```

### CategoryDTO
```json
{
  "type": "object",
  "required": ["name", "type"],
  "properties": {
    "id": {
      "type": "string"
    },
    "name": {
      "type": "string",
      "maxLength": 100,
      "minLength": 1
    },
    "type": {
      "type": "string",
      "enum": ["EARNING", "EXPENSE"]
    },
    "icon": {
      "type": "string",
      "maxLength": 50,
      "minLength": 0
    },
    "description": {
      "type": "string",
      "maxLength": 255,
      "minLength": 0
    },
    "parentId": {
      "type": "string"
    }
  }
}
```

### BudgetDTO
```json
{
  "type": "object",
  "required": ["amount", "categoryId", "currency", "title", "userId"],
  "properties": {
    "id": {
      "type": "integer",
      "format": "int64"
    },
    "title": {
      "type": "string",
      "maxLength": 100,
      "minLength": 1
    },
    "description": {
      "type": "string",
      "maxLength": 255,
      "minLength": 0
    },
    "amount": {
      "type": "number",
      "minimum": 0
    },
    "currency": {
      "type": "string",
      "maxLength": 10,
      "minLength": 1
    },
    "categoryId": {
      "type": "string"
    },
    "userId": {
      "type": "integer",
      "format": "int64"
    }
  }
}
```

### BillDTO
```json
{
  "type": "object",
  "required": ["amount", "categoryId", "tenure"],
  "properties": {
    "id": {
      "type": "integer",
      "format": "int64"
    },
    "tenure": {
      "type": "integer",
      "format": "int32",
      "minimum": 0
    },
    "amount": {
      "type": "number",
      "minimum": 0
    },
    "categoryId": {
      "type": "string"
    }
  }
}
```


---

## Justification on Hypermedia Implementation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in this section. Fill this section if your API uses hypermedia</strong>
</summary>

<bloquote>
Declare your chosen mediatype, and provide your reasoning for choosing that mediatype. For each custom link relation defined in your API's namespace, explain why it was needed (i.e. why there wasn't a suitable relation in the IANA standard). Explain how Connectedness is achieved in your API.
</bloquote>
</details>

---

### Justification on Hypermedia Implementation

#### Custom Link Relations

Our API introduces a few custom link relations to better describe the relationships specific to our domain concerning financial transactions, budgets, bills, and categories. These custom relations are:

- `primaryCategory` and `secondaryCategory`: These relations are used to link a `Transaction` to its categorized spending or income sources. The standard set doesn't offer relations that accurately represent the hierarchical nature of our categorization system, especially where transactions might span multiple categories.
- `parentCategory`: This relation links a `Category` to its parent in the case of nested categories, providing a clear path for navigating category hierarchies. This specific relation is essential for understanding the structure of categories within the application and does not have a direct counterpart in the standard set.

#### Achieving Connectedness

Connectedness in our API is achieved by ensuring that each resource response includes hypermedia links not only to itself (`self` relation) but also to related resources and actions. This approach allows clients to navigate the API dynamically, discovering available resources and actions without prior knowledge of the API's structure. Here’s how connectedness is manifested:

- **Navigational Links:** Resources include links to related entities and collections, enabling clients to explore related data intuitively. For example, a `User` resource includes links to their `transactions`, `bills`, and `budgets`, allowing clients to navigate the API from a user-centric viewpoint.

- **Actionable Links:** Beyond navigational links, our API includes links that represent actions that can be performed, such as updating or deleting a resource. These links are presented contextually, where applicable, to guide clients on possible next steps.
- **Self-Discovery:** The use of hypermedia links, particularly with custom relations tailored to our domain, enables a level of self-discovery for clients. By following links, clients can understand the API's structure and relationships between resources, promoting a discoverable and explorable API landscape.


---

## Resources allocation

| **Task** | **Student** | **Estimated Time** |
|:--------:|:-----------:|:------------------:|
| Design Hypermedia for User Endpoints | K H M Burhan Uddin | 2 hours |
| Implement Hypermedia for User Endpoints | K H M Burhan Uddin | 2 hours |
| Test Hypermedia for User Endpoints | Mubasshar Ali | 2 hours |
| Design Hypermedia for Transaction Endpoints | Mubasshar Ali | 2 hours |
| Implement Hypermedia for Transaction Endpoints | Mubasshar Ali | 2 hours |
| Test Hypermedia for Transaction Endpoints | K H M Burhan Uddin | 2 hours |
| Design Hypermedia for Category Endpoints | K H M Burhan Uddin | 2 hours |
| Implement Hypermedia for Category Endpoints | K H M Burhan Uddin | 2 hours |
| Test Hypermedia for Category Endpoints | Mubasshar Ali | 2 hours |
| Design Hypermedia for Bill Endpoints | Mubasshar Ali | 2 hours |
| Implement Hypermedia for Bill Endpoints | Mubasshar Ali | 2 hours |
| Test Hypermedia for Bill Endpoints | K H M Burhan Uddin | 2 hours |
| Design Hypermedia for Budget Endpoints | K H M Burhan Uddin | 2 hours |
| Implement Hypermedia for Budget Endpoints | K H M Burhan Uddin | 2 hours |
| Test Hypermedia for Budget Endpoints | Mubasshar Ali | 2 hours |
| Review and Refactor Hypermedia Implementation | Both | 4 hours |
