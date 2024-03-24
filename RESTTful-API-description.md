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


### Core Functionality:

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


### Micro Services and API

![Microservice](https://github.com/brhn-me/xpnsr/blob/main/wiki/images/PWP.microservices.png)

#### XPNSR API:
-   **Authentication:** Manages user login, password resets, and authorization.
-   **Users:** Handles user data, profiles, preferences, and settings.
-   **Transactions:** Tracks and stores financial transactions (income & expenses).
-   **Categories:** Allows users to categorize their transactions.
-   **Reports:** Generates financial reports like spending summaries and budgets.
-   **Recurring Bills:** Assists users in managing recurring bills and expenses.
- 
#### Data Collection and Predictive Tools:
-   **Dataset Generator:** Generates anonymized datasets for data analysis.
-   **Inflation Prediction:** Predicts future inflation rates.
-   **City Living Costs:** Provides information about cost of living in various cities.
-   **City Earnings:** Provides information about average earnings in different cities.

### Clients

-   **Web App:** User interface for accessing all XPNSR features.
-   **Desktop Apps:** Provide desktop access to the functionalities of the api.
-   **Android App:** Mobile app for accessing XPNSR features on Android devices.
-   **iOS App:** Mobile app for accessing XPNSR features on iOS devices.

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

## Transactions Management
This api can be used by user after authentication. It will contain all earning expense data. Category will be different based on earning or expnese type.

- **Add New Transactions**: Allows users to input new transaction data.
- **Update Existing Transactions**: Modify details of an existing transaction.
- **Partial Updates**: Update specific parts of a transaction.
- **View All Transactions**: Access a list of all transactions.
- **Retrieve Specific Transaction**: Get detailed info on a single transaction.
- **Delete Transactions**: Remove transactions from the system.

## Category Management
In the first version to maintain simplicity, only the admin should be able to update the categories. But in later, user may be able to add or remove or customize existing categories based on his needs.

- **Add New Category**: Allows to add new category.
- **Update Category**: Allow to modify a category.
- **Delete Category**: Allow to delete a category.

## User Management
Admin can create users and suspend them. User can only update their own information and password

- **Create User Accounts**: Set up new user profiles.
- **Update User Accounts**: Edit details on existing profiles.
- **List All Users**: View all profiles in the system.
- **Retrieve Specific User**: Access details of a specific user.
- **Delete User Accounts**: Erase user profiles from the database.

## Reports

- **Categorical Reports**: Generate reports showing categorized expenses and earnings over selected time frames, such as months or years.
- **Time Series Data**: Provide data showing the progression of earnings or expenses over time.
- **Pie Chart Data**: Offer pie chart visualizations for expenses categorized over different time ranges.

## Recurrent Billing

- **Track Recurrent Billings**: Identify which recurring bills have been paid and which are pending.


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


- **Transactions**: Financial activities with details like amount, date, type, and category. Each transaction is linked to a user and categorized.

- **Users**: Individuals using the application, associated with transactions, recurring billings, and budgets.

- **Recurring Billing**: Scheduled payments tracked within the system, related to users and marked as paid or pending.

- **Categories**: Organizational units for transactions, essential for generating reports and analyzing spending or income patterns.

- **Reports**: Insights derived from transactions, showing trends, category breakdowns, and financial health over time.

- **Budgets**: Financial plans set by users, related to categories and transactions to monitor spending limits and financial goals.

#### Relations:
- Transactions are owned by Users and categorized by Categories.
- Recurring Billing is a subset of Transactions, emphasizing periodic payments.
- Reports are generated from Transactions, categorized for detailed analysis.
- Budgets are tied to Users and Categories, guiding spending based on Transactions.

#### Diagram:
![DB Relations](https://github.com/brhn-me/xpnsr/blob/main/wiki/images/PWP.diagram.png)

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
# API Usage
![](https://github.com/brhn-me/xpnsr/blob/main/wiki/images/usecases.png)

### Client 1: Cost Tracker Mobile App

- **Functionality**: A mobile app for Android and iOS that enables users to track expenses, categorize transactions, and view financial reports.

- **Web API Use**:
  - Inputs and updates transaction data.
  - Generates spending reports and graphs.
  - Sends reminders for recurring bills.
  - Helps users set and monitor budgets.

### Client 2: Financial Predictive Analysis Tool

- **Functionality**: A tool for financial analysts and users interested in predicting financial trends, using anonymized data for analysis.

- **Web API Use**:
  - Collects anonymized transaction and budget data.
  - Performs predictive analysis on financial trends.
  - Provides personalized financial insights.
  - Creates reports on future financial scenarios.

---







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
### Related Works

1. **Wallet**
Wallet serves as a versatile tool for managing finances, enabling users to monitor expenses, set budgets, and stay updated on their financial status. With features like automatic bank synchronization and customizable spending categories, it provides a seamless experience for expense tracking.
[Link](https://play.google.com/store/apps/details?id=com.droid4you.application.wallet)

2. **Mint**
Mint offers a comprehensive approach to financial management, empowering users to oversee expenses, track investments, and monitor credit scores. Providing functionalities such as bill reminders, budgeting assistance, and personalized spending insights, it caters to diverse financial needs.
[Link](https://apps.apple.com/us/app/mint-personal-finance-money/id300238550)

3. **PocketGuard**
PocketGuard simplifies the process of tracking expenses by automatically categorizing transactions and offering insights into spending behaviors. Users can establish budget objectives, track bills, and monitor cash flow in real-time, making financial management effortless.
[Link](https://apps.apple.com/us/app/pocketguard-budget-planner/id654437759)

4. **Spendee**
Spendee presents a user-friendly interface for expense tracking, providing customizable budgeting features and insightful analytics. With capabilities like bank account synchronization, shared wallet creation, and goal setting, it facilitates efficient financial planning.
[Link](https://play.google.com/store/apps/details?id=com.cleevio.spendee)

5. **Goodbudget**
Goodbudget adopts an envelope-based budgeting system, allowing users to allocate funds to various categories and monitor expenses accordingly. It supports shared accounts for collaborative financial management among families or partners, fostering effective budget control.
[Link](https://play.google.com/store/apps/details?id=com.dayspringlabs.wallet)




---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Documentation Writing|K H M BURHAN UDDIN| 3 Days| 
|Diagram Generation|Mubassher Ali| 1 Day| 
|Entity Design|K H M Burhan Uddin|1 Day| 
|Relationship Mapping|Mubassher Ali|1 Day| 
|Writing Review and Update|Mubassher Ali|1 Day| 