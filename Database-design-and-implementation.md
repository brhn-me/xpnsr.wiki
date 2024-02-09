# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---
<h1>Database Model XPNSR</h1>
<h3>User Table</h3>
<p>The User entity stores information about the individuals using the expense tracker. It includes details such as login credentials, personal information (first name, last name), contact information (email), and system-related attributes (activation status, language preference, etc.).
</p>
```
CREATE TABLE User (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    login VARCHAR(50) UNIQUE NOT NULL,
    password_hash VARCHAR(60) NOT NULL,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(254) UNIQUE,
    activated BOOLEAN NOT NULL DEFAULT FALSE,
    lang_key VARCHAR(10),
    image_url VARCHAR(256),
    activation_key VARCHAR(20),
    reset_key VARCHAR(20),
    reset_date TIMESTAMP,
    created_by VARCHAR(50),
    created_date TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    last_modified_by VARCHAR(50),
    last_modified_date TIMESTAMP
);
```

<h3>Category Table</h3>
<p>
The Category entity classifies transactions into different types for better organization and reporting. It supports a hierarchical structure (e.g., a parent_id to allow for subcategories) and includes details like name, icon, and description.
</p>
<p>
```
CREATE TABLE category (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    icon VARCHAR(255),
    description VARCHAR(255),
    parent_id INT,
    CONSTRAINT fk_category_parent FOREIGN KEY (parent_id) REFERENCES category(id)
);
```
</p>
<h3>Transaction Table</h3>
<p>
The Transaction entity records every financial transaction made by the user. It includes comprehensive details such as the date, type (income or expense), categories, amount, currency, and optional attributes like a description, tags, and geolocation data.
</p>
<p>
```
CREATE TABLE transaction (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    date TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    type VARCHAR(255) NOT NULL,
    primary_category VARCHAR(255) NOT NULL,
    secondary_category VARCHAR(255),
    amount DECIMAL(21, 2) NOT NULL,
    due DECIMAL(21, 2),
    title VARCHAR(255),
    currency VARCHAR(10),
    city VARCHAR(100),
    location_x DECIMAL(10, 6),
    location_y DECIMAL(10, 6),
    description VARCHAR(255),
    tags VARCHAR(255),
    category_id INT,
    User_id BIGINT NOT NULL,
    CONSTRAINT fk_transaction_user FOREIGN KEY (User_id) REFERENCES User(id),
    CONSTRAINT fk_transaction_category FOREIGN KEY (category_id) REFERENCES category(id)
);
```
</p>

<h3>Budget Table</h3>
<p>
The Budget entity allows users to set financial goals for different categories. It contains information such as the description, title, targeted category, planned amount, and currency.
</p>
<p>
```
CREATE TABLE Budget (
    id INT AUTO_INCREMENT PRIMARY KEY,
    description VARCHAR(255),
    title VARCHAR(255),
    category_id INT NOT NULL,
    amount DECIMAL(21, 2) NOT NULL,
    currency VARCHAR(10),
    CONSTRAINT fk_budget_category FOREIGN KEY (category_id) REFERENCES category(id)
);
```
</p>

<h3>Recurring bills Table</h3>
<p>
The RecurringBills entity tracks regular expenses or incomes over a specified tenure. It includes the amount, tenure, associated categories, and optionally links to a specific budget for tracking purposes.
</p>
<p>
```
CREATE TABLE recurring_bills (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    amount DECIMAL(21, 2) NOT NULL,
    tenure INT NOT NULL,
    primary_category VARCHAR(255) NOT NULL,
    secondary_category VARCHAR(255)
    );
```
</p>
<h1>Relationships</h1>

<h3>User to Transactions</h3>
- *One-to-Many*: A single user can have multiple transactions. This relationship is mapped through the User_id in the Transaction entity, indicating which user a transaction belongs to.

<h3>Category Relationships</h3>
- *Self-referencing One-to-Many*: Categories can have a parent-child relationship, enabling a hierarchical structure. A category may belong to another category as its subcategory, mapped through the parent_id.

<h3>Transaction to Category</h3>
- *Many-to-One*: Transactions are linked to categories to indicate their classification. Each transaction is associated with a primary (and optionally a secondary) category.

<h3>Budget to Category</h3>
- *Many-to-One*: Each budget is associated with a specific category, allowing users to set financial goals for various spending or income categories.



:pencil2: *The table can have the following structure*

### Entity Attributes and Characteristics

#### User
| **Name**          | **Type**       | **Restrictions**                 | **Description**                   | **Characteristics**             | **Links**               |
|-------------------|----------------|----------------------------------|-----------------------------------|---------------------------------|-------------------------|
| id                | BIGINT         | AUTO_INCREMENT, PRIMARY KEY      | Unique identifier for the user    | Unique, Auto-increment          | Primary Key             |
| login             | VARCHAR(50)    | UNIQUE NOT NULL                   | User's login name                 | Unique, Not null                |                         |
| password_hash     | VARCHAR(60)    | NOT NULL                          | Hash of the user's password       | Not null                        |                         |
| first_name        | VARCHAR(50)    |                                  | User's first name                 |                                 |                         |
| last_name         | VARCHAR(50)    |                                  | User's last name                  |                                 |                         |
| email             | VARCHAR(254)   | UNIQUE                            | User's email address              | Unique                          |                         |
| activated         | BOOLEAN        | NOT NULL DEFAULT FALSE            | Whether the user is activated     | Not null, Default false         |                         |
| lang_key          | VARCHAR(10)    |                                  | Language key for localization     |                                 |                         |
| image_url         | VARCHAR(256)   |                                  | URL to the user's image           |                                 |                         |
| activation_key    | VARCHAR(20)    |                                  | Key for activating the user       |                                 |                         |
| reset_key         | VARCHAR(20)    |                                  | Key for password reset            |                                 |                         |
| reset_date        | TIMESTAMP      |                                  | Date for password reset           |                                 |                         |
| created_by        | VARCHAR(50)    |                                  | Identifier for creator of the user|                                 |                         |
| created_date      | TIMESTAMP      | NOT NULL DEFAULT CURRENT_TIMESTAMP| Creation date of the user         | Not null, Default current_timestamp |                     |
| last_modified_by  | VARCHAR(50)    |                                  | Identifier for last modifier      |                                 |                         |
| last_modified_date| TIMESTAMP      |                                  | Last modified date                |                                 |                         |

#### Category
| **Name**          | **Type**       | **Restrictions**                 | **Description**                   | **Characteristics**             | **Links**               |
|-------------------|----------------|----------------------------------|-----------------------------------|---------------------------------|-------------------------|
| id                | INT            | AUTO_INCREMENT, PRIMARY KEY      | Unique identifier for the category| Unique, Auto-increment          | Primary Key             |
| name              | VARCHAR(255)   | NOT NULL                          | Name of the category              | Not null                        |                         |
| icon              | VARCHAR(255)   |                                  | Icon representing the category    |                                 |                         |
| description       | VARCHAR(255)   |                                  | Description of the category       |                                 |                         |
| parent_id         | INT            |                                  | ID of the parent category         |                                 | fk_category_parent (Foreign Key) |


#### Transaction
| **Name**             | **Type**         | **Restrictions**                    | **Description**                         | **Characteristics**       | **Links**                               |
|----------------------|------------------|-------------------------------------|-----------------------------------------|---------------------------|-----------------------------------------|
| id                   | BIGINT           | AUTO_INCREMENT, PRIMARY KEY         | Unique identifier for the transaction   | Unique, Auto-increment    | Primary Key                             |
| date                 | TIMESTAMP        | NOT NULL DEFAULT CURRENT_TIMESTAMP  | Date and time of the transaction        | Not null, Default current_timestamp |                                       |
| type                 | VARCHAR(255)     | NOT NULL                             | Type of the transaction (income/expense)| Not null                  |                                         |
| primary_category     | VARCHAR(255)     | NOT NULL                             | Primary category of the transaction     | Not null                  |                                         |
| secondary_category   | VARCHAR(255)     |                                     | Secondary category of the transaction   |                           |                                         |
| amount               | DECIMAL(21, 2)   | NOT NULL                             | Amount of the transaction               | Not null                  |                                         |
| due                  | DECIMAL(21, 2)   |                                     | Due amount for the transaction          |                           |                                         |
| title                | VARCHAR(255)     |                                     | Title of the transaction                |                           |                                         |
| currency             | VARCHAR(10)      |                                     | Currency of the transaction             |                           |                                         |
| city                 | VARCHAR(100)     |                                     | City where the transaction occurred     |                           |                                         |
| location_x           | DECIMAL(10, 6)   |                                     | X coordinate of the transaction location|                           |                                         |
| location_y           | DECIMAL(10, 6)   |                                     | Y coordinate of the transaction location|                           |                                         |
| description          | VARCHAR(255)     |                                     | Description of the transaction          |                           |                                         |
| tags                 | VARCHAR(255)     |                                     | Tags associated with the transaction    |                           |                                         |
| category_id          | INT              | NOT NULL                             | Category ID linked to the transaction   | Not null                  | fk_transaction_category (Foreign Key)   |
| User_id              | BIGINT           | NOT NULL                             | User ID linked to the transaction       | Not null                  | fk_transaction_user (Foreign Key)       |

#### Budget
| **Name**             | **Type**         | **Restrictions**                    | **Description**                         | **Characteristics**       | **Links**                               |
|----------------------|------------------|-------------------------------------|-----------------------------------------|---------------------------|-----------------------------------------|
| id                   | INT              | AUTO_INCREMENT, PRIMARY KEY         | Unique identifier for the budget        | Unique, Auto-increment    | Primary Key                             |
| description          | VARCHAR(255)     |                                     | Description of the budget               |                           |                                         |
| title                | VARCHAR(255)     |                                     | Title of the budget                     |                           |                                         |
| category_id          | INT              | NOT NULL                             | Linked category ID                      | Not null                  | fk_budget_category (Foreign Key)        |
| amount               | DECIMAL(21, 2)   | NOT NULL                             | Amount allocated in the budget          | Not null                  |                                         |
| currency             | VARCHAR(10)      |                                     | Currency of the budget                  |                           |                                         |

#### Recurring Bills
| **Name**             | **Type**         | **Restrictions**                    | **Description**                         | **Characteristics**       | **Links**                               |
|----------------------|------------------|-------------------------------------|-----------------------------------------|---------------------------|-----------------------------------------|
| id                   | BIGINT           | AUTO_INCREMENT, PRIMARY KEY         | Unique identifier for the recurring bill| Unique, Auto-increment    | Primary Key                             |
| amount               | DECIMAL(21, 2)   | NOT NULL                             | Amount of the recurring bill            | Not null                  |                                         |
| tenure               | INT              | NOT NULL                             | Tenure of the recurring bill (in months)| Not null                  |                                         |
| primary_category     | VARCHAR(255)     | NOT NULL                             | Primary category of the bill            | Not null                  |                                         |
| secondary_category   | VARCHAR(255)     |                                     | Secondary category of the bill          |                           |                                         |

### Entity Relationships Diagram

![image](https://drive.google.com/file/d/17eQiy6ovY8cMgqf3_42IFFRNcF9FUnOH/view?usp=sharing)

https://drive.google.com/file/d/17eQiy6ovY8cMgqf3_42IFFRNcF9FUnOH/view?usp=sharing



:pencil2: *Do not forget to include a diagram presenting the relations*

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>
<h1>Implementing with Hibernate and JPA</h1>
<p>When implementing these entities with Hibernate and JPA, each entity will be mapped to a table in the database. Relationships between entities will be represented using annotations like @OneToMany, @ManyToOne, and @JoinColumn. These annotations help manage the foreign key constraints and the navigation between related entities seamlessly.</p>
<p>For hierarchical data (like categories), a self-referencing relationship can be efficiently handled using JPA and Hibernate features, enabling queries that can fetch categories along with their subcategories in a structured format.</p>
<p>By carefully designing these entities and their relationships, the expense tracker application will be able to offer robust functionality for managing personal finances, including tracking transactions, setting budgets, and monitoring recurring payments.
</p>

<h2>1. Presentation Layer</h2>
The presentation layer is the user interface of the application. It's responsible for displaying information to the user and interpreting user inputs. This layer communicates with the service layer to perform operations and display results. It's designed to be as lightweight as possible, focusing solely on user interaction aspects.

<h2>2. Service Layer (Business Logic Layer)</h2>
The service layer sits between the presentation layer and the data access layer, acting as the core of the application. It contains the business logic that dictates how data is processed, validated, and handled across different scenarios. This layer is responsible for:

- Executing specific business rules and validations.
- Coordinating transactions, ensuring that data operations are completed successfully or rolled back in case of failure.
- Orchestrating calls to the data access layer to retrieve or persist data.
- Providing a transactional boundary for data operations, ensuring consistency and integrity.

<h2>3. Data Access Layer (Repository Layer)</h2>
The data access layer is responsible for interacting with the database. It abstracts the underlying database operations, providing a clean API for the upper layers to manipulate data without worrying about the specifics of SQL or database intricacies. In our application, this layer is implemented using JPA (Java Persistence API) repositories, with Hibernate as the ORM (Object-Relational Mapping) tool. Key responsibilities include:

- Performing CRUD (Create, Read, Update, Delete) operations on the database.
- Mapping application entities to database tables and managing their lifecycle.
- Executing queries to retrieve data based on specific criteria.
- Leveraging JPA and Hibernate to simplify data access while ensuring efficient and optimized database interactions.

<h2> Integrating Layers with JPA and Hibernate</h2>
- *JPA Repositories*: In the data access layer, JPA repositories abstract complex SQL queries and database interactions, allowing for easy data access and manipulation. Hibernate, as the JPA implementation, automates the mapping between Java objects and database tables.
  
- *Service Layer Calls*: The service layer uses these repositories to access or modify data. It contains the logic to manage transactions, ensuring data consistency and integrity. This layer acts as a bridge between the presentation and data access layers, enabling clean separation of concerns.

- *Presentation Layer Interaction*: The presentation layer communicates with the service layer to execute business operations, dynamically reflecting changes in the UI based on user interactions and data processing outcomes.

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 