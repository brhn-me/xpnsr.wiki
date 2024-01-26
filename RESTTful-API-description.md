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
This API serves as the foundational layer for our project, paving the way for future enhancements through budgeting and reporting APIs. Designed to cater to both mobile app and web frontend functionalities, it empowers users to grant anonymous access to their data. With explicit user permission, this data becomes exportable through the API, facilitating in-depth data analysis such as assessing living costs or tracking inflation in specific regions.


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
- **Sample Request**:
  ```json
  {
    "date": "2022-01-01T00:00:00Z",
    "type": "EXPENSE",
    "primaryCategory": "Utilities",
    "amount": 100.00
  }
  ```

#### 2. Update an Existing Transaction
- **Endpoint**: `PUT /transactions/{id}`
- **Description**: Updates an existing transaction.
- **URL Parameters**: `id` - ID of the transaction to update.
- **Request Body**: `TransactionDTO`
- **Responses**:
  - `200 OK`: Returns the updated transaction.
  - `400 Bad Request`: Validation errors or ID mismatches.
- **Sample Request**:
  ```json
  {
    "id": 1,
    "date": "2022-01-01T00:00:00Z",
    "type": "EXPENSE",
    "primaryCategory": "Utilities",
    "amount": 120.00
  }
  ```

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

:pencil2: *Write your text here*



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



:pencil2: *Write your text here*

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 