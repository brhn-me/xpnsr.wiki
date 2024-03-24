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


:pencil2: <em>Put the link to your API documentation here</em>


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
