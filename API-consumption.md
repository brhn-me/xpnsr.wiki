# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you must include an auxiliary service that interacts with your API (and possibly the client). 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 30 points)</strong>
</summary>

<bloquote>
You can get a maximum of 30 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---



# XPNSR Client Application Documentation

## Application Overview

The XPNSR Client Application is a React-based front-end interface for the XPNSR financial management system. It provides users with a dynamic and responsive web interface to manage their finances effectively. The application facilitates interactions with a comprehensive backend API to handle operations related to budgets, transactions, bills, and financial categorization. This interface is designed to be user-friendly, allowing both technical and non-technical users to navigate and manage their financial data easily.

## Goals of the Client Application

The client application aims to:

- **User-Friendly Interface**: Deliver a straightforward and intuitive user interface that simplifies the complexities of financial management.
- **Real-Time Data Interaction**: Provide capabilities for real-time interaction with financial data, enabling immediate reflection of any additions, updates, or deletions.
- **Accessibility and Mobility**: Ensure that the application is accessible on various devices, supporting users on-the-go with mobile responsiveness.
- **Seamless Integration with API**: Utilize the XPNSR API efficiently to fetch, display, and manage data, ensuring a seamless and cohesive experience.

## Benefits of Using the XPNSR Client Application

Using the XPNSR Client Application provides several advantages:

- **Centralized Financial Management**: Users can manage all aspects of their financial life from a single platform — from tracking transactions to managing bills and setting budgets.
- **Enhanced Productivity**: With features like quick add forms and real-time updates, users can manage their finances more efficiently, saving time for other important tasks.
- **Improved Financial Decisions**: The application provides analytical tools that help users make informed decisions based on their financial data.
- **Customizable Views**: Users can tailor the dashboard and reports to match their preferences, focusing on the information that matters most to them.

## Using the Application

Users interact with the XPNSR Client Application through various dynamic pages:

- **Transactions Page**: Users can add, edit, or delete transactions, with changes reflected in real-time.
- **Budgets Page**: This page allows users to set up and adjust budgets, track their progress, and view historical budget data.
- **Bills Page**: Users can manage recurring bills, set reminders, and check off payments as they are completed.
- **Categories Page**: This section helps users organize their transactions into categories for better tracking and reporting.


## User Benefits

Users of the XPNSR web application can enjoy several benefits:

- **Ease of Use**: The intuitive user interface simplifies the management of financial data.
- **Accessibility**: Users can access their financial data from anywhere, anytime.
- **Real-time Updates**: Immediate updates on transactions and budgets help users stay informed about their financial status.
- **Customization**: Ability to customize categories and budgets based on personal financial goals.

## XPNSR Client Application: Integration with React API

The XPNSR Client Application leverages a Representational State Transfer (RESTful) API to empower users with comprehensive financial data management capabilities. This document outlines the interaction between the React application and each API endpoint.

## API END POINTS

| API           | Method | Endpoint               | Description                           |
|---------------|--------|------------------------|---------------------------------------|
| **User API**  | POST   | `/api/users/`          | Register a new user.                  |
|               | GET    | `/api/users/{id}`      | Fetch details of a specific user.     |
|               | PUT    | `/api/users/{id}`      | Modify existing user details.         |
|               | DELETE | `/api/users/{id}`      | Remove a user from the system.        |
| **Transaction API** | GET | `/api/transactions/?page=X&size=Y` | Retrieve all transactions with pagination. |
|               | POST   | `/api/transactions/`   | Record a new transaction.             |
|               | PUT    | `/api/transactions/{id}` | Edit details of an existing transaction. |
|               | DELETE | `/api/transactions/{id}` | Delete a transaction record.         |
| **Budget API**| GET    | `/api/budgets/?page=X&size=Y` | Fetch all budgets with pagination.  |
|               | POST   | `/api/budgets/`        | Add a new budget.                     |
|               | PUT    | `/api/budgets/{id}`    | Adjust the details of an existing budget. |
|               | DELETE | `/api/budgets/{id}`    | Remove a budget.                      |
| **Bill API**  | GET    | `/api/bills/?page=X&size=Y` | Get all bills with pagination.      |
|               | POST   | `/api/bills/`          | Create a new bill.                    |
|               | PUT    | `/api/bills/{id}`      | Update details of an existing bill.   |
|               | DELETE | `/api/bills/{id}`      | Delete a bill entry.                  |
| **Category API** | GET  | `/api/categories/?page=X&size=Y` | Display all categories with pagination. |
|               | POST   | `/api/categories/`     | Introduce a new category.             |
|               | PUT    | `/api/categories/{id}` | Change details of an existing category. |
|               | DELETE | `/api/categories/{id}` | Eliminate a category.                 |



---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

![9a1c703b-fc4a-4461-9179-8cffb1ecbdb1](https://github.com/brhn-me/xpnsr/assets/65423671/5ed667bf-5efc-4ee6-8a39-6ff60d7834b0)

**Use Cases:**

1.  **Register User**
    
    -   **Functionality**: Allows a new user to register and create an account on the XPNSR platform.
    -   **API Resource**:
        -   **POST** `/api/users/`: This endpoint is used to create a new user account in the system.
2.  **Manage User Details**
    
    -   **Functionality**: Enables users to retrieve, update, or delete their account details.
    -   **API Resources**:
        -   **GET** `/api/users/{id}`: Fetches the details of a specific user based on their unique identifier.
        -   **PUT** `/api/users/{id}`: Updates the account details for a specific user.
        -   **DELETE** `/api/users/{id}`: Removes a user's account from the system permanently.
3.  **Record Transactions**
    
    -   **Functionality**: Users can add new transactions or modify and delete existing transactions.
    -   **API Resources**:
        -   **POST** `/api/transactions/`: Creates a new financial transaction record.
        -   **PUT** `/api/transactions/{id}`: Updates an existing transaction.
        -   **DELETE** `/api/transactions/{id}`: Deletes a transaction record.
        -   **GET** `/api/transactions/?page=X&size=Y`: Retrieves a paginated list of transactions.
4.  **Manage Budgets**
    
    -   **Functionality**: Users can set up new budgets, adjust existing ones, view budget history, and delete budgets.
    -   **API Resources**:
        -   **POST** `/api/budgets/`: Adds a new budget.
        -   **PUT** `/api/budgets/{id}`: Modifies details of an existing budget.
        -   **DELETE** `/api/budgets/{id}`: Deletes a specific budget.
        -   **GET** `/api/budgets/?page=X&size=Y`: Fetches a paginated list of all budgets.
5.  **Manage Bills**
    
    -   **Functionality**: Allows users to manage their bills by creating, updating, viewing, and deleting bill records.
    -   **API Resources**:
        -   **POST** `/api/bills/`: Creates a new bill.
        -   **PUT** `/api/bills/{id}`: Updates an existing bill.
        -   **DELETE** `/api/bills/{id}`: Removes a bill from the system.
        -   **GET** `/api/bills/?page=X&size=Y`: Retrieves a paginated list of bills.
6.  **Categorize Transactions**
    
    -   **Functionality**: Users can categorize their financial transactions to enhance tracking and reporting.
    -   **API Resources**:
        -   **POST** `/api/categories/`: Introduces a new category into the system.
        -   **PUT** `/api/categories/{id}`: Updates the details of an existing category.
        -   **DELETE** `/api/categories/{id}`: Deletes a specific category.
        -   **GET** `/api/categories/?page=X&size=Y`: Displays a paginated list of all transaction categories.
---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

![WhatsApp Image 2024-05-16 at 22 02 21](https://github.com/brhn-me/xpnsr/assets/65423671/7dc90bd8-d3cb-4f39-aa5a-418feef9500e)

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---
![Näyttökuva 2024-05-19 181314](https://github.com/brhn-me/xpnsr/assets/65423671/a021a80b-f7a1-4891-b043-6ac8b597d5e6)



## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

---


# Auxiliary Service


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 

</bloquote>

</details>

---

The Auxiliary CSV and Excel Export service is designed to generate detailed reports from the XPNSR application data. This service facilitates the extraction and transformation of financial data (bills, transactions, and budgets) into structured CSV and Excel formats. The goal is to provide users with a powerful tool for data analysis and record-keeping outside the application.

### Goals of the Service

-   **Data Exportation**: Allows users to download their financial data in universally readable formats (CSV and Excel), which can be used for further analysis, sharing, or backup.
-   **Performance Optimization**: Offloads the resource-intensive task of data conversion and file generation from the main API, ensuring that the performance of the primary application remains unaffected by these operations.
-   **Enhanced Usability**: Simplifies the user experience by providing a direct method to obtain comprehensive reports without needing manual data compilation.

### Interaction with API and Client

The service interacts with the main XPNSR API and the client as follows:

-   **Data Retrieval**: The service queries the XPNSR database using SQL joins to collect and consolidate data from various tables (users, bills, budgets, categories, and transactions).
 
-  **Data Processing**: Utilizes the `json2csv` library to convert JSON data into CSV format and the `excel4node` library for Excel file creation.

-   **File Management**: Handles the creation and temporary storage of the generated files on the server, followed by their transfer to the client.

-   **Client Integration**: Users can trigger report generation directly from the client interface via specific endpoints (`/generate/report/bills`, `/generate/report/budgets`, `/generate/report/transactions`). The server responds by providing the file for download and then deletes the temporary file to conserve resources.

### Justification for the Auxiliary Service

Using the main API server to handle data export tasks directly could lead to several issues:

-   **Performance Impact**: Generating large reports can be computationally expensive, potentially slowing down the server and affecting the response time for other users.

-   **Resource Utilization**: High memory usage and increased I/O operations could interfere with the core functionalities of the XPNSR application, such as transaction processing and real-time data updates.

-   **Scalability Concerns**: As user numbers grow, the strain on the server from concurrent report generation requests could lead to scalability challenges.

The auxiliary service mitigates these risks by isolating the heavy lifting associated with report generation. This separation ensures that the main application maintains high availability and performance, even during intensive data export operations.

### Implementation Details

Located in the `Aux-CSV-Export` folder, the service is built on Node.js using the Express framework for easy routing and middleware support. It uses the `mysql2` library for database interactions and the `fs` (File System) module to handle file operations.

### Running the Auxiliary Service

To run the service, ensure you are in the `Aux-CSV-Export` directory and execute:

`npm start`

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---


![picture](https://github.com/brhn-me/xpnsr/assets/65423671/3d739db6-8ac6-4a1e-a5ce-7830bff52506)


---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Client application|Mubashar Ali|2 Days| 
|Functional requirements|K H M Burhan Uddin|1.5 Days| 
|GUI layout|K H M Burhan Uddin| 1 Day | 
|Screen workflow|K H M Burhan Uddin| 1 Day | 
|Client implementation|Mubashar Ali | 2 Days| 
|Auxiliary Service |Mubashar Ali | 2 Days| 