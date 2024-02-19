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

## List of implemented resources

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

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|Resource Name 1       |              |                      |                      |             |
|Resource Name 2       |              |                      |                      |             |

---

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

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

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

:pencil2: *Write your text here*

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

:pencil2: *Write your text here*

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 


