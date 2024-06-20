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

### Architecture Overview

The REST API employs a layered architecture that emphasizes separation of concerns, ensuring each component focuses on a specific aspect of the application's functionality. This structure enhances scalability and maintainability, facilitating the development and management of complex systems. Below is an overview of the key components within this architecture:

- **Data Models**: The foundation of the application, data models define the structure of data. Entities such as `User`, `Category`, `Transaction`, `Budget`, and `Bill` are essential to the domain. These models leverage JPA annotations for object-relational mapping and to enforce validation constraints, ensuring the integrity and consistency of data across the application.

- **Repositories**: Acting as the data access layer, repositories provide an abstraction over the underlying database interactions. Utilizing Spring Data JPA, repositories like `UserRepository`, `CategoryRepository`, `TransactionRepository`, `BudgetRepository`, and `BillRepository` simplify CRUD operations. This abstraction layer streamlines data manipulation, reducing boilerplate code and facilitating a clean separation between the application's business logic and database operations.

- **Services**: The service layer encapsulates the application's business logic. It mediates interactions between the API's controllers and its repositories, processing data, applying business rules, and ensuring data validity. Services such as `TransactionService` play a crucial role in executing the core functionalities of the application, bridging the gap between the data models and the APIs that expose them to clients.

- **DTOs (Data Transfer Objects)**: DTOs serve as intermediaries for data transfer between the client-side and the server-side of the application. They abstract the internal representation of data models, simplifying the data exposed to clients. DTOs, exemplified by `TransactionDTO`, ensure that sensitive or irrelevant entity details are not disclosed in API responses, enhancing security and reducing payload size.

- **Mappers**: To facilitate the translation between entities and DTOs, mappers are employed. These components handle the conversion of data models to DTOs and vice versa, maintaining a clear boundary between the API's external interfaces and its internal domain models. Mappers ensure that changes to the data layer do not directly impact the API's contract with its consumers.

- **Controllers (APIs)**: Controllers are the entry points to the API, handling incoming HTTP requests and generating appropriate responses. By defining endpoints for accessing and manipulating the application's resources, controllers implement the RESTful principles that guide the API's design. Utilizing Spring MVC annotations, controllers such as `TransactionApi`, `UserApi`, `CategoryApi`, `BudgetApi`, and `BillApi` organize the routing of requests and the assembly of responses, ensuring a coherent and intuitive API structure.

![](https://www.interviewbit.com/blog/wp-content/uploads/2022/06/Spring-Boot-Architecture-1-601x1024.png)
[Image Source](https://www.interviewbit.com/blog/wp-content/uploads/2022/06/Spring-Boot-Architecture-1-601x1024.png)

### Data Loader

The Data Loader component plays a crucial role in initializing the application with sample data upon startup, ensuring that the application's database is pre-populated with essential data for immediate use. This component leverages Spring's `CommandLineRunner` interface to execute its data-loading logic once the application context is fully loaded and the application has started.

- **Functionality**: The DataLoader automatically checks for the presence of data in each repository (`UserRepository`, `CategoryRepository`, etc.). If no data is found, it proceeds to insert predefined sets of data into the database. This includes creating sample users, transactions, categories, budgets, and bills, facilitating immediate interaction with the API for testing and development purposes.

### Entity and DTO Validations

To maintain data integrity and ensure that the API clients submit valid data, the application extensively uses entity and DTO validations.

- **Entity Validation**: Entities are annotated with JPA and Jakarta Bean Validation annotations to enforce constraints at the database level and during the persistence lifecycle. For instance, `@NotNull`, `@Size`, and `@Min` annotations ensure that fields such as transaction amounts, user names, and category names meet specified criteria before an entity is persisted or updated in the database.
  
- **DTO Validation**: Similar to entities, DTOs employ validation annotations to ensure that data received from API clients adheres to defined constraints. These validations are performed at the controller level before the data is mapped to entities or processed by the service layer, providing an early validation mechanism that prevents invalid data from propagating through the system.

### Exception Handlers

Exception handling in the API is centralized through the use of `@ControllerAdvice` annotated components, which enable global exception handling across all controllers.

- **Custom Exceptions**: The application defines several custom exception classes (`NotFoundError`, `BadRequestError`, `UserExistsError`, etc.), each associated with specific HTTP status codes via `@ResponseStatus` annotations. These exceptions are used throughout the service layer to indicate various error states.
  
- **Global Exception Handler**: The `GlobalExceptionHandler` class captures exceptions thrown during the handling of HTTP requests and constructs appropriate `ResponseEntity` objects encapsulating error details. This class handles:
  - **Custom Application Exceptions**: Converts custom exceptions to HTTP responses with the correct status codes and error messages.
  - **Validation Exceptions**: Catches validation-related exceptions (e.g., `MethodArgumentNotValidException`) and returns a detailed response with validation errors.
  - **Generic Exceptions**: Ensures that any unhandled exceptions are caught and returned as `500 Internal Server Error` responses, preventing sensitive error information from being exposed to clients.

# RESTful API implementation



<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

### Bills API
**Resource Class: BillApi**

| Method | Resource URL             | Description                                           | Parameter Description                   | Implemented |
|--------|--------------------------|-------------------------------------------------------|-----------------------------------------|-------------|
| GET    | `/api/bills`             | Retrieves a paginated list of bills.                  | **Optional Query Parameters:** <br> - `page` (int): Page number to retrieve <br> - `size` (int): Number of records per page <br> - `sort` (String): Sort order, (Value:`ASC` OR `DESC`) | Yes         |
| POST   | `/api/bills`             | Creates a new bill record.                            | **Body:** <br> - `BillDTO` (JSON): Details of the bill to create | Yes         |
| GET    | `/api/bills/{id}`        | Retrieves a specific bill by ID.                      | **Path Variable:** <br> - `id` (int): ID of the bill to retrieve | Yes         |
| PUT    | `/api/bills/{id}`        | Updates an existing bill record identified by ID.     | **Path Variable:** <br> - `id` (int): ID of the bill to update <br> **Body:** <br> - `BillDTO` (JSON): Updated details of the bill | Yes         |
| DELETE | `/api/bills/{id}`        | Deletes a bill record identified by ID.               | **Path Variable:** <br> - `id` (int): ID of the bill to delete | Yes         |

**Sample BillDTO (JSON)**
```json
{
  "tenure": 12,
  "amount": 1500.00,
  "categoryId": "salary"
}
```

### Budgets API
**Resource Class: BudgetApi**

| Method | Resource URL              | Description                                           | Parameter Description                   | Implemented |
|--------|---------------------------|-------------------------------------------------------|-----------------------------------------|-------------|
| GET    | `/api/budgets`            | Retrieves a paginated list of budgets.                | **Optional Query Parameters:** <br> - `page` (int): Page number to retrieve <br> - `size` (int): Number of records per page <br> - `sort` (String): Sort order (Value: `ASC` OR `DESC`) | Yes         |
| POST   | `/api/budgets`            | Creates a new budget record.                          | **Body:** <br> - `BudgetDTO` (JSON): Details of the budget to create | Yes         |
| GET    | `/api/budgets/{id}`       | Retrieves a specific budget by ID.                    | **Path Variable:** <br> - `id` (int): ID of the budget to retrieve | Yes         |
| PUT    | `/api/budgets/{id}`       | Updates an existing budget record identified by ID.   | **Path Variable:** <br> - `id` (int): ID of the budget to update <br> **Body:** <br> - `BudgetDTO` (JSON): Updated details of the budget | Yes         |
| DELETE | `/api/budgets/{id}`       | Deletes a budget record identified by ID.             | **Path Variable:** <br> - `id` (int): ID of the budget to delete | Yes         |

**Sample BudgetDTO (JSON)**
```json
{
  "title": "Monthly Budget",
  "description": "Budget for the month of June",
  "amount": 5000.00,
  "currency": "USD",
  "categoryId": "groceries",
  "userId": 1
}
```

### Categories API
**Resource Class: CategoryApi**

| Method | Resource URL                 | Description                                           | Parameter Description                   | Implemented |
|--------|------------------------------|-------------------------------------------------------|-----------------------------------------|-------------|
| GET    | `/api/categories`            | Retrieves a paginated list of categories.             | **Optional Query Parameters:** <br> - `page` (int): Page number to retrieve <br> - `size` (int): Number of records per page <br> - `sort` (String): Sort order (Value: `ASC` OR `DESC`) | Yes         |
| POST   | `/api/categories`            | Creates a new category record.                        | **Body:** <br> - `CategoryDTO` (JSON): Details of the category to create | Yes         |
| GET    | `/api/categories/{id}`       | Retrieves a specific category by ID.                  | **Path Variable:** <br> - `id` (String): ID of the category to retrieve | Yes         |
| PUT    | `/api/categories/{id}`       | Updates an existing category record identified by ID. | **Path Variable:** <br> - `id` (String): ID of the category to update <br> **Body:** <br> - `CategoryDTO` (JSON): Updated details of the category | Yes         |
| DELETE | `/api/categories/{id}`       | Deletes a category record identified by ID.           | **Path Variable:** <br> - `id` (String): ID of the category to delete | Yes         |

**Sample CategoryDTO (JSON)**
```json
{
  "name": "Gas",
  "type": "EXPENSE",
  "icon": "gas-icon",
  "description": "Monthly gas bills",
  "parentId": "utility"
}
```

### Users API
**Resource Class: UserApi**

| Method | Resource URL           | Description                                           | Parameter Description                   | Implemented |
|--------|------------------------|-------------------------------------------------------|-----------------------------------------|-------------|
| GET    | `/api/users`           | Retrieves a paginated list of users.                  | **Optional Query Parameters:** <br> - `page` (int): Page number to retrieve <br> - `size` (int): Number of records per page <br> - `sort` (String): Sort order (Value: `ASC` OR `DESC`) | Yes         |
| POST   | `/api/users`           | Creates a new user record.                            | **Body:** <br> - `UserDTO` (JSON): Details of the user to create | Yes         |
| GET    | `/api/users/{id}`      | Retrieves a specific user by ID.                      | **Path Variable:** <br> - `id` (int): ID of the user to retrieve | Yes         |
| PUT    | `/api/users/{id}`      | Updates an existing user record identified by ID.     | **Path Variable:** <br> - `id` (int): ID of the user to update <br> **Body:** <br> - `UserDTO` (JSON): Updated details of the user | Yes         |
| DELETE | `/api/users/{id}`      | Deletes a user record identified by ID.               | **Path Variable:** <br> - `id` (int): ID of the user to delete | Yes         |

**Sample UserDTO (JSON)**
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "activated": true
}
```

### Transactions API
**Resource Class: TransactionApi**

| Method | Resource URL                    | Description                                           | Parameter Description                   | Implemented |
|--------|---------------------------------|-------------------------------------------------------|-----------------------------------------|-------------|
| GET    | `/api/transactions`             | Retrieves a paginated list of transactions.           | **Optional Query Parameters:** <br> - `page` (int): Page number to retrieve <br> - `size` (int): Number of records per page <br> - `sort` (String): Sort order (Value: `ASC` OR `DESC`) | Yes         |
| POST   | `/api/transactions`             | Creates a new transaction record.                     | **Body:** <br> - `TransactionDTO` (JSON): Details of the transaction to create | Yes         |
| GET    | `/api/transactions/{id}`        | Retrieves a specific transaction by ID.               | **Path Variable:** <br> - `id` (int): ID of the transaction to retrieve | Yes         |
| PUT    | `/api/transactions/{id}`        | Updates an existing transaction record identified by ID. | **Path Variable:** <br> - `id` (int): ID of the transaction to update <br> **Body:** <br> - `TransactionDTO` (JSON): Updated details of the transaction | Yes         |
| DELETE | `/api/transactions/{id}`        | Deletes a transaction record identified by ID.        | **Path Variable:** <br> - `id` (int): ID of the transaction to delete | Yes         |

**Sample TransactionDTO (JSON)**
```json
{
  "date": "2024-06-14T00:00:00.000Z",
  "type": "EXPENSE",
  "amount": 200.00,
  "due": 0.00,
  "title": "Vegetable Shopping",
  "currency": "USD",
  "city": "New York",
  "country": "USA",
  "description": "Weekly groceries",
  "tags": "grocery, food",
  "primaryCategoryId": "groceries",
  "secondaryCategoryId": "vegetables"
}
```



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


Our API is designed to conform to REST principles to ensure that it is easy to use, scalable, and maintainable. 

### Addressability
Every resource in our API is accessible via a unique URI. This allows clients to interact with each resource directly using standard HTTP methods.

**Examples:**
- **Bills**: The `Bill` resource can be accessed via `/api/bills` for a collection of bills or `/api/bills/{id}` for a specific bill.
  - `GET /api/bills`: Retrieves a paginated list of bills.
  - `POST /api/bills`: Creates a new bill record.
  - `GET /api/bills/{id}`: Retrieves a specific bill by ID.
  - `PUT /api/bills/{id}`: Updates an existing bill record identified by ID.
  - `DELETE /api/bills/{id}`: Deletes a bill record identified by ID.
  
Each URI uniquely identifies a resource, ensuring clear addressability within the API.

### Uniform Interface
Our API adheres to uniform interface principle by using standard HTTP methods (GET, POST, PUT, DELETE) for all resource interactions. 

**Examples:**
- **HTTP GET**: Retrieves data from the server.
  - `GET /api/bills`: Fetches a list of bills.
  - `GET /api/users/{id}`: Fetches details of a specific user.
- **HTTP POST**: Creates a new resource.
  - `POST /api/budgets`: Creates a new budget record.
  - `POST /api/transactions`: Creates a new transaction record.
- **HTTP PUT**: Updates an existing resource.
  - `PUT /api/categories/{id}`: Updates details of an existing category.
  - `PUT /api/bills/{id}`: Updates an existing bill record.
- **HTTP DELETE**: Deletes a resource.
  - `DELETE /api/users/{id}`: Deletes a user record.
  - `DELETE /api/transactions/{id}`: Deletes a transaction record.


### Statelessness
Our API adheres to the statelessness principle, meaning that the server does not store any session state between requests. Instead, we use an API key authorization mechanism to identify the user or client of the API. Each HTTP request includes an authentication key in the header, which identifies the client. Along with this key, request query string parameters, path variables, and request bodies are used to transfer all necessary information for the server to understand and process each request.

By ensuring that each request is self-contained and includes all required data, the server does not need to retain any information about previous requests. This approach enhances scalability and reliability, as the server can handle each request independently, without relying on any stored session data.

**Examples:**
- **Authentication**: Each request must include an API key in the header to authenticate the client.
 `XPNSR-API-KEY: CLIENT_API_KEY`
- **Self-Contained Requests**: Each API request includes all necessary data, such as authentication tokens and parameters.
  - When a client requests to retrieve a specific bill using `GET /api/bills/{id}`, the request must include the necessary authentication token and the bill ID.
- **No Server-Side Session State**: The server does not retain any session state between requests. Each request is processed independently.
  - `POST /api/bills` with a request body containing bill details will create a new bill without relying on any previous interactions.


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

Certainly! Here's a concise documentation section for code quality checks using PMD:

Certainly! Here is the updated documentation section that includes information about using both PMD and Checkstyle for code quality checks:

### Code Quality Check with PMD and Checkstyle

#### PMD

PMD is a static code analysis tool that identifies common programming flaws such as unused variables, empty catch blocks, and unnecessary object creation.

To check code quality using PMD, run the following commands:

```sh
./gradlew pmdMain pmdTest
```

After running the commands, PMD generates reports in the `build/reports/pmd` directory as HTML files.

#### Checkstyle

Checkstyle is a development tool to help programmers write Java code that adheres to a coding standard. It automates the process of checking Java code to ensure it meets a predefined coding style.

To check code quality using Checkstyle, run the following commands:

```sh
./gradlew checkstyleMain checkstyleTest
```

After running the commands, Checkstyle generates reports in the `build/reports/checkstyle` directory as HTML files.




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

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<blockquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</blockquote>
</details>

---

:pencil2: 
In this API, a custom URL converter handles the `transactionType` parameter for the monthly and yearly report endpoints. The `StringToTransactionTypeConverter` ensures string values in the URL (EARNING or EXPENSE) are correctly mapped to the `TransactionType` enum.

**Custom Converter Implementation:**
- **Converter Class:** `StringToTransactionTypeConverter`
- **Configuration:** Registered in Spring via `WebConfig`.

**URL Parameters:**

1. **Monthly Report Endpoint (`/api/reports/monthly-{transactionType}`)**
   - **Parameter:** `{transactionType}`
   - **Type:** TransactionType (Enum)
   - **Converter Used:** `StringToTransactionTypeConverter`
   - **Reason:** Ensures only valid enum values are accepted.

2. **Yearly Report Endpoint (`/api/reports/yearly-{transactionType}`)**
   - **Parameter:** `{transactionType}`
   - **Type:** TransactionType (Enum)
   - **Converter Used:** `StringToTransactionTypeConverter`
   - **Reason:** Ensures the parameter maps correctly to a valid enum value.

**Trade-offs and Considerations:**

**Advantages:**
- **Type Safety:** Validates `transactionType` as a `TransactionType` enum, reducing errors.
- **Code Clarity:** Simplifies controller logic by handling conversion separately.

**Trade-offs:**
- **Initial Setup:** Additional setup to create and register the converter.
- **Flexibility:** Strict enforcement of valid enum values might limit flexibility.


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

### Schema Validation in the Application

Schema validation in the application ensures that data integrity is maintained and that only valid data is accepted and processed. This validation occurs at multiple layers within the application architecture, primarily focusing on Data Transfer Objects (DTOs), entities, and during the persistence operations. This multi-layered approach to validation helps in catching errors early in the request processing pipeline, improving data quality, and providing clear feedback to clients.

#### DTO Validation

Data Transfer Objects (DTOs) serve as the data carriers between the client and the server. Validations on DTOs are enforced using Jakarta Bean Validation annotations, ensuring that the incoming data from the clients meets the application’s requirements before any processing occurs.

- **`@NotNull`, `@NotBlank`, `@Email`, and `@Size`**: These annotations are used to ensure that required fields are present, non-empty, and conform to specific constraints such as length limits or email formats. For example, the `UserDTO` class uses `@NotBlank` and `@Email` to validate that the email field is not blank and is a valid email address, respectively.
  
- **`@Min`**: This annotation ensures that numerical fields, such as `amount` in `TransactionDTO` and `tenure` in `BillDTO`, are greater than or equal to a specified minimum value, reinforcing business rules directly at the data entry point.

#### Entity Validation

Similar to DTOs, entity classes are annotated with validation constraints to safeguard the application’s data integrity at the model level. These constraints are enforced by the JPA provider during the persistence operations to the database.

- **Constraints on entities**: Ensure that the data being saved or updated in the database adheres to the defined rules. For instance, the `@Column(nullable = false)` annotation combined with `@NotNull` in entity classes like `Transaction` ensures that essential fields such as `date`, `type`, and `amount` cannot be null.

#### Persistence Layer Validation

During the persistence operations, JPA works alongside the validation constraints defined in the entity classes to enforce data integrity. This layer of validation acts as a final check before data is persisted to the database, catching any violations of constraints that could potentially compromise data integrity.

- **Automatic Validation**: When an attempt is made to persist or update an entity, the JPA provider automatically triggers the validation constraints defined in the entity class. If any constraint violations are found, a `ConstraintViolationException` is thrown, preventing the operation and ensuring that only valid data is stored in the database.

#### Exception Handling for Validation Errors

The application implements a global exception handling mechanism to catch and respond to validation errors gracefully.

- **Custom Exception Handling**: The application defines custom exceptions for different error scenarios, including validation errors. The `GlobalExceptionHandler` class captures these exceptions and formats them into user-friendly error messages sent back to the client, facilitating debugging and correction of data submissions.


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



