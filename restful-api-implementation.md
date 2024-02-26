# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 20 points)</strong>
</summary>

<bloquote>
You can get a maximum of 20 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

This documentation outlines the RESTful API developed using Spring Boot and Spring Data REST, designed to manage financial records including bills, budgets, transactions, and user accounts. The API adheres to the OpenAPI version 3 specification, enabling a standardized interface for interacting with the service. The API documentation is accessible in JSON format at the path `[server_url]/v3/api-docs/`. For ease of validation and testing, a Swagger UI interface is available at `[server_url]/swagger-ui.html`, providing a user-friendly way to explore and test the API's endpoints.

![Swagger UI](https://github.com/brhn-me/xpnsr/blob/main/wiki/images/swagger-ui.png)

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

#### Get Bill by ID
- **GET** `/api/bills/{id}`
- **Description**: Retrieves a specific bill by its ID.
- **Path Parameters**:
  - `id` (required): The unique identifier of the bill.
- **Responses**:
  - `200 OK`: Successfully returns the details of the requested bill.
    - **Content-Type**: `application/json`
    - **Body**: Detailed information about the bill identified by the provided ID.
  - `404 Not Found`: If the requested bill does not exist.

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
  - `404 Not Found`: If the requested bill does not exist.

#### Delete Bill

- **DELETE** `/api/bills/{id}`
- **Description**: Deletes a bill from the system.
- **Path Parameters**:
  - `id` (required): The unique identifier of the bill to be deleted.
- **Responses**:
  - `204 No Content`: Bill deleted successfully.
  - `404 Not Found`: If the requested bill does not exist.


### Budgets API

#### Get All Budgets

- **GET** `/api/budgets`
- **Description**: Retrieves a paginated list of all budgets. Allows sorting and paging through budgets.
- **Query Parameters**: Similar to "Get All Bills".
- **Responses**:
  - `200 OK`: Successfully returns a paginated list of budgets.
    - **Content-Type**: `application/hal+json`
    - **Body**: Similar structure to the bills endpoint, adapted for budgets.

#### Get Budget by ID

- **GET** `/api/budgets/{id}`
- **Description**: Retrieves a specific budget by its ID.
- **Path Parameters**:
  - `id` (required): The unique identifier of the budget.
- **Responses**:
  - `200 OK`: Successfully returns the details of the requested budget.
    - **Content-Type**: `application/json`
    - **Body**: Detailed information about the budget identified by the provided ID.
  - `404 Not Found`: If the requested budget does not exist.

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
  - `404 Not Found`: If the requested budget does not exist.

#### Delete Budget

- **DELETE** `/api/budgets/{id}`
- **Description**: Deletes a budget from the system.
- **Path Parameters**:
  - `id` (required): The unique identifier of the budget to be deleted.
- **Responses**:
  - `204 No Content`: Budget deleted successfully.
  - `404 Not Found`: If the requested budget does not exist.


### Categories API

#### Get All Categories

- **GET** `/api/categories`
- **Description**: Retrieves a list of all categories, supporting pagination.
- **Query Parameters**: Similar to "Get All Bills".
- **Responses**:
  - `200 OK`: Successfully returns a list of categories.
    - **Content-Type**: `application/hal+json`
    - **Body**: Similar structure to the bills endpoint, adapted for categories.

#### Get Category by ID

- **GET** `/api/categories/{id}`
- **Description**: Retrieves a specific category by its ID.
- **Path Parameters**:
  - `id` (required): The unique identifier of the category.
- **Responses**:
  - `200 OK`: Successfully returns the details of the requested category.
    - **Content-Type**: `application/json`
    - **Body**: Detailed information about the category identified by the provided ID.
  - `404 Not Found`: If the requested category does not exist.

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
  - `404 Not Found`: If the requested category does not exist.

#### Delete Category

- **DELETE** `/api/categories/{id}`
- **Description**: Deletes a category from the system.
- **Path Parameters**:
  - `id` (required): The unique identifier of the category to be deleted.
- **Responses**:
  - `204 No Content`: Category deleted successfully.
  - `404 Not Found`: If the requested category does not exist.


### Users API

#### Get All Users

- **GET** `/api/users`
- **Description**: Retrieves a paginated list of users. Supports sorting and paging.
- **Query Parameters**: Similar to "Get All Bills".
- **Responses**:
  - `200 OK`: Successfully returns a list of users.
    - **Content-Type**: `application/hal+json`
    - **Body**: Adapt the structure to users, including relevant user fields.

#### Get User by ID

- **GET** `/api/users/{id}`
- **Description**: Retrieves a specific user by their ID.
- **Path Parameters**:
  - `id` (required): The unique identifier of the user.
- **Responses**:
  - `200 OK`: Successfully returns the details of the requested user.
    - **Content-Type**: `application/json`
    - **Body**: Detailed information about the user identified by the provided ID.
  - `404 Not Found`: If the requested user does not exist.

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
  - `404 Not Found`: If the requested user does not exist.

#### Delete User

- **DELETE** `/api/users/{id}`
- **Description**: Deletes a user from the system.
- **Path Parameters**:
  - `id` (required): The unique identifier of the user to be deleted.
- **Responses**:
  - `204 No Content`: User deleted successfully.
  - `404 Not Found`: If the requested user does not exist.


### Transactions API

#### Get All Transactions

- **GET** `/api/transactions`
- **Description**: Retrieves a paginated list of transactions. Allows sorting and paging.
- **Query Parameters**: Similar to "Get All Bills".
- **Responses**:
  - `200 OK`: Successfully returns a paginated list of transactions.
    - **Content-Type**: `application/hal+json`
    - **Body**: Adapted structure for transactions, including relevant fields.

#### Get Transaction by ID

- **GET** `/api/transactions/{id}`
- **Description**: Retrieves a specific transaction by its ID.
- **Path Parameters**:
  - `id` (required): The unique identifier of the transaction.
- **Responses**:
  - `200 OK`: Successfully returns the details of the requested transaction.
    - **Content-Type**: `application/json`
    - **Body**: Detailed information about the transaction identified by the provided ID.
  - `404 Not Found`: If the requested transaction does not exist.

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
  - `404 Not Found`: If the requested transaction does not exist.

#### Delete Transaction

- **DELETE** `/api/transactions/{id}`
- **Description**: Deletes a transaction from the system.
- **Path Parameters**:
  - `id` (required): The unique identifier of the transaction to be deleted.
- **Responses**:
  - `204 No Content`: Transaction deleted successfully.
  - `404 Not Found`: If the requested transaction does not exist.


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

###  CategoryDTO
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

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource Name       | Resource URL      | Resource Description                              | Supported Methods               | Implemented |
|:---------------------:|:-----------------:|:-------------------------------------------------:|:-------------------------------:|:-----------:|
| Bills API            | `/api/bills`      | Manages bill records, including CRUD operations.  | GET, POST, PUT, DELETE          | Yes         |
| Budgets API          | `/api/budgets`    | Manages budget records, including CRUD operations.| GET, POST, PUT, DELETE          | Yes         |
| Categories API       | `/api/categories` | Manages category records, including CRUD operations.| GET, POST, PUT, DELETE         | Yes         |
| Users API            | `/api/users`          | Manages user records, including CRUD operations.  | GET, POST, PUT, DELETE          | Yes         |
| Transactions API     | `/api/transactions`| Manages transaction records, including CRUD operations.| GET, POST, PUT, DELETE      | Yes         |


### API Authentication

All requests to the API endpoints under `/api/` require authentication via an API key. You must include this API key in the request header as follows:

- **Header Name**: `XPNSR-API-KEY`
- **Sample API Key for Testing**: `c779c66a194f4ddfbc22a9e2dacb5835`

Please replace the sample API key with your personal API key for production use. To include the API key in your requests, add the following header to each request:

```
XPNSR-API-KEY: c779c66a194f4ddfbc22a9e2dacb5835
```

This authentication method applies to all API endpoints documented below.

---

This API will be used by the mobile app and web api frontend, also will be used by some data analysis tools in future


## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

This project is a RESTful API developed with Spring Boot, designed to manage financial records including bills, budgets, transactions, and user accounts. It leverages Spring Data JPA for database interactions, Spring Data REST for exposing repository content over HTTP, and Spring Security for authentication and authorization, although the latter is commented out in this initial setup.

## Dependencies

This project uses Gradle as the build tool and requires Java 17. The main external libraries and plugins include:

- **Spring Boot (version 3.2.2)**: A framework for creating stand-alone, production-grade Spring-based applications with minimal configuration. It simplifies the bootstrapping and development of new Spring applications.

- **Spring Data JPA**: Simplifies data access within the Java Persistence API. It abstracts boilerplate CRUD operations, providing a more streamlined way to interact with the database.

- **Spring Data REST**: Automatically exposes Spring Data JPA repositories as RESTful endpoints, making it easier to build hypermedia-driven web services.

- **Spring Security**: A powerful and highly customizable authentication and access-control framework. It ensures secure communication in your application by authenticating and authorizing users.

- **Spring Boot Starter Web**: Provides all the dependencies needed to build web applications, including RESTful applications using Spring MVC. It uses Tomcat as the default embedded container.

- **Spring Boot Starter Cache**: Offers generic support for caching. It allows the use of multiple caching configurations and simplifies cache abstraction in Spring applications.

- **Springdoc OpenAPI**: Integrates with Spring Boot to produce OpenAPI 3 documentation for Spring Boot applications. It provides a rich UI to explore and test the API.

- **MapStruct**: A code generator that simplifies the implementation of mappings between Java bean types, based on a convention-over-configuration approach.

- **MySQL Connector-J**: The official JDBC driver for MySQL. It enables Java applications to connect to MySQL databases.

- **JUnit**: A framework for writing repeatable tests. It is an instance of the xUnit architecture for unit testing frameworks.

- **Caffeine Cache**: An in-memory caching library providing a high performance, near-optimal caching mechanism. It's intended for use in scaling applications that require a quick and efficient way to manage cached data.

## Setup Instructions

### Framework Setup

1. **Java JDK Installation**: Ensure Java 17 is installed on your system. You can download it from [AdoptOpenJDK](https://adoptopenjdk.net/) or [Oracle's website](https://www.oracle.com/java/technologies/javase-jdk17-downloads.html).
   
2. **Gradle**: This project uses Gradle for dependency management and build. Gradle comes with a wrapper script (`gradlew` or `gradlew.bat`), so you don't need to have Gradle installed on your system.

### Database Setup

1. **MySQL Database**: This application requires a MySQL database. Install MySQL if it's not already installed and create a new database for the application.

2. **Schema Migration**: The `schema.sql` file located in the root directory contains the initial database schema. Run this script against your database to create the necessary tables:

   ```sql
   mysql -u yourusername -p yourdatabase < schema.sql
   ```

3. **Application Configuration**: Configure the `application.properties` file in the `src/main/resources` directory with your database connection details:

   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/yourdatabase
   spring.datasource.username=yourusername
   spring.datasource.password=yourpassword
   spring.jpa.hibernate.ddl-auto=update
   ```

### Running the Application

1. **Build the Application**: Navigate to the root directory of the project in a terminal and run the following command to build the application:

   ```shell
   ./gradlew build
   ```

2. **Run the Application**: After building the application, you can run it using the following command:

   ```shell
   ./gradlew bootRun
   ```

   Alternatively, you can run the compiled JAR file directly:

   ```shell
   java -jar build/libs/com.brhn-0.0.1-SNAPSHOT.jar
   ```


### Security Configuration

Our application secures API access through API key authentication, leveraging Spring Security's powerful filter-based security mechanism. Here's how we've implemented it and how it can be extended for user authentication:

#### API Key Authorization

- **Custom Filter**: We've created a custom Spring Security filter, `ApiKeyAuthFilter`, to intercept incoming requests to our API. This filter checks for the presence of an API key in the request headers. If the API key is missing or invalid, the filter blocks the request by returning a 401 Unauthorized response.

- **Filter Registration**: The `ApiKeyAuthFilter` is registered and configured in our Spring Security configuration class (`SecurityConfig`). It's added before Spring Security's `UsernamePasswordAuthenticationFilter` in the filter chain to ensure that API key authentication is processed early in the request lifecycle.

- **API Key Validation**: The filter validates the API key against a predefined value. For production scenarios, this process can be enhanced by validating against keys stored in a database or an external service.

- **Spring Security Configuration**: The `SecurityConfig` class extends Spring Security's configuration to customize request handling and authentication. It disables CSRF protection (common for stateless APIs) and configures endpoint access rules, ensuring that only authenticated requests can access the `/api/` endpoints.

#### Future Implementation of User Authentication

- **Extending the Security Model**: To add user authentication, we can introduce a `UserDetailsService` implementation that loads user details from a database. This service would be used in conjunction with a password encoder to verify user credentials securely.

- **Form Login or JWT Authentication**: For user login, we can configure additional authentication filters based on the application's needs. For example, form login can be supported for web applications, or JWT (JSON Web Token) authentication can be implemented for RESTful APIs, providing stateless, token-based access control.

- **Role-Based Access Control (RBAC)**: With user authentication in place, we can further refine our security model by implementing role-based access control. This involves assigning roles to users and configuring access rules in `SecurityConfig` to restrict access to certain API endpoints based on the user's role.

#### Technical Implementation Details

- **Spring Beans and Filters**: Our security filters, including the custom `ApiKeyAuthFilter`, are defined as Spring beans in the application context. This allows Spring Security to manage their lifecycle and integrate them into the security filter chain.

- **Integration with Springdoc OpenAPI**: The API documentation generated by Springdoc OpenAPI reflects our security configuration. We've configured OpenAPI to prompt for an API key, guiding users to authenticate when testing the API through the Swagger UI.

### Accessing the API with Authorization

- **API Key**: To access the protected endpoints, include the API key in the request header as specified in the Swagger UI documentation. For testing purposes, a sample API key is provided.

- **User Credentials**: (For future implementation) Once user authentication is added, API consumers will need to provide valid user credentials (username and password or a token) to access user-specific endpoints.


### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

:pencil2: *Write your text here*

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

# Caching Strategy for API Key Validation with Caffeine

Our application utilizes Caffeine, a high-performance caching library for Java, to optimize API key validation. This strategy significantly reduces database load and network latency by caching API key validation checks. Below, we detail the implementation and configuration of our caching solution.

## Configuration

We've integrated Caffeine caching into our Spring Boot application using the following configuration:

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public Caffeine<Object, Object> caffeineConfig() {
        return Caffeine.newBuilder().expireAfterWrite(60, TimeUnit.MINUTES);
    }

    @Bean
    public CacheManager cacheManager(Caffeine<Object, Object> caffeine) {
        CaffeineCacheManager caffeineCacheManager = new CaffeineCacheManager();
        caffeineCacheManager.setCaffeine(caffeine);
        return caffeineCacheManager;
    }
}
```

### Key Components

- **@EnableCaching**: Annotation to enable Spring's caching capabilities, allowing us to specify cache managers and cacheable operations within the application context.
  
- **Caffeine Configuration**: Defines the eviction policy for our cache. Here, we've set entries to expire 60 minutes after being written, helping manage stale data effectively.

- **Cache Manager**: Configures the application to use Caffeine as the caching framework. It's responsible for managing cache instances, facilitating cache operations such as creation, fetching, and eviction.

## Caching API Keys

To minimize database access for API key validation, we cache the results of validation checks. Our `Application` entity represents the applications with access to our API, each identified by a unique API key:

```java
@Entity
@Table(name = "applications")
public class Application {
    private String apiKey;
    // Other entity fields and methods
}
```

### Repository Caching

We use Spring Data JPA for data access and have enabled caching for API key lookups in our `ApplicationRepository`:

```java
public interface ApplicationRepository extends JpaRepository<Application, UUID> {
    @Cacheable(value = "applications", key = "#key")
    Optional<Application> findApplicationByApiKey(String key);
}
```

#### @Cacheable Annotation

- **value**: Specifies the cache name (`"applications"`), corresponding to a collection of application entities.
- **key**: The API key serves as the cache key, ensuring that repeated validation checks for the same API key hit the cache instead of the database.

## Benefits of Caching

This caching strategy offers several advantages:

- **Reduced Database Load**: By caching API key validation checks, we significantly reduce the number of direct database queries, alleviating load on our database servers.

- **Improved Performance**: Caching cuts down network latency involved in database calls, offering faster response times for API clients.

- **Scalability**: The caching mechanism helps our application scale by efficiently handling a high volume of API requests without corresponding linear increases in database traffic.

## Eviction Policy and Consistency

- The eviction policy ensures that cache entries are automatically invalidated after a certain period (60 minutes in our configuration), mitigating the risk of stale data affecting application security or functionality.

- For changes in API keys or permissions, the cache's time-to-live (TTL) ensures eventual consistency, where updates are reflected in the cache within the eviction period.

## Future Enhancements

- **Dynamic Cache Configuration**: Implementing a mechanism to adjust cache settings (e.g., TTL, maximum size) at runtime based on application load or other metrics.
  
- **User Authentication Caching**: Extending the caching strategy to user sessions or authentication tokens, further optimizing the security model as we introduce user authentication.

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

## Technical Implementation details of API Authorization

Our goal was to secure API endpoints by requiring a valid API key for access, while having a user authentication mechanism was optional. For simplicity, we stripped user authentication for now and focused on implementing api key authorization only for the rest api end points. Since this api is stateless, it would have taken one extra call to database for every request, so we had to use caching mechanism to avoid unnecessary database calls. We used spring security, MySQL database with caffeine caching. We customized spring filter chains using a custom authorization filter in Spring Boot.

## Design Overview

### Storing API Keys

- **Storage Mechanism**: API keys are stored within a `applications` database table. Each application accessing our API has a unique API key.
- **Security Consideration**: API keys are sensitive; thus, storing them securely enables us to manage access effectively and revoke or update keys as needed.

### Caching API Key Validations
To reduce the overhead of database lookups for every API request, we cache the validation results of API keys. This approach decreases response times and database load. We implemented Caffeine caching, known for its high performance and efficiency. The cache expires after 60 minutes, balancing between performance and data freshness.

## Technical Implementation

### 1. Spring Security Configuration

We leveraged Spring Security to enforce API key authentication across our API endpoints:

- **General Approach**: By default, all requests are allowed. However, requests to `/api/` endpoints undergo API key validation.
- **Custom Filter Integration**: A custom filter, `ApiKeyAuthFilter`, was developed to inspect requests for a valid API key in the `XPNSR-API-KEY` header.

### 2. Caffeine Caching Setup

Our caching configuration aims to optimize API key validation:
- **Configuration Class**: Defined in `CacheConfig`, this setup specifies cache properties, such as expiration policy.
- **Cache Manager**: Manages the caching logic, interfacing with Caffeine to store and retrieve validation results.

### 3. API Key Validation Process

The validation process involves checking the presence and validity of an API key with each request:

- **Extraction and Verification**: The `ApiKeyAuthFilter` extracts the API key from incoming requests, consulting the cache to verify its validity.
- **Database Fallback**: If a key isn't found in the cache, a database lookup is performed, and the result is cached for subsequent requests.
- **Unauthorized Access Handling**: Requests with invalid or missing API keys are immediately rejected with a `401 Unauthorized` status, ensuring API security.

### 4. Swagger UI Configuration

To aid in API testing and documentation, we configured Swagger UI to prompt for an API key:

- **Security Requirement Specification**: The OpenAPI configuration includes a security scheme for the API key, instructing Swagger UI to require an API key for trying out API endpoints.

## Extensibility and Future Work

While the current implementation focuses on API key validation, the architecture is designed for extensibility:

- **User Authentication**: The system can be expanded to include user-based authentication mechanisms, such as JWT or OAuth2, for finer-grained access control.
- **Role-Based Access Control (RBAC)**: Integrating RBAC would allow for differentiated access levels based on user roles, further enhancing security.


---

## Resources allocation
### Task Allocation

| **Task** | **Student** | **Estimated Time** |
|:--------:|:-----------:|:------------------:|
| API Authorization | K H M Burhan Uddin | 1 day |
| Swagger Modification | K H M Burhan Uddin | 6 hours |
| Cache Mechanism | Mubasshar Ali | 1 day |
| API Testing | Mubasshar Ali | 1 day |
| Get All Users | K H M Burhan Uddin | 2 hours |
| Get User by ID | K H M Burhan Uddin | 2 hours |
| Create User | K H M Burhan Uddin | 2 hours |
| Update User | K H M Burhan Uddin | 2 hours |
| Delete User | K H M Burhan Uddin | 1 hours |
| Get All Transactions | K H M Burhan Uddin | 2 hours |
| Get Transaction by ID | K H M Burhan Uddin | 2 hours |
| Create Transaction | K H M Burhan Uddin | 2 hours |
| Update Transaction | K H M Burhan Uddin | 2 hours |
| Delete Transaction | K H M Burhan Uddin | 1 hours |
| Get All Categories | K H M Burhan Uddin | 2 hours |
| Get Category by ID | K H M Burhan Uddin | 2 hours |
| Create Category | K H M Burhan Uddin | 2 hours |
| Update Category | K H M Burhan Uddin | 2 hours |
| Delete Category | K H M Burhan Uddin | 1 hours |
| Get All Bills | Mubasshar Ali | 2 hours |
| Get Bill by ID | Mubasshar Ali | 2 hours |
| Create Bill | Mubasshar Ali | 2 hours |
| Update Bill | Mubasshar Ali | 2 hours |
| Delete Bill | Mubasshar Ali | 1 hours |
| Get All Budgets | Mubasshar Ali | 2 hours |
| Get Budget by ID | Mubasshar Ali | 2 hours |
| Create Budget | Mubasshar Ali | 2 hours |
| Update Budget | Mubasshar Ali | 2 hours |
| Delete Budget | Mubasshar Ali | 1 hours |



