# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

## XPNSR: Travel Expense Tracker

XPNSR is a web application designed to track and manage travel expenses efficiently. This project emerged from the need for a tailored solution for managing financial aspects of traveling, which was not adequately addressed by existing applications. The application is being developed as part of the Programmable Web Project course.

### Tech Stack:
- **Frontend:** React, Javascript and Bootstrap 
- **Backend:** Spring, Java
- **API:** REST
- **API Docs:** Swagger
- **Database:** MySQL 


#### Core Functionality:
- **Geolocation-Based Expense Tracking:** XPNSR is designed to record and manage expenses incurred during travel, with a unique feature of tracking these expenses based on the user's geographical location.
- **Multi-Currency Support:** The application accommodates transactions in multiple currencies, making it ideal for international travel.

#### Transaction Management:
- **Diverse Transaction Types:** Users can record transactions as either earnings or expenses, providing a comprehensive financial overview.
- **Categorized Transactions:** Each transaction can be assigned to one or more categories. The application uses a sophisticated self-referencing relational structure in its database to organize these categories hierarchically.

#### Future Enhancements:
- **Budgeting Module:** Plans are in place to integrate a budgeting feature, allowing users to set and track travel budgets effectively.
- **Recurrent Billing Management:** A future update will include tracking regular monthly expenses such as rent and utility bills, broadening the app's utility beyond travel.

#### Reporting and Analysis:
- **Dynamic Reporting:** XPNSR will offer extensive reporting capabilities, allowing users to generate detailed reports and visual charts. These reports can be tailored for specific periods (monthly, yearly, or custom ranges).
- **Category and Budget-Based Reports:** Users will have the option to generate reports based on specific categories or against set budgets, providing valuable insights into their spending habits.


## 1. What is an API
An Application Programming Interface (API) acts as a link between various software systems, facilitating data sharing and communication between them. Our API will be essential in enabling the application and outside services to exchange travel expense-related data in the context of XPNSR.


## 2. Project API

The XPNSR API is for tracking and managing travel expenses. The API will provide functionalities to retrieve, update, and manipulate travel expense data, ensuring a user-friendly and dynamic experience for both developers and end-users.

## 3. API Integration within a Larger Architecture
The XPNSR project is not a monolith application; rather, a microservice architecture. Our API is designed to integrate into data analysis tool in the future, contributing to a cohesive ecosystem of services. As we envision it, the microservices architecture will consist of interconnected components, each responsible for a specific aspect of the XPNSR application.

For this, we can ask permission from the user to access his expense data anonymously. We can integrate it will data analysis or AI tools in future to analyse expenses in his geographical region. We can get that data and we can apply different machine learning models to predict Inflation and also we can guide the customers on how to cope with it. Also, the data we will acquire from customers will be used to guide them throughout the year about how they can survive different financial problems and will provide diverse solutions according to the preferences of the customers.

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---
This API serves as the basic layer for our project. In future we will enhance it through budgeting and reporting APIs. It will serve both mobile app and web frontend. In future, users will be allowed to grant anonymous access to their data. With explicit user permission, this data will become exportable through the export API, facilitating in-depth data analysis such as assessing living costs or tracking inflation in specific regions.


### TransactionDTO Object

The `TransactionDTO` is a data transfer object representing the details of a transaction. It encapsulates various properties of a transaction, including identifiers, dates, categories, and financial amounts.

#### Properties

| Field                | Type         | Description                               | Required |
|----------------------|--------------|-------------------------------------------|----------|
| `id`                 | Long         | Unique identifier for the transaction     | No       |
| `date`               | Instant      | Date and time of the transaction          | Yes      |
| `type`               | Enum         | Type of the transaction (e.g., INCOME, EXPENSE) | Yes |
| `primaryCategory`    | String       | Primary category of the transaction       | Yes      |
| `secondaryCategory`  | String       | Secondary category of the transaction     | No       |
| `amount`             | BigDecimal   | Amount involved in the transaction       | Yes      |
| `due`                | BigDecimal   | Due amount (if applicable)               | No       |
| `title`              | String       | Title or brief description of the transaction | No   |
| `description`        | String       | Detailed description of the transaction  | No       |
| `tags`               | String       | Tags associated with the transaction      | No       |

### Transactions API

#### Base URL: `/api`

#### 1. Create a New Transaction
- **Endpoint**: `POST /transactions`
- **Description**: Creates a new transaction.
- **Request Body**: `TransactionDTO`
- **Responses**:
  - `201 Created`: Returns the created transaction.
  - `400 Bad Request`: Transaction already has an ID or other validation errors.


#### 2. Update an Existing Transaction
- **Endpoint**: `PUT /transactions/{id}`
- **Description**: Updates an existing transaction.
- **URL Parameters**: `id` - ID of the transaction to update.
- **Request Body**: `TransactionDTO`
- **Responses**:
  - `200 OK`: Returns the updated transaction.
  - `400 Bad Request`: Validation errors or ID mismatches.


#### 3. Partial Update on a Transaction
- **Endpoint**: `PATCH /transactions/{id}`
- **Description**: Partially updates a transaction.
- **URL Parameters**: `id` - ID of the transaction to update.
- **Request Body**: Partial `TransactionDTO`
- **Responses**:
  - `200 OK`: Returns the updated transaction.
  - `400 Bad Request`: Validation errors.

#### 4. Get All Transactions
- **Endpoint**: `GET /transactions`
- **Description**: Retrieves all transactions.
- **Responses**:
  - `200 OK`: Returns a list of transactions.

#### 5. Get a Specific Transaction
- **Endpoint**: `GET /transactions/{id}`
- **Description**: Retrieves a specific transaction by ID.
- **URL Parameters**: `id` - ID of the transaction to retrieve.
- **Responses**:
  - `200 OK`: Returns the requested transaction.

#### 6. Delete a Transaction
- **Endpoint**: `DELETE /transactions/{id}`
- **Description**: Deletes a transaction by ID.
- **URL Parameters**: `id` - ID of the transaction to delete.
- **Responses**:
  - `204 No Content`: Successful deletion of the transaction.



### User Management API

#### Base URL: `/api/admin`

#### 1. Create a New User
- **Endpoint**: `POST /users`
- **Description**: Creates a new user.
- **Request Body**: `AdminUserDTO`
- **Responses**:
  - `201 Created`: Returns the new user.
  - `400 Bad Request`: Login or email already in use.

#### 2. Update an Existing User
- **Endpoint**: `PUT /users`
- **Description**: Updates an existing user.
- **Request Body**: `AdminUserDTO`
- **Responses**:
  - `200 OK`: Returns the updated user.
  - `400 Bad Request`: Email or login already in use.

#### 3. Get All Users
- **Endpoint**: `GET /users`
- **Description**: Retrieves all users.
- **Responses**:
  - `200 OK`: Returns a list of users.

#### 4. Get Specific User by Login
- **Endpoint**: `GET /users/{login}`
- **Description**: Retrieves a specific user by login.
- **URL Parameters**: `login` - Login of the user to retrieve.
- **Responses**:
  - `200 OK`: Returns the requested user.

#### 5. Delete a User
- **Endpoint**: `DELETE /users/{login}`
- **Description**: Deletes a user by login.
- **URL Parameters**: `login` - Login of the user to delete.
- **Responses**:
  - `204 No Content`: Successful deletion of the user.


---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: *Write your text here and draw the diagram*

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

---

# API Usage
This API will be used by the mobile app and web api frontend, also will be used by some data analysis tools in future


## Transactions API

### 1. Creating a New Transaction
   - **Endpoint**: `POST /api/transactions`
   - **Usage**: To create a new transaction, send a POST request with a `TransactionDTO` object in the request body. Ensure that the `id` field is not included as it is generated by the system.
   - **Example**: 
     ```json
     POST /api/transactions
     {
       "date": "2024-01-26T10:00:00Z",
       "type": "EXPENSE",
       "primaryCategory": "Groceries",
       "amount": 50.00
     }
     ```

### 2. Updating an Existing Transaction
   - **Endpoint**: `PUT /api/transactions/{id}`
   - **Usage**: To update an existing transaction, send a PUT request with the transaction's `id` in the URL and a complete `TransactionDTO` object in the request body.
   - **Example**:
     ```json
     PUT /api/transactions/123
     {
       "id": 123,
       "date": "2024-01-26T10:00:00Z",
       "type": "INCOME",
       "primaryCategory": "Salary",
       "amount": 1000.00
     }
     ```

### 3. Partial Update on a Transaction
   - **Endpoint**: `PATCH /api/transactions/{id}`
   - **Usage**: For partial updates, use PATCH with the transaction `id` and include only the fields that need updating in the `TransactionDTO` object.
   - **Example**:
     ```json
     PATCH /api/transactions/123
     {
       "secondaryCategory": "Bonus"
     }
     ```

### 4. Retrieving All Transactions
   - **Endpoint**: `GET /api/transactions`
   - **Usage**: Send a GET request to retrieve a list of all transactions.

### 5. Retrieving a Specific Transaction
   - **Endpoint**: `GET /api/transactions/{id}`
   - **Usage**: To retrieve a specific transaction, send a GET request with the transaction `id` in the URL.
   - **Example**: `GET /api/transactions/123`

### 6. Deleting a Transaction
   - **Endpoint**: `DELETE /api/transactions/{id}`
   - **Usage**: Send a DELETE request with the transaction `id` to remove it from the system.
   - **Example**: `DELETE /api/transactions/123`

## User Management API

### 1. Creating a New User
   - **Endpoint**: `POST /api/admin/users`
   - **Usage**: To create a new user, send a POST request with an `AdminUserDTO` object in the request body.
   - **Example**:
     ```json
     POST /api/admin/users
     {
       "login": "newuser",
       "email": "newuser@example.com"
     }
     ```

### 2. Updating an Existing User
   - **Endpoint**: `PUT /api/admin/users`
   - **Usage**: To update a user, send a PUT request with an `AdminUserDTO` object in the request body.
   - **Example**:
     ```json
     PUT /api/admin/users
     {
       "login": "existinguser",
       "email": "updatedemail@example.com"
     }
     ```

### 3. Retrieving All Users
   - **Endpoint**: `GET /api/admin/users`
   - **Usage**: Send a GET request to retrieve a list of all users.

### 4. Retrieving a Specific User by Login
   - **Endpoint**: `GET /api/admin/users/{login}`
   - **Usage**: To retrieve a specific user by their login, send a GET request with the user's login in the URL.
   - **Example**: `GET /api/admin/users/user123`

### 5. Deleting a User
   - **Endpoint**: `DELETE /api/admin/users/{login}`
   - **Usage**: To delete a user, send a DELETE request with the user's login in the URL.
   - **Example**: `DELETE /api/admin/users/user123`




## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



An API that resembles the functionality of XPNSR is the Expensify API.
Expensify API Overview:
Functionality Provided by Expensify API:
Expense Tracking:
The Expensify API allows users to track and manage expenses efficiently, similar to the core functionality of XPNSR.
Receipt Capture:
Like XPNSR, Expensify offers the ability to capture and store receipts digitally, making it convenient for users to manage their travel expenses.
Report Generation:
Expensify provides functionalities for generating detailed expense reports, summarizing travel expenses for better financial insights.
Integration Capabilities:
Expensify is known for its integration capabilities with various accounting and financial tools, enhancing its usability and flexibility.
API Classification:
The Expensify API falls under the category of CRUD REST API (Create, Read, Update, Delete Representational State Transfer). Here's the justification:
Create, Read, Update, Delete (CRUD): The Expensify API supports operations to create new expenses, retrieve existing ones, update information, and delete records. This aligns with the typical CRUD operations associated with RESTful APIs.
RESTful Design: The API follows RESTful principles, utilizing standard HTTP methods (GET, POST, PUT, DELETE) for interaction. This design simplifies integration and ensures a stateless communication model.
Example Client Using Expensify API:
One notable example of a client using the Expensify API is the Zapier integration platform. Zapier allows users to create automated workflows (Zaps) between Expensify and other applications, streamlining the expense management process. For instance, a user might set up a Zap to automatically create an entry in Expensify whenever a new expense is added to a specified project management tool.


---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 