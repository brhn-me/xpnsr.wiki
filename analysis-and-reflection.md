# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>

</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>


#### Reflecting on Learning

It has been an incredible experience to work on the XPNSR Application for the course. It was truly worthwhile and I learnt far more than I was expecting. In the process of developing a web application to facilitate the tracking of trip expenses, I acquired lot of new skills.

Using many technologies together was one of the most important things I learned. For the backend, we utilized Java with Spring Boot. I had never used Spring Boot before, but I found it to be quite useful for developing API. It was much easier because we managed our dependencies with Gradle. We used React on the frontend to produce a dynamic and user friendly interface. Our understanding of full-stack development has grown due to our involvement in combining frontend and backend development.

Because of the diversity of specializations on our team, it was a fantastic learning experience. I had more experience with front end development, while my teammate had more knowledge with backend systems. Together, we developed into more diverse developers and learnt a great deal from one another.

#### Feedback on Course Instruction

The course material was very beneficial. The clear guidelines and comprehensive instructions provided for every delivery were excellent. It ensured we were fulfilling all the requirements and helped us in to track the progress on course. This systematic approach was helpful while handling the project's most complex sections.

The four exercises that we completed for the course were very helpful as well to learn new technologies. Starting with fundamental web programming, it progressed to more complex topics like using Flask to create REST APIs and developing Hypermedia Clients. It covered a wide range of relevant topics. The manner in which these tasks were structured and designed upon one another made it simpler to comprehend and use the ideas in our project.

The significance of comprehensive documentation was among the most important lessons that I learned. Although I didn't give documentation much thought at first, working on XPNSR made me realize how important it is. Clear documentation helped us organize the next stages more efficiently and made our thoughts straightforward. It also made it easier for us to organize our work within the team.

# Analysis and reflection

## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---



**Extending the Security Model:**

We have a plan to implement a powerful user authentication system in order to improve security. Although user authentication isn't implemented yet, it's a useful important feature to make sure that only authorized users can view and edit their personal financial information. We'll load user details from our database using a UserDetailsService. The password encoder will be used in combination with this service to safely validate user credentials.

**Form Login or JWT Authentication:**

We're thinking about using JWT (JSON Web Token) authentication or form login for user login. Our online application, which will allow users to log in using a conventional login form is better suited for our application. But, our RESTful API works perfectly with JWT authentication as well. For mobile and web apps that need to securely communicate with the server without preserving session states, it offers a stateless, token-based method of access control that is perfect.

**Role-Based Access Control (RBAC):**

Role-based access control (RBAC) implementation comes next after user authentication is set up. This would enable us to give users various roles, such admin, user, or visitor. By using RBAC, we can limit access to specific API endpoints according to the role of the user, improving security and ensuring that users are only using the features they are permitted to use.

**User Credentials:**

API users need to have active user credentials (password and username or a token) in order to access user-specific endpoints under the new authentication system. This ensures their data management and access to just authorized individuals.

**Enhanced Reporting and Analytics:**

Currently, our reporting features provide basic insights into spending habits. We can improve this by introducing more advanced analytics such as providing consumers the option to generate personalized reports according to particular parameters, including expenditure trends, categories, or timeframes.

**Integration with Banking APIs:**

We may connect with banking APIs to make spending tracking even more efficient. Due to this, users can have XPNSR automatically import transactions from their bank accounts. This helps maintain the accuracy of the financial data and minimizes manual entry.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>


#### Reading Course Material in Detail

One of the biggest changes I would make is to read the course material more thoroughly from the beginning. The course material was incredibly detailed, covering everything from the basics of web development to advanced topics. Unfortunately, I didn't take full advantage of this resource. If I had spent more time reading and understanding the material, I would have had a stronger foundation and could have avoided some of the struggles I faced during the project.

#### Understanding and Utilizing Platforms Better

The university uses various platforms such as Lovelace, Discord and Moodle. Initially, I found it challenging to navigate between these platforms, which led to missing out on some important information. If I were to start the project again, I would take the time to familiarize myself better with these platforms. This would ensure that I don't miss any important updates or resources provided by the course instructors.

#### Leveraging Detailed Exercise Tutorials

The exercise tutorials provided during the course were extremely detailed and guided us step-by-step through various tasks.  I think that I didn't fully utilize these tutorials to their full potential. I should have paid closer attention to these exercises, as they are designed to build essential skills. 



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

Our project's user authentication feature was one of the main problems we had to tackle. Our documentation was initially in line with the inclusion of user authentication in our project. But we found out that user authentication was not required and only the API was needed after a meeting for one of the deliverables.

This required us to remove the authentication feature completely, which was a major task. In order to reflect these modifications, we had to go back and remove the authentication code from all of our documentation. This slowed down our progress and required a lot of time.

The main reason for this problem was that we couldn't easily find the assessment criteria. We proceeded based on our assumptions and only got the correct instructions during the meeting. This confusion could have been avoided if the assessment criteria were clearer and more accessible.

Apart from this major problem, we encountered the typical challenges of any project, like debugging code, integrating various components, and making sure everything functions as it should. However, we improved and modified our project in response to the input we got. We were able to improve our project over time with the support of the feedback.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>


One of the major challenges I faced during the course was navigating between different platforms such as Lovelace, Discord, and Outlook. This often led to missing important information. It would be beneficial to have a centralized section within Lovelace that shows all messages and updates. Simplifying the platform navigation would make it easier for students to stay informed and organized. Having to check multiple platforms for updates and communication can be overwhelming. A single, communication channel would greatly enhance the effectiveness of course interactions.

It was also quite difficult to access specific details, including the assessment criteria for each delivery. These were the kinds of information we frequently had trouble finding and only discovered after finishing one or two deliverables. Lovelace has a UX problem here. It would be much simpler for students to understand requirements and how to fulfill them if this material was organized easily.

Other than that, I think the course is very well designed and there is not so much need to change the course material etc. The exercises and the project work is really good in terms of helping students to work in teams and build the project. Exercises also help to increase the skill level and use those skills in the Project.

Getting input from instructors was very helpful. Giving and receiving feedback on a regular basis improves learning and progress. Keeping this engaging and encouraging environment is important for students' development and need to be given importance.

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Reflect about own learning| Mubashar Ali |  45 Mint | 
|Feedback on course instruction | K H M Burhan Uddin |45 Mint | 
|Future Work | K H M Burhan Uddin| 45 Mint |
|Lessons learnt| Mubashar Ali| 45 Mint | 
|Comments about the course | K H M Burhan Uddin | 45 Mint | 
