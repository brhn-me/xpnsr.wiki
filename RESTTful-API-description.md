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

Our team is embarking on the development of an innovative web service aimed at simplifying the management and tracking of expenses during travel. Recognizing the challenge travelers face in keeping track of numerous, often minor, expenses, we identified a need for a streamlined, user-friendly platform. This platform will not only aid in budgeting and planning trips but also enhance the overall travel experience.

The cornerstone of our project is a versatile web API that will serve as the foundation for a variety of client applications, including web and mobile apps. This API will interact with a comprehensive database, incorporating a wide range of features tailored to facilitate the development of client applications that cater to the diverse needs of travelers.

Beyond serving individual users, our platform is designed with the potential to become a powerful tool for anonymous data collection. By aggregating expense and income data across different cities and categorizing them, we can build a valuable dataset. This dataset will offer insights into the cost of living in various locations, enabling us to analyze and compare the expenses associated with different categories in different cities.

As our dataset grows, it will open avenues for advanced analytical and predictive modeling. By applying machine learning techniques, we aim to forecast future trends in inflation and the cost of living, providing valuable predictions about the economic landscape of cities worldwide.

Our vision is to create a tool that not only simplifies travel expense management for individuals but also contributes to a broader understanding of economic patterns, benefiting researchers, policymakers, and the general public alike.

The application is being developed as part of the Programmable Web Project course.

### Key Features

#### For Users: Personal Finance Management

- **Efficient Expense Tracking**: XPNSR enables users to log expenses in real-time with ease. By categorizing each expense, users can maintain a clear and organized view of their budget throughout their travels. This feature ensures that every financial transaction is accounted for, simplifying the process of managing travel finances.

- **Budget Management**: XPNSR provides robust tools for setting and managing budgets across different categories, empowering users to maintain control over their spending habits. This feature allows users to allocate funds efficiently, ensuring that they stay within their financial limits during their travels.

- **Recurrent Billing**: XPNSR includes a feature for tracking recurrent bills, ensuring that users are reminded of regular payments such as accommodations or subscription-based services. This approach to budget management empowers users with detailed insights into their spending patterns, helping them to stay within budget and plan financially for future trips.

#### For Developers: Seamless Application Development

- **Prebuilt Functionalities for Client Software**: XPNSR offers developers a comprehensive set of prebuilt functionalities essential for creating client applications, including mobile and web apps for expense tracking. These functionalities include user authentication, expense logging, category management, and budgeting tools. By leveraging XPNSR's API, developers can efficiently customize and extend these features to create unique and powerful applications without the need to reinvent fundamental components. This accelerates the development process, reduces time to market, and enables developers to concentrate on innovating and enhancing the user experience.

#### Data Collection and Predictive Analysis

- **Anonymized Data Collection for Economic Analysis**: With user consent, XPNSR collects anonymized data on living costs and expenses across different cities. This rich dataset includes city-based earnings and expenses, as well as detailed categorical financial data, providing a foundation for comprehensive economic studies and forecasting.

- **Category-Specific Insights**: XPNSR classifies expenses and earnings into predefined categories, facilitating detailed financial analysis and reporting. This feature allows users to gain valuable insights into their spending habits and financial trends.

- **Predictive Analysis**: Utilizing categorized data, XPNSR employs machine learning models to predict future costs and inflation trends. This predictive analysis aids in better financial planning for travelers, offering insights into anticipated expenses and helping users to budget more effectively for future travels.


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




---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 